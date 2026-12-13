# Decision guide

Patterns are answers. This file starts from the question. Use it to choose a
shape, to check a decision before writing code, and to recognise when the
right move is to add nothing.

Three ideas that are often confused: **layered architecture** separates
responsibilities inside a deployable; a **modular monolith** organises one
deployable by business capability; **distributed architecture** spreads
capabilities across deployables that talk over a network. They stack: a
modular monolith has layers inside each module, and each microservice has
layers inside it.

## Choosing the shape

| Shape | Choose when | Not when |
|---|---|---|
| Simple layers (routes, handlers or controllers, a data module) | Small app, one domain, few people, logic mostly CRUD | Several domains are already tangled |
| Layers with services and repositories | Real business rules; logic needs tests without a DB; queries repeat | Every service method is a pass-through |
| Modular monolith | Several business domains, growing team, boundaries leaking, independent deploy not needed | One small domain |
| Ports and adapters (clean, hexagonal) inside a module | Complex rules, several implementations of a dependency, several entry points (HTTP, CLI, queue) | CRUD with no meaningful rules |
| Separate services | Independent scaling, separate team cadence, fault isolation, different runtime; ops maturity in place | "Microservices are modern"; one team; no tracing or CI per service |
| CQRS (separate read models) | Reads and writes differ sharply in shape or load; heavy reporting | Default; a query object usually suffices |
| Event sourcing | Audit history is the product (ledgers), temporal queries are core | Almost everything else |

Move up this table only when the current shape is causing a named problem.
Each step up adds files, indirection, and concepts that everyone must learn.

## Problem to move

| Problem discovered | Likely move | First check |
|---|---|---|
| Controller contains business logic | Move it to a service; keep the controller to input, call, response | Is there a second caller or a test that needs it? If neither, a Low |
| Same mechanics duplicated across flows | Extract a shared service (`service-layer`) | Are they really the same, or coincidental twins? |
| Service imports the ORM everywhere and is hard to test | Repository, or a port for the hard-to-fake part | Would a test database be simpler than a fake? |
| Modules import each other's internals | Public API per module plus a dependency rule | Do these modules always change together? Then merge |
| Circular imports | Fix ownership or direction (see `modular-monolith.md`) | Run madge; list each cycle |
| A growing `utils/` or `common/` | Move domain functions into owning modules | Keep only domain-free helpers in shared |
| `process.env` everywhere | Validated config module, injected slices | Which values are secrets? |
| Connections opened per request | One pool at startup with shutdown | Check the database's connection limit and instance count |
| Business logic hard to test | Constructor injection plus fakes | Is the logic substantial enough to deserve unit tests? |
| Inconsistent error responses | Error hierarchy plus one handler | Which clients parse the current shapes? |
| Slow queries | Read the explain plan; index or rewrite | Is it N+1 rather than a missing index? |
| Services fail together | Timeouts, circuit breakers, bulkheads, async where possible | Is it a distributed monolith that should be merged? |
| Heavy background work in request handlers | Job queue or messaging (`rabbitmq-engineering` for brokers) | Does an existing job system already fit? |

## Worked scenarios

Each gives the decision and the rule that drives it. Use them to check your
reasoning on similar repos.

### 1. A small CRUD backend that does not need repositories

Eight endpoints over four Prisma models, no rules beyond validation, two
developers. Someone asks to "make it clean architecture".

**Decision:** keep routes, thin handlers, and Prisma calls in one service
file per resource. Add a central error handler and validated config if they
are missing. Do not add repositories, interfaces, or a container.
**Why:** hard rule 2 (a pattern needs a problem). Prisma is already a typed
data mapper; a repository would rename its calls. Revisit when real business
rules or a second data source appear.

### 2. A growing SaaS that needs a modular monolith

Billing, accounts, projects, and notifications in folders by technical role;
billing changes break projects; three teams step on each other.

**Decision:** reorganise into modules by capability, one at a time, starting
with the most independent (notifications), each with an `index.ts` public
API, owned tables, and a dependency-cruiser rule that blocks new cross-module
internal imports. Keep one deployable.
**Why:** hard rules 5 and 13; boundaries are the problem, not deployment.
Splitting into services would add network failure to a coupling problem.

### 3. A tightly coupled app with circular dependencies

