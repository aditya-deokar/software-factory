# Schema design and indexing

The schema encodes which facts the system keeps and which invariants the
database enforces. Indexes decide which queries stay fast as data grows.
Both should be designed from the access patterns, measured, and changed
through migrations.

## SQL or document store

| Choose relational (PostgreSQL, MySQL) when | Choose a document store (MongoDB) when |
|---|---|
| Data is relational, with many-to-many links and ad hoc joins | Data is read and written as self-contained aggregates |
| Invariants span rows (unique, foreign keys, checks) | Shape varies per record, or evolves quickly |
| You need multi-row transactions routinely | Most operations touch one document |
| Reporting and analytics run on the same data | Access patterns are known and few |

Postgres with `jsonb` covers many "flexible field" needs. Choose MongoDB for
an aggregate-shaped domain, not to avoid writing migrations; schemaless at
the database means the schema lives, unenforced, in the code.

## Modelling relationships

| Relationship | Relational | Document |
|---|---|---|
| One-to-one | Same table, or a table sharing the primary key | Embed |
| One-to-few (addresses on a user) | Child table with FK | Embed an array |
| One-to-many, bounded (line items in an order) | Child table with FK | Embed if always read together and bounded |
| One-to-many, unbounded (API hits per client) | Child table with FK and an index on it | Reference from the child; never an ever-growing array in the parent |
| Many-to-many | Join table with a composite unique key | Array of ids on the side with fewer, or a link collection |

Embed when the data is read together, owned by the parent, bounded in size,
and not updated independently at high rates. Reference when it is shared,
unbounded, or queried on its own. MongoDB documents cap at 16 MB, and large
documents slow every read long before that.

Duplicating a field (the product name on an order line) is correct when it
records a historical fact. It is a bug when it is meant to stay in sync and
nothing keeps it so.

## Constraints belong in the database

Application validation is not enough under concurrency. Use the database:

```sql
CREATE TABLE api_keys (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  client_id   uuid NOT NULL REFERENCES clients(id) ON DELETE CASCADE,
  key_hash    text NOT NULL UNIQUE,                 -- store a hash, never the raw key
  status      text NOT NULL CHECK (status IN ('active', 'revoked')),
  created_at  timestamptz NOT NULL DEFAULT now(),
  revoked_at  timestamptz
);
CREATE INDEX api_keys_client_id_idx ON api_keys (client_id); -- Postgres does not index FK columns for you
```

In Mongoose, `required`, `enum`, `min`, `match`, and `unique` declare intent,
but `unique` is an index, not a validator, and MongoDB can add JSON Schema
validation at the collection level (`$jsonSchema`) for enforcement outside
the app.

## Mongoose schemas

```ts
const userSchema = new Schema(
  {
    email: { type: String, required: true, lowercase: true, trim: true },
    passwordHash: { type: String, required: true, select: false },
    role: { type: String, enum: ["owner", "member"], default: "member" },
  },
  { timestamps: true },
);
userSchema.index({ email: 1 }, { unique: true });

userSchema.methods.verifyPassword = function (plain: string) {
  return argon2.verify(this.passwordHash, plain);   // or bcrypt.compare
};
userSchema.statics.findByEmail = function (email: string) {
  return this.findOne({ email: email.toLowerCase() }).select("+passwordHash");
};
```

- `select: false` keeps secrets out of default queries.
- Hash passwords with argon2id or bcrypt in the service or a `pre("save")`
  hook that runs only when the field changed (`this.isModified("passwordHash")`).
- Middleware (`pre`/`post` hooks) is fine for data-shape concerns (hashing,
  normalising, timestamps). Business side effects in hooks (send email,
  call another module) are hidden coupling; do them in the service.
- `findOneAndUpdate` and `updateMany` skip `save` middleware and validators
  unless `runValidators: true` is set. Know which path your writes take.
- Virtuals are computed and not stored; they cannot be queried or indexed.

## Migrations

- Every schema change is a versioned migration checked into the repo
  (Prisma Migrate, Drizzle Kit, Knex, node-pg-migrate, migrate-mongo).
- Make changes backward compatible across a deploy: expand (add nullable
  column, dual-write), migrate data, then contract (drop the old column) in a
  later release.
