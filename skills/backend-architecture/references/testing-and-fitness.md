# Testing and architecture fitness checks

Architecture claims are cheap to make and easy to break. This file covers
what to test at each layer, how to keep fakes honest, and how to turn
boundary rules into checks that fail CI.

## What to test where

| Layer | Test | Infrastructure |
|---|---|---|
| Domain and services | Unit tests of rules and workflows | Fakes for repositories, clock, id generator; no DB, no HTTP |
| Repositories | Integration tests of queries, mapping, constraints, error translation | Real database (Testcontainers or a disposable Compose service) |
| Controllers and routes | API tests: status codes, response shape, validation, auth | The app built by the composition root, with test config; `supertest` or `app.inject()` in Fastify |
| Module boundaries | Dependency rules | dependency-cruiser or madge in CI |
| Between services | Contract tests | Pact or schema checks in both pipelines |
| End to end | A few critical journeys | Full stack in Compose |

Most tests belong in the top two rows. Mock the ORM method by method and you
get tests that pass while the real query is wrong.

## Keep fakes honest with a shared contract suite

```ts
// orders/order.repository.contract.ts
export function orderRepositoryContract(name: string, make: () => Promise<{ repo: OrderRepository; reset(): Promise<void> }>) {
  describe(`${name} satisfies OrderRepository`, () => {
    let ctx: Awaited<ReturnType<typeof make>>;
    beforeAll(async () => { ctx = await make(); });
    beforeEach(() => ctx.reset());

    it("returns null for a missing id", async () => {
      expect(await ctx.repo.findById("missing" as OrderId)).toBeNull();
    });
    it("rejects a duplicate with ConflictError", async () => {
      await ctx.repo.create(sampleOrder());
      await expect(ctx.repo.create(sampleOrder())).rejects.toBeInstanceOf(ConflictError);
    });
    it("updateStatus fails when the current status does not match", async () => {
      const o = await ctx.repo.create(sampleOrder());
      expect(await ctx.repo.updateStatus(o.id, "shipped", "cancelled")).toBe(false);
    });
  });
}

// run against both
orderRepositoryContract("InMemoryOrderRepository", async () => { /* ... */ });
orderRepositoryContract("PrismaOrderRepository", async () => { /* Testcontainers Postgres */ });
```

This is Liskov substitution enforced by a test.

## Real databases in tests

```ts
import { PostgreSqlContainer } from "@testcontainers/postgresql";

const pg = await new PostgreSqlContainer("postgres:17-alpine").start();
process.env.DATABASE_URL = pg.getConnectionUri();   // or pass into loadConfig({ ... })
await runMigrations(pg.getConnectionUri());
// ... tests ...
await pg.stop();
```

`@testcontainers/mongodb` and `@testcontainers/redis` work the same way.
Run migrations, not `sync()`-style schema creation, so tests use the real
schema. Truncate between tests or wrap each in a rolled-back transaction.

## API tests through the composition root

```ts
const { app, close } = await buildApp(loadConfig({ ...testEnv, DATABASE_URL: url }));
const res = await request(app).post("/v1/orders").set(auth(user)).send({ items: [] });
expect(res.status).toBe(422);
expect(res.body).toEqual({ error: expect.objectContaining({ code: "ORDER_EMPTY" }) });
await close();
```

Assert the full error shape at least once per error kind so the response
contract cannot drift.

## Before and after for a refactor

A structural refactor should change no behaviour. Capture it:

1. Before the change, record responses for a fixed set of requests (status,
   headers that matter, body) against seeded data.
2. After the change, replay the same requests and diff.
3. Attach the diff (ideally empty) as evidence through `test-evidence`.

Characterisation tests written before touching legacy code are the cheapest
safety net for a large refactor.

## Architecture rules as checks

### Cycles

```bash
npx madge --circular --extensions ts,tsx src/
```

Exit code is non-zero when cycles exist, so it can gate CI. For TypeScript
path aliases, pass `--ts-config tsconfig.json`.

### Boundaries with dependency-cruiser

Generate a starting config with `npx -p dependency-cruiser depcruise --init`, then add rules:

```js
// .dependency-cruiser.cjs
module.exports = {
  forbidden: [
    { name: "no-circular", severity: "error", from: {}, to: { circular: true } },
    {
      name: "modules-only-via-public-api",
      comment: "Import another module only through its index.ts",
      severity: "error",
      from: { path: "^src/modules/([^/]+)/" },
      to: {
        path: "^src/modules/[^/]+/",
        pathNot: ["^src/modules/$1/", "^src/modules/[^/]+/index\\.ts$"],
      },
    },
    {
      name: "domain-is-framework-free",
      severity: "error",
      from: { path: "^src/modules/[^/]+/domain/" },
      to: { path: ["node_modules/(express|fastify|@prisma/client|mongoose|pg)/", "^src/modules/[^/]+/(infra|api)/"] },
    },
    {
      name: "controllers-do-not-touch-the-database",
      severity: "error",
      from: { path: "(controller|routes?)\\.ts$" },
      to: { path: ["node_modules/(@prisma/client|mongoose|pg|drizzle-orm)/", "/infra/.*repository"] },
    },
  ],
  options: {
    doNotFollow: { path: "node_modules" },
    tsConfig: { fileName: "tsconfig.json" },
  },
};
```

```bash
npx -p dependency-cruiser depcruise src --config .dependency-cruiser.cjs
```

`$1` in `pathNot` refers to the group captured in `from.path`, which is what
lets one rule express "anything outside my own module". Adjust paths to the
repo's layout; check each rule fires by adding a deliberate violation once,
seeing it fail, and removing it.

For an existing codebase with many violations, record a baseline and run
CI with `--ignore-known`, so new violations fail while old ones are paid
down:

```bash
npx -p dependency-cruiser depcruise-baseline src --config .dependency-cruiser.cjs   # writes .dependency-cruiser-known-violations.json
npx -p dependency-cruiser depcruise src --config .dependency-cruiser.cjs --ignore-known
```

Do not redirect the baseline command's output into the file; it writes the
file itself, and the redirect leaves it empty. Commit the file and shrink it
as violations are fixed.

These rules were checked against dependency-cruiser 18.9 on a fixture with
one violation of each kind; each rule fired, and an import through
`index.ts` passed.

ESLint alternatives: `import/no-cycle` (slow on large repos) and
`eslint-plugin-boundaries` for element-type rules. Use whichever the repo
already runs; do not add both.

## Tests for lifecycle and wiring

- A test that builds the full app graph, starts it, hits `/readyz`, and
  closes it cleanly. It catches missing wiring and leaked handles (the test
  runner hanging after tests is the usual symptom).
- A config test that missing required variables fail `loadConfig` with the
  variable names in the message.

## Failure scenarios worth a test

- Database down at startup: the process fails to become ready, and says why.
- A dependency times out: the caller gets 503 within its budget, not a hang.
- Concurrent update: one wins, the other gets 409.
- Duplicate request with the same idempotency key: one side effect.
- Shutdown during a request: the request completes, then the process exits.

## Anti-patterns

| Smell | Move |
|---|---|
| Unit tests that mock `prisma.order.findUnique` | Fake repository plus repository integration tests |
| Fakes that never throw the errors the real implementation throws | Shared contract suite |
| Architecture rules written only in a README | dependency-cruiser in CI |
| Snapshot of the whole response for every test | Assert the fields that matter; snapshot the shape once |
| Tests that need the developer's local database | Testcontainers or Compose |
