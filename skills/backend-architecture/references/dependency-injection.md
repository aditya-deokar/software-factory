# Dependency injection

Dependency injection means an object receives what it needs instead of
creating or fetching it. It makes dependencies visible in signatures, lets
tests substitute fakes, and moves construction to one place. Most Node.js
apps need the technique; far fewer need a container.

## Three terms that get mixed up

| Term | Meaning |
|---|---|
| Dependency Inversion | Source-code dependencies point toward abstractions owned by the policy side (see `solid-principles.md`) |
| Dependency Injection | Instances are passed in from outside, usually through the constructor |
| Inversion of Control | The framework or composition root calls your code and controls object creation, rather than your code doing it |

A container is one way to do IoC. Manual wiring is another, and usually the
better one in small and medium codebases.

## Forms of injection

```ts
// Constructor injection: the default. Dependencies are required and immutable.
class InvoiceService {
  constructor(private repo: InvoiceRepository, private clock: Clock) {}
}

// Function or factory injection: idiomatic for functional Node code.
export function makeInvoiceService(deps: { repo: InvoiceRepository; clock: Clock }) {
  return { issue: (id: string) => issue(deps, id) };
}

// Method injection: for a value that varies per call, such as a transaction.
await repo.create(input, tx);
```

Avoid property injection (setting fields after construction). It allows
half-built objects and hides required dependencies.

## The composition root

One place, at the process entry, builds the object graph. Nothing else calls
`new` on infrastructure.

```ts
// src/composition-root.ts
export async function buildApp(config: AppConfig) {
  const logger = createLogger(config.log);
  const db = createPrismaClient(config.db); // one client and pool for the process
  const events = new InProcessEventBus(logger);

  const catalog = createCatalogModule({ db, logger });
  const orders = createOrdersModule({ db, logger, events, catalog: catalog.api });

  const app = express();
  app.use(requestContext(), httpLogger(logger));
  app.use("/v1/orders", orders.router);
  app.use(errorHandler(logger));

  return {
    app,
    async close() { await db.$disconnect(); },
  };
}

// src/main.ts
const config = loadConfig();
const { app, close } = await buildApp(config);
const server = app.listen(config.port);
onShutdown(async () => { await closeServer(server); await close(); });
```

Tests call `buildApp` with test config, or build a single service with
fakes. Worker processes and CLIs get their own small composition roots that
reuse the module factories.

## Lifetimes

| Lifetime | One instance per | Use for | Danger |
|---|---|---|---|
| Singleton | Process | Pools, clients, loggers, config, stateless services | Holding request data in a field leaks it across users |
| Scoped | Request or job | Request context, unit of work, per-tenant connection | Injecting a scoped object into a singleton captures the first request's value |
| Transient | Resolution | Cheap stateless helpers, builders | Accidentally creating a new pool or client each time |

Most Node services can make every service a stateless singleton and pass
request data as arguments. For ambient request data (correlation id, user,
tenant) used deep in the stack, prefer `AsyncLocalStorage` read at the edges
(logger, auth) over request-scoped injection everywhere.

NestJS: `Scope.REQUEST` bubbles up the injection chain, so every provider
that depends on a request-scoped provider becomes request-scoped too and is
rebuilt per request. Use it sparingly; consider an async-local context (`AsyncLocalStorage`, or nestjs-cls in Nest)
instead.

## Containers

| Option | Notes |
|---|---|
| Manual wiring | No dependencies, explicit, type-checked. Default choice. |
| NestJS built-in | Use it in Nest apps; do not add a second container |
| awilix | No decorators; register by function or class with `asFunction`, `asClass`, and lifetimes `SINGLETON`, `SCOPED`, `TRANSIENT`; supports request scopes |
| tsyringe, InversifyJS | Decorator-based; require `reflect-metadata` and `experimentalDecorators` / `emitDecoratorMetadata` settings |

Add a container when manual wiring is genuinely painful: dozens of modules,
many per-request scopes, or plugin discovery. Not before. A container moves
errors from compile time to startup, so cover the full resolution in a test
that builds the whole graph.

## Service locator: the anti-pattern

```ts
// Hidden dependency: the signature lies about what this needs
class ReportService {
  generate() {
    const db = container.resolve<Db>("db");   // or a global `getDb()`
  }
}
```

Callers and tests cannot see the dependency, and it can fail at runtime deep
in a call. Resolve from the container only in the composition root and
framework entry points; everything else gets constructor arguments.

Module-level singletons (`export const db = new PrismaClient()` imported
everywhere) are the same problem in disguise. They are acceptable for the
pool itself in a small app, but business code should receive it, not import
it, if it is to be tested without that database.

## Injecting providers

Payment, notification, storage, and external API adapters are the strongest
case for DI. Define the port next to its consumer, implement adapters in
infrastructure, and pick the implementation in the composition root from
config:

```ts
const mailer: Mailer =
  config.mail.driver === "ses" ? new SesMailer(config.mail.ses)
  : config.mail.driver === "smtp" ? new SmtpMailer(config.mail.smtp)
  : new ConsoleMailer(logger); // development
```

The `if` lives once, at the root. Business code never branches on the
provider.

## Testing with DI

- Prefer fakes (working in-memory implementations) over mocks for
  repositories, clocks, and id generators. They make tests read like the
  behaviour.
- Use mocks or spies for verifying an outbound call happened (the mailer was
  asked to send one email with this template).
- One test builds the full production graph with test config and asserts it
  starts and stops cleanly. It catches missing registrations.

## Anti-patterns

| Smell | Move |
|---|---|
| `new StripeClient()` inside a service method | Inject the gateway |
| Constructor with 10+ dependencies | The class has too many responsibilities; split it |
| Container added to a 2,000-line app | Manual wiring in a composition root |
| Request user stored on a singleton field | Pass it as an argument or use async-local context |
| `container.resolve` scattered through business code | Constructor injection |
