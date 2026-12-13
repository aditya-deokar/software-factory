# Modular monolith

One deployable application, split internally into business modules with
enforced boundaries. It gives most of the ownership and isolation benefits of
services without the network, distributed data, and operational cost. For a
growing product with several business domains and one team or a few, it is
usually the right shape.

Layered architecture and modular monoliths are complementary: layers split
responsibilities inside a module; modules split the system by business
capability.

```text
Traditional monolith         Modular monolith                 Microservices
controllers/                 modules/                         orders-service/   (own repo or package, own DB)
services/                      orders/   (layers inside)      catalog-service/
repositories/                  catalog/                       identity-service/
models/                        identity/                      + network, discovery, tracing,
(split by technical role)      shared/   (small kernel)         distributed data, deploy pipelines
                             one process, one deploy
```

## Finding module boundaries

Start from business capabilities and the language people use, not from
tables.

- Which nouns mean different things to different teams? "Product" in the
  catalog (description, images) differs from "product" in inventory (stock,
  reservations). Different meaning signals different bounded contexts.
- Which data changes together, in one transaction? That data belongs in one
  module.
- Which rules change for the same reason, requested by the same people?
- Which parts could plausibly be owned by a different team one day?

Candidate modules for an ecommerce backend, as an example of the reasoning,
not a template:

| Module | Owns | Depends on |
|---|---|---|
| Identity | Users, credentials, sessions | none |
| Catalog | Products, variants, categories | none |
| Inventory | Stock, reservations | Catalog (product ids) |
| Orders | Order lifecycle | Catalog, Inventory, Payments (through APIs or events) |
| Payments | Payment intents, refunds | Payment provider adapter |
| Notifications | Email, SMS, push | Events from other modules |

Create a module when the code for it exists or is being written now. Do not
scaffold empty modules for the future.

## Module structure

```text
src/
  modules/
    orders/
      index.ts               # the public API: the only file others may import
      orders.module.ts       # wiring for this module (factory or Nest module)
      api/                   # router, controllers, DTOs (HTTP edge)
      application/           # services / use cases
      domain/                # entities, value objects, domain errors, events
      infra/                 # repositories, ORM models, external adapters
    catalog/
      index.ts
      ...
  shared/
    kernel/                  # Money, Id types, Result, base error classes
    infra/                   # db pool, logger, config, event bus
  app.ts                     # composition root
```

Smaller modules can be flat (`orders.controller.ts`, `orders.service.ts`,
`orders.repository.ts`). The boundary rule matters; the folder depth does
not.

## The public API

`index.ts` exports what other modules may use: a facade or service
interface, DTO types, and event types. Nothing else.

```ts
// modules/catalog/index.ts
export type { ProductSnapshot } from "./application/dto";
export type { CatalogApi } from "./application/catalog-api";
export { createCatalogModule } from "./catalog.module";
```

```ts
// modules/catalog/application/catalog-api.ts
export interface CatalogApi {
  getSnapshots(ids: string[]): Promise<ProductSnapshot[]>;
}
```

Orders depends on `CatalogApi`, receives it through its constructor, and
never sees catalog repositories or tables.

## Communication between modules

| Need | Use |
|---|---|
| A query whose answer is needed now (price, availability) | Synchronous call to the other module's public API |
| A command that must succeed or fail with the caller | Synchronous call, inside one transaction only if both modules share the database and the boundary is deliberate |
| "Something happened" that others react to (order placed, user registered) | Domain or integration event |
| Work that may be slow or fail independently | Event plus an async handler, with an outbox if it must not be lost |

**Domain events** stay inside a module and describe its own state changes.
**Integration events** cross module boundaries and are part of the public
API: versioned, small, carrying ids and the facts consumers need.

An in-process event bus is enough inside one deployable:

```ts
export interface EventBus {
  publish<E extends IntegrationEvent>(event: E): Promise<void>;
  subscribe<E extends IntegrationEvent>(type: E["type"], handler: (e: E) => Promise<void>): void;
}
```

Know what an in-process bus does not give you: if the process dies after the
database commit and before a handler runs, the reaction is lost. When it
must not be lost, write events to an outbox table in the same transaction and
dispatch from there. When handlers move to another process, that is a broker
decision: use `rabbitmq-engineering`.

## Data ownership

- Each module owns its tables or collections. Only its repositories touch
  them.
- Prefix or schema-separate tables per module (`orders.orders`,
  `catalog.products` in Postgres schemas) so ownership is visible.
- No foreign keys across module boundaries if you may extract the module
  later; store the id and validate through the API. Within one module, use
  foreign keys freely.
- A report that needs data from many modules reads from a read model fed by
  events, or from a reporting replica, not by joining across modules in
  application code.

## The shared kernel

Keep `shared/` small and stable: value types (Money, ids), base error
classes, the event bus contract, and infrastructure connectors. Anything with
business rules belongs in the module that owns the rule. A shared folder that
keeps growing is a sign that boundaries are wrong.

## Breaking cycles

A cycle (Orders imports Customers, Customers imports Orders) means the
boundary or the direction is wrong. Options, in order of preference:

1. Move the shared concept to the module that really owns it.
2. Invert one direction with an event (Customers reacts to `order.placed`
   instead of Orders calling Customers).
3. Have the lower module define an interface that the higher module
   implements, wired in the composition root.
4. Merge the two modules if they always change together.

Lazy imports, `forwardRef` in NestJS, and moving code into `shared/` hide the
cycle without fixing it.

## Enforcing boundaries

Write the rules as a dependency check that fails CI:

- A module may import another module only through its `index.ts`.
- `domain/` imports nothing from `infra/`, `api/`, or framework packages.
- No cycles between modules.

dependency-cruiser rules for these are in `testing-and-fitness.md`. In
NestJS, export only the facade providers from each module and keep
repositories unexported.

## Preparing for extraction

A module is ready to become a service when it has its own data with no
cross-module joins or foreign keys, talks to others only through its API and
events, and its API calls would survive network latency and failure (no
chatty loops, explicit timeouts). Extract when there is a reason: independent
scaling, a separate team and release cadence, or fault isolation. See
`distributed-architecture.md`.

## Anti-patterns

| Smell | Move |
|---|---|
| `import { OrderRepo } from "../orders/infra/order.repo"` in another module | Use the orders public API |
| One transaction writes three modules' tables | Rethink the boundary, or use events with an outbox |
| Shared `models/` folder with every entity | Move each model into its owning module |
| Modules that always change together | Merge them |
| Module per table | Group by capability; one module owns several tables |