madge reports `user.service -> order.service -> user.service` and four more
cycles. Fixes so far used lazy `require`.

**Decision:** list each cycle, find which side owns the shared concept, and
fix direction: move the concept, replace one direction with an event, or
invert it with an interface. Add `no-circular` to CI with a baseline so new
cycles fail immediately.
**Why:** hard rule 4; lazy imports hide the cycle and break at runtime in
surprising orders.

### 4. A payment module that needs several providers

Stripe is wired into the checkout service; the business is adding Razorpay
for one region.

**Decision:** define a `PaymentGateway` port owned by payments (charge,
refund, parse webhook), implement one adapter per provider, choose by region
in a registry built in the composition root, and run one contract test suite
against both adapters (with provider test modes) and a fake.
**Why:** hard rule 2 cuts both ways: here the problem is real (two
implementations, external systems that are slow to test against, a choice
made by configuration), so open/closed and dependency inversion pay off.
Rule 6 keeps the provider choice in the composition root.

### 5. A distributed application with partial failures

Orders calls inventory and pricing over HTTP; when pricing slows down, order
requests pile up and the orders service runs out of connections.

**Decision:** timeouts on every outbound call within a request budget, a
circuit breaker around pricing with a cached-price fallback where the
business accepts it, a bulkhead (separate concurrency limit) per dependency,
and retries only on idempotent reads. Then ask whether pricing should be
called synchronously at all, or its data replicated by events.
**Why:** partial failure is the default in distributed systems; one slow
dependency must not exhaust shared resources (`distributed-architecture.md`,
reliability patterns). Hard rule 2 still applies: try the reliability
patterns before redrawing service boundaries.

### 6. A backend with poorly designed MongoDB indexes

Dashboards on an `apiHits` collection time out; there are separate
single-field indexes on `clientId`, `timestamp`, `status`, and `method`.

**Decision:** profile the actual queries, replace the single-field indexes
with a compound `{ clientId: 1, timestamp: -1 }` (equality, then sort and
range), add a TTL for retention, verify with `explain("executionStats")`, drop
indexes `$indexStats` shows unused, and move per-minute aggregates to a
rollup collection.
**Why:** hard rule 10; indexes follow queries, and every unused index slows
the very high write rate of a hits collection.

### 7. Database connections managed badly

A `getDb()` helper calls `new Pool()` on each call; production sees
"too many clients" errors during traffic spikes.

**Decision:** one pool created at startup in the composition root, sized
from the database limit divided by instances, injected into repositories,
with an `error` handler, a readiness check, and `pool.end()` on shutdown.
**Why:** hard rule 9. Pools are meant to be shared; per-call pools defeat
pooling and exhaust the server.

### 8. Business logic welded to Express

Discount and eligibility rules live inside Express handlers that read
`req.user` and call `res.status()` mid-logic; the same rules are now needed
in a nightly job.

**Decision:** write characterisation API tests, extract the rules into a
service that takes plain values and returns results or throws domain errors,
make the handler a thin adapter, map errors in the central handler, and call
the same service from the job's own composition root.
**Why:** hard rule 3. Logic that depends on `req` and `res` cannot run
anywhere else, and the second caller makes the extraction pay for itself.

## Before a significant change

Answer in writing (the decision record in the skill body):

1. Why is this shape appropriate here, with evidence from the repo?
2. Which existing problem does it solve?
3. Which alternatives did you consider, including doing nothing?
4. What complexity does it add, and who maintains it?
5. Which modules and layers are affected?
6. How do existing API consumers keep working?
7. How will you prove it works and the boundary holds?

If the answer to 2 is vague, stop. The change is premature.

## ADR template

```markdown
# ADR-NNNN: <decision in a short phrase>

Status: proposed | accepted | superseded by ADR-MMMM
Date: YYYY-MM-DD

## Context
The problem, with evidence (files, incidents, measurements).

## Decision
What we will do, in a few sentences.

## Alternatives considered
Each option and why it lost, including doing nothing.

## Consequences
What gets easier, what gets harder, what we must now maintain, and how we
will know if this was wrong.
```

Store ADRs where the repo keeps docs (`docs/adr/` is common). Never edit an
accepted ADR's decision; supersede it with a new one.
