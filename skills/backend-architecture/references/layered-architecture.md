# Layered architecture

Separating a backend into layers gives each piece one job and makes the
dependency direction obvious. It is the right default for most Node.js
services. This file covers the layers, the request lifecycle, the rules
between layers, and when to strengthen the model with ports and adapters.

## The layers

```text
HTTP request
  -> Router          endpoints, methods, versioning, middleware order
  -> Middleware      auth, request validation, rate limiting, correlation id
  -> Controller      read input, call one service method, shape the response
  -> Service         business rules, workflow order, transaction boundary
  -> Repository      queries and persistence for one aggregate
  -> Model / ORM     schema, constraints, indexes
  -> Database
Response <- central error handler and response helpers
```

| Layer | Owns | Must not |
|---|---|---|
| Router | Paths, methods, route groups, `/v1` prefixes, which middleware runs | Contain logic beyond wiring |
| Middleware | Cross-cutting request concerns | Make business decisions |
| Controller | Parsing params, query, body; calling the service; status codes; response shape | Run queries, hold business rules, catch-and-swallow errors |
| Service | Rules, permissions that depend on data, orchestration, transactions | Import `express`/`fastify` types, read `req`, set status codes |
| Repository | SQL or ORM calls, mapping rows to domain objects, DB error translation | Decide business outcomes, know about HTTP |
| Model | Field types, constraints, indexes, relations | Call services or send email from hooks |

Dependencies only point down the list. A repository never imports a service;
a service never imports a controller.

## A complete slice

```ts
// orders/orders.routes.ts
export function ordersRouter(c: OrdersController): Router {
  const r = Router();
  r.post("/", requireAuth, validate(PlaceOrderBody), c.place);
  r.get("/:id", requireAuth, c.get);
  return r;
}

// orders/orders.controller.ts
export class OrdersController {
  constructor(private orders: OrderService) {}
  place = async (req: Request, res: Response) => {
    const order = await this.orders.place(req.user.id, req.body.items);
    res.status(201).json(ok(toOrderDto(order)));
  };
  get = async (req: Request, res: Response) => {
    res.json(ok(toOrderDto(await this.orders.get(req.user.id, req.params.id))));
  };
}

// orders/orders.service.ts
export class OrderService {
  constructor(private repo: OrderRepository, private catalog: CatalogApi) {}
  async get(userId: string, id: string) {
    const order = await this.repo.findById(id);
    if (!order || order.userId !== userId) throw new NotFoundError("ORDER_NOT_FOUND", "Order not found");
    return order;
  }
}
```

Express 5 forwards rejected promises from async handlers to the error
handler. On Express 4, wrap handlers (`asyncHandler`) or errors will hang the
request. Fastify and NestJS handle async errors natively.

## Validation lives in two places

- **Input validation** at the edge: shape, types, required fields, lengths.
  Schema validators (zod, valibot, class-validator, Fastify JSON schema) in
  middleware or the controller. Fails with 400.
- **Business validation** in the service: "the coupon has expired", "stock
  is insufficient", "this user cannot approve their own expense". Fails with
  a typed domain error that the error handler maps to 409, 422, or 403.

Do not push business validation into request schemas, and do not re-check
types deep in the service.

## Thin controllers, not anaemic services

A controller longer than about 15 lines per handler usually holds business
logic. Move it to the service. The opposite failure is a service that only
forwards to the repository while the rules live in controllers or SQL. If a
service method is a one-line pass-through for every method, ask whether the
layer is earning its place (see the small-CRUD case in `decision-guide.md`).

## Fat services

A service that grows past a few hundred lines with unrelated methods is a
god class. Split by use case or sub-domain (`OrderPlacement`,
`OrderCancellation`, `OrderQueries`), not by technical role. Use
`service-layer` to pull shared vendor mechanics out into services that the
use cases call.

## Transactions belong to the service

The service knows which writes must succeed together, so it opens the
transaction. Repositories accept a transaction handle and never commit on
their own. See `repository-and-data-layer.md` for the unit-of-work shape.

## Ports and adapters (clean or hexagonal)

Plain layering lets the service depend on concrete repositories. Ports and
adapters invert that: the core defines interfaces (ports) for everything it
needs from outside, and infrastructure implements them (adapters).

```text
          driving adapters                    driven adapters
   HTTP controller, CLI, queue consumer   Postgres repo, Stripe client, SES mailer
                 │                                     ▲
                 ▼                                     │ implements
           ┌─────────────────── core ──────────────────┴──┐
           │ use cases  ──uses──>  ports (interfaces)     │
           │ domain entities, value objects, rules        │
           └──────────────────────────────────────────────┘
```

Rules: the core imports nothing from frameworks, ORMs, or SDKs; adapters
import the core; the composition root connects them.

**Adopt it when** business rules are complex enough to deserve tests with no
infrastructure, when you have or expect several implementations of a
dependency (two payment providers, a sandbox and a live API), or when the
same use case is driven from HTTP, a CLI, and a queue.

**Skip it when** the service is mostly CRUD, the team is small and the domain
simple, or the only reason is that a blog said so. Partial adoption is
normal: put ports around the payment gateway and the mailer, and keep the
ORM in plain repositories.

## Framework notes

- **Express**: no structure is imposed; the composition root is usually
  `app.ts` or `server.ts`. Keep `app` construction separate from `listen` so
  tests can import the app without opening a port.
- **Fastify**: use plugins for encapsulation (`fastify.register`) and
  `decorate` for shared dependencies; schemas on routes do input validation
  and serialisation.
- **NestJS**: modules, providers, and controllers already map to these
  layers. The common mistake is injecting the ORM client (or a TypeORM
  `Repository<Entity>`) straight into controllers or into many services
  across modules. Keep data access behind the owning module's providers and
  export only services from a module.

## Anti-patterns

| Smell | Why it hurts | Move |
|---|---|---|
| Controller calls Prisma or Mongoose directly | Rules and queries cannot be reused or tested without HTTP | Service plus repository, or at least a service |
| Service takes `req` or returns `res.status(...)` | Logic cannot be called from a queue, CLI, or test | Pass plain values in, return values or throw domain errors |
| Repository sends an email or checks permissions | Side effects hidden in data access | Move to the service |
| Mongoose `post('save')` hook calls another module | Invisible coupling and ordering | Explicit call or domain event from the service |
| A `common/` or `utils/` folder with business logic | Ownership lost, everything imports it | Move each function into the module that owns the rule |
| Every layer for a health-check endpoint | Ceremony with no payoff | Route straight to a small handler |

## Checks

- No file under a controller folder imports the ORM client or driver.
- No file under services or domain imports `express`, `fastify`, or
  `@nestjs/common` HTTP exceptions (NestJS DI decorators are fine).
- Enforce both with dependency-cruiser rules (`testing-and-fitness.md`).