- Large backfills run in batches, outside the deploy's critical path.
- `CREATE INDEX CONCURRENTLY` in Postgres avoids blocking writes; it cannot
  run inside a transaction block, which some migration tools wrap by default.

## Indexing

An index is a sorted copy of some columns that lets the database find rows
without scanning. Every index speeds some reads and slows every write, uses
memory, and needs maintenance.

### Start from the queries

List the hot queries (from code, `pg_stat_statements`, the MongoDB profiler,
or APM), then design indexes for them. For each: the equality filters, the
sort, and the range filters.

**Compound index order (MongoDB's ESR guideline, which also works well for
B-trees in Postgres):** Equality fields first, then the Sort fields, then
Range fields.

```js
// Query: hits for one client in the last 24h, newest first
db.apiHits.find({ clientId: id, timestamp: { $gte: since } }).sort({ timestamp: -1 });
db.apiHits.createIndex({ clientId: 1, timestamp: -1 });   // E then S/R on the same field
```

A compound index on `(a, b, c)` serves queries on `a`, `a, b`, and `a, b, c`
(the leftmost prefix), not on `b` alone.

### Index types worth knowing

| Type | Use |
|---|---|
| Unique | Enforce a business key (email, key hash) |
| Partial / filtered | Index only relevant rows: `WHERE status = 'active'`, `partialFilterExpression` |
| Covering | Include the selected columns (`INCLUDE (...)` in Postgres) so the table is not touched |
| Multikey (MongoDB) | Automatic on array fields; at most one array field per compound index |
| Text / full-text | Keyword search; consider a search engine for relevance ranking |
| TTL (MongoDB) | Single-field date index with `expireAfterSeconds`; deletes old documents automatically |
| GIN (Postgres) | `jsonb`, arrays, full-text |

### Prove it with an explain plan

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM api_hits WHERE client_id = $1 AND ts >= now() - interval '1 day' ORDER BY ts DESC LIMIT 50;
-- Want: Index Scan or Index Only Scan on the new index; rows examined close to rows returned
```

```js
db.apiHits.find({ clientId: id, timestamp: { $gte: since } }).sort({ timestamp: -1 }).explain("executionStats");
// Want: IXSCAN, no in-memory SORT stage, totalDocsExamined close to nReturned
```

Run explains against data with production-like size and distribution. On a
tiny table the planner will scan regardless.

### Selectivity

An index on a low-cardinality field alone (`status` with three values, a
boolean) rarely helps. Put such fields after a selective one in a compound
index, or use a partial index.

### Removing indexes

Unused indexes cost writes for nothing. Find them with
`pg_stat_user_indexes` (`idx_scan = 0` over a representative period) or
MongoDB `$indexStats`, confirm no rare job needs them, and drop them in a
migration.

### Building indexes in production

Turn off Mongoose `autoIndex` in production and build indexes through a
migration or deploy step, so a large build is a deliberate act. MongoDB
builds indexes online since 4.2, but they still consume I/O.

## Worked example: an API monitoring backend

Entities: `User` (people who log in), `Client` (an organisation using the
API), `ApiKey` (credentials for a client), `ApiHit` (one logged request).

| Entity | Shape decision | Indexes |
|---|---|---|
| User | Own collection/table; password hash `select: false` | Unique on email |
| Client | Own collection; users linked by membership with a role | Unique on slug |
| ApiKey | Belongs to a client; store a hash and a short visible prefix | Unique on hash; index on client id |
| ApiHit | High-volume, append-only, time-ordered; reference client and key by id | `(clientId, timestamp desc)`; TTL on timestamp for retention; consider a MongoDB time-series collection or Postgres partitioning by time |

Dashboards that aggregate hits per minute should read from a rollup
collection or materialised view updated incrementally, not aggregate raw hits
on every page load.

## Anti-patterns

| Smell | Move |
|---|---|
| Index on every field "just in case" | Index for measured queries; drop unused ones |
| Unbounded array of child ids in a parent document | Reference from the child |
| Uniqueness checked only in application code | Unique index or constraint |
| Schema changes applied by hand in production | Versioned migrations |
| Raw API keys or tokens stored | Hash them; show the raw value once |
| Business side effects in ORM hooks | Explicit service calls or events |
