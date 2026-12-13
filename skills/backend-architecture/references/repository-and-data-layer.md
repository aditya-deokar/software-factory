# Repository pattern and the data layer

A repository gives the rest of the code a collection-like interface to
persisted data and hides how the data is stored. It earns its place when it
keeps queries out of business logic, translates storage errors, and lets
logic be tested without a database. It is dead weight when it only renames
ORM calls.

## When to add a repository

| Situation | Decision |
|---|---|
| Queries are scattered through controllers and services | Add repositories per aggregate |
| The same query (with the same filters and joins) is written in three places | Add a repository method |
| Business logic needs unit tests without a database | Repository interface plus an in-memory fake |
| A storage swap is planned or two stores serve one aggregate | Repository interface with one adapter per store |
| Small CRUD service, ORM already gives typed queries, logic is trivial | Skip it; call the ORM from the service |
| Reporting or analytics queries | A query object or read model, not the aggregate repository |

"We might switch databases one day" is not a reason. Switching databases
changes far more than the repository.

## Shape of a good repository

```ts
// orders/order.repository.ts  (contract, owned by the orders module)
export interface OrderRepository {
  findById(id: OrderId, tx?: Tx): Promise<Order | null>;
  findForCustomer(customerId: string, page: PageRequest): Promise<Page<OrderSummary>>;
  create(input: NewOrder, tx?: Tx): Promise<Order>;
  updateStatus(id: OrderId, from: OrderStatus, to: OrderStatus, tx?: Tx): Promise<boolean>;
}
```

- Methods name intent (`findForCustomer`), not storage verbs (`selectWhere`).
- Inputs and outputs are domain types or DTOs, not ORM entities. Returning a
  Mongoose document or a Prisma model with lazy relations leaks the ORM into
  every caller.
- One repository per aggregate (an order and its line items), not per table.
- No generic `BaseRepository<T>` with `findAll(filter: any)`. It exposes the
  whole table to every caller and makes every query possible, so none is
  designed.

```ts
// orders/infra/prisma-order.repository.ts
export class PrismaOrderRepository implements OrderRepository {
  constructor(private db: PrismaClient) {}

  async findById(id: OrderId, tx?: Tx) {
    const row = await (tx ?? this.db).order.findUnique({ where: { id }, include: { items: true } });
    return row ? toOrder(row) : null;
  }

  async create(input: NewOrder, tx?: Tx) {
    try {
      const row = await (tx ?? this.db).order.create({ data: fromNewOrder(input), include: { items: true } });
      return toOrder(row);
    } catch (e) {
      if (isPrismaUniqueViolation(e)) throw new ConflictError("ORDER_DUPLICATE", "Order already exists");
      throw e;
    }
  }

  async updateStatus(id: OrderId, from: OrderStatus, to: OrderStatus, tx?: Tx) {
    const { count } = await (tx ?? this.db).order.updateMany({ where: { id, status: from }, data: { status: to } });
    return count === 1; // false means someone else changed it first
  }
}
```

The repository translates storage errors (unique violation, foreign key,
serialization failure) into domain errors. Callers never see `P2002` or
`23505`.

## Transactions

The service decides the boundary; the repository takes part.

```ts
// A tiny unit of work: one function the service can wrap steps in
export interface UnitOfWork {
  run<T>(work: (tx: Tx) => Promise<T>): Promise<T>;
}

export class PrismaUnitOfWork implements UnitOfWork {
  constructor(private db: PrismaClient) {}
  run<T>(work: (tx: Tx) => Promise<T>) {
    return this.db.$transaction((tx) => work(tx));
  }
}

// service
await this.uow.run(async (tx) => {
  const order = await this.orders.create(input, tx);
  await this.stock.reserve(order.items, tx);
  await this.outbox.add({ type: "order.placed", orderId: order.id }, tx);
});
```

Equivalents: `pool.connect()` then `BEGIN`/`COMMIT`/`ROLLBACK` and
`client.release()` in `finally` for `pg`; `db.transaction(async (tx) => ...)`
for Drizzle and Knex; `session.withTransaction(...)` for Mongoose, which needs
a replica set or sharded cluster.

Rules:

- Never call an external API or send email inside a database transaction. A
  slow vendor holds locks; a rollback cannot unsend the email. Write an
  outbox row in the transaction and send afterwards.
- Keep transactions short and inside one module's data. A transaction that
  spans two modules' tables is a boundary problem (`modular-monolith.md`).
- For check-then-write races, use a conditional update (the `updateStatus`
  above), a unique constraint, `SELECT ... FOR UPDATE`, or a version column.
  Do not rely on reading first and writing later.

## Optimistic concurrency

```sql
UPDATE orders SET status = $1, version = version + 1
WHERE id = $2 AND version = $3;   -- 0 rows means a concurrent edit; retry or report 409
```

## Pagination, filtering, sorting

- Default page size and a hard maximum (for example 20 and 100). Never let
  a client request an unbounded list.
- Prefer keyset (cursor) pagination for large or append-heavy tables:
  `WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC LIMIT $3`.
  Offset pagination gets slower with depth and skips or repeats rows when
  data changes between pages.
- Whitelist sortable and filterable fields. Map API names to columns in the
  repository; never pass a client string into `ORDER BY` or a Mongo filter
  object (`{ $where: ... }` and operator injection).
- Every filter plus sort combination you expose needs an index that serves
  it (`schema-and-indexing.md`).

```ts
export type PageRequest = { limit: number; cursor?: string };
export type Page<T> = { items: T[]; nextCursor: string | null };
```

## Query objects and read models

Lists, dashboards, and reports often need joins across aggregates and
projections that do not match the write model. Put them in a dedicated query
class (`OrderReports`) that returns DTOs directly, with raw SQL if that is
clearest. This is the lightweight half of CQRS, and usually all you need.

## N+1 queries

The most common data-layer performance bug. A loop that calls
`findById` per item, or an ORM relation loaded lazily in a loop. Fix with
`include`/`populate` for small fan-out, a single `WHERE id = ANY($1)` (or
`$in`) query plus a map, or a DataLoader in GraphQL resolvers. Detect it by
logging query counts per request in development.

## Testing

- Repositories: integration tests against a real database (Testcontainers
  or a disposable Compose service), covering mapping, constraints, the error
  translation, and pagination edges.
- Services: an in-memory fake implementing the same interface, run through
  the same contract tests as the real repository so the fake cannot drift
  (`testing-and-fitness.md`).
- Do not mock the ORM client method by method. Those tests break on every
  refactor and prove nothing about the real queries.

## Anti-patterns

| Smell | Move |
|---|---|
| Repository returns ORM documents that callers mutate and `.save()` | Return plain domain objects; persist through the repository |
| `findAll()` then filter in JavaScript | Push the filter into the query with an index |
| Service builds SQL strings | Move the query into the repository or a query object |
| Repository method per screen (`findForDashboardV2`) | Query object for read models; keep the aggregate repository small |
| One repository used by three modules | Only the owning module uses it; others call the module's API |
