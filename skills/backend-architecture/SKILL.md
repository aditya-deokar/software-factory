---
name: backend-architecture
description: >
  Understand, audit, design, and evolve backend architecture from what the
  code shows: layers, modules, dependency direction, dependency injection,
  configuration, connectors, the data layer, and error contracts. Use when
  asked to "audit the architecture", "make this clean/layered/hexagonal",
  split a monolith or go microservices, build a modular monolith, add DI or
  a repository layer, untangle circular imports, centralize config or
  connection handling, fix fat controllers or god classes, or review schema
  and index design; and before adding any new layer, module, or abstraction.
  Not for messaging topology (rabbitmq-engineering) or extracting one
  duplicated helper (service-layer).
license: MIT
compatibility: >
  Plain markdown, any harness. Examples are TypeScript on Node.js 18+ with
  Express, Fastify, and NestJS variants, plus PostgreSQL (pg, Prisma) and
  MongoDB (Mongoose); the rules carry to any backend language. Dependency
  graph checks use madge or dependency-cruiser through npx, which downloads
  them unless the repo already has them; ask before adding either as a dev
  dependency. Index work needs read access to a database with realistic data.
metadata:
  author: software-factory
  version: "1.0"
  signals: "[architecture-drift]"
allowed-tools: Bash(node:*) Bash(npm *) Bash(npx *) Bash(git:*) Bash(docker *)
---

# Backend architecture

Most architecture damage comes from two opposite mistakes: business rules
smeared across controllers, models, and SQL until nothing can change safely,
and patterns stacked on a small app until every change touches six files.
This skill is the judgement between them. It works from what the code shows,
names the problem before the pattern, and changes structure one proven step
at a time. The references hold the detail; open only the ones the task needs.

Default tier: `frontier` for design and audits, `balanced` for carrying out
a design that already exists (see `model-routing`).

## Where it runs

| Beat | What this skill adds |
|---|---|
| Aim | The judge is a dependency check plus unchanged behaviour, not "the folders look cleaner" |
| Spec | A new module boundary, a service split, or a cross-module refactor is spec-sized: put the decision record below in the tech spec |
| Build | Discover, Assess, Decide, Implement |
| Prove | Architecture tests and before/after behaviour through `test-evidence` |
| Record | Decisions go in an ADR; root causes go to `agent-memory` |

Neighbours: `service-layer` owns the boundary-versus-service split and
extracting shared mechanics. `rabbitmq-engineering` owns broker topology,
acks, and retries. This skill decides where those pieces sit in the system
and which way the dependencies point.

## Pick the mode first

| Asked for | Deliver |
|---|---|
| Design ("how should we structure", "should we split") | Current-state map, the problem, two or three options with costs, the choice, an incremental plan. No code. |
| Audit | Findings by severity with file references, a dependency picture, a ranked fix list. Read-only. |
| Implementation | The change in the repo's conventions, wiring, tests, a passing dependency check, an updated doc or ADR |

Do not restructure folders, add a framework, or add a DI container unless
the task asks for it. Propose first.

## Hard rules

Break one of these and the change is wrong, however tidy it looks.

1. **Map before you move.** Every claim cites a file. Never assume a layer,
   module, or convention exists because it usually does.
2. **A pattern needs a problem.** Name the pain it removes and the simpler
   option you rejected. A five-endpoint CRUD app does not need repositories,
   ports, or a container; a monolith with three modules does not need
   microservices.
3. **HTTP stays at the edge.** Controllers own the request and the response.
   Services never see `req`, `res`, status codes, or framework types.
4. **Dependencies point one way.** Edge to service to data, and toward the
   domain. No cycles between layers or modules; fix the direction instead of
   hiding a cycle behind a lazy `require` or a forward reference.
5. **Modules talk through their front door.** Never import another module's
   internals, never call its repository, never write its tables. Use its
   public API or an event.
6. **Construction happens in one place.** Wire dependencies in a composition
   root. No `new PrismaClient()` or `mongoose.connect()` inside a service, no
   service locator, no hidden module-level singletons in business code.
7. **Lifetimes match state.** A singleton holds nothing request-specific.
   Per-request data (user, tenant, transaction) is passed or scoped.
8. **Config is read once and validated at startup.** Only the config module
   touches `process.env`. A missing required value stops the boot.
9. **One pool per resource per process.** Opened at startup, health-checked,
   closed on shutdown. Never a connection per request.
10. **Indexes follow queries.** No index without the query it serves and an
    explain plan that shows it used. No schema change without a migration.
11. **Errors are typed, mapped once, and never leak.** Business errors carry
    a code and no HTTP knowledge; one handler maps them to responses. Stack
    traces, SQL, and secrets never reach a client.
12. **Behaviour is preserved.** A structural change keeps API contracts,
    status codes, and data intact unless the task says otherwise. Refactors
    and features go in separate commits.
13. **A boundary worth stating is worth checking.** Encode it as a
    dependency rule or a test so it survives the next contributor.

## Workflow

### 1. Discover

Build a map with file references before proposing anything:

- Entry points, framework, runtime, monorepo layout, build and test commands.
- How a request travels: router, middleware, controller, service, data
  access, response. Follow two real endpoints end to end.
- Data: database, ORM or driver, where connections open, where transactions
  start, migrations.
- Wiring: how objects are constructed, whether there is a container, where
  config is read. Search `process.env`, `new PrismaClient`, `mongoose.connect`,
  `new Pool(`, `createClient(`, `@Injectable`, `container.register`.
- Module and import structure. Measure it:

```bash
npx madge --circular --extensions ts,js src/
npx -p dependency-cruiser depcruise src --include-only "^src" --output-type text | head -100
```

- Errors, response shape, logging, and what the tests already cover.

Search `agent-memory` before re-deriving a root cause. Recipes and a map
template are in [architecture-auditing.md](references/architecture-auditing.md).

### 2. Assess

Check the map against these dimensions: separation of concerns, the SOLID
principles, layer responsibilities, dependency direction, module boundaries,
DI and lifetimes, configuration, connectors and lifecycle, data layer,
errors and API consistency, observability, testability. Each finding uses
this shape:

| Field | Content |
|---|---|
| Where | `path/file.ts:line` |
| Today | What the code does, quoted or summarised |
| Problem | The rule it breaks and the evidence |
| Cost | What goes wrong because of it, concretely |
| Fix | The smallest change that removes the cost |
| Severity | Critical, High, Medium, or Low (scale in the auditing reference) |

Report a theoretical violation as a risk, never as a bug. A controller with
three lines of logic and no second caller is a Low at most.

### 3. Decide

Answer these before writing code. They go in the spec, the PR body, or an
ADR.

| # | Question |
|---|---|
| 1 | Which problem, with which evidence, does this solve? |
| 2 | Which options did you consider, including doing nothing? |
| 3 | What complexity does the choice add, and who pays it? |
| 4 | Which modules, layers, and files change? |
| 5 | How do existing callers and API consumers keep working? |
| 6 | What is the order of steps, and where can you stop safely? |
| 7 | How will you prove it works and that the boundary holds? |

Choose the shape with [decision-guide.md](references/decision-guide.md). It
has the decision rules, a problem-to-move table, and worked answers for the
common scenarios (small CRUD app, growing SaaS, circular imports, several
payment providers, partial failures, bad indexes, leaked connections,
logic welded to Express).

### 4. Implement

Follow the repo's language, framework, validator, logger, and DI style.
Move one seam at a time: introduce the new path, switch one caller, verify,
switch the rest, delete the old path. Every step leaves the build green.
When the change would touch more than one module's public API, stop and get
the plan approved.

Open the reference for the layer you are touching:
[layered-architecture.md](references/layered-architecture.md),
[repository-and-data-layer.md](references/repository-and-data-layer.md),
[modular-monolith.md](references/modular-monolith.md),
[dependency-injection.md](references/dependency-injection.md),
[configuration-and-connectors.md](references/configuration-and-connectors.md),
[errors-and-api-responses.md](references/errors-and-api-responses.md).

### 5. Prove

Folder moves prove nothing. Show:

- The existing test suite passes unchanged, or with changes you explain.
- The same requests return the same status codes and bodies before and
  after (an output pair or contract test through `test-evidence`).
- The dependency check passes: no cycles, no forbidden imports, enforced in
  CI if the repo has CI.
- Business logic you moved has unit tests that run without a database or
  HTTP server.
- For data changes: the migration runs forward on a copy, and the explain
  plan shows the index in use.

Recipes, including dependency-cruiser rules, are in
[testing-and-fitness.md](references/testing-and-fitness.md). List what you
could not verify.

### 6. Record

Write an ADR for every decision that would surprise the next engineer: a new
module boundary, a pattern adopted or removed, a service split. Keep the
architecture doc in step with the code. Run
[production-checklist.md](references/production-checklist.md) before a change
that reaches production. Save durable findings with `agent-memory`.

## Reference map

| Open when | File |
|---|---|
| Naming a design smell, or refactoring a class | [solid-principles.md](references/solid-principles.md) |
| Routers, controllers, services, the request lifecycle, ports and adapters | [layered-architecture.md](references/layered-architecture.md) |
| Repositories, transactions, pagination, query code | [repository-and-data-layer.md](references/repository-and-data-layer.md) |
| Business modules, public APIs, module events, extraction | [modular-monolith.md](references/modular-monolith.md) |
| Wiring, lifetimes, containers, test doubles | [dependency-injection.md](references/dependency-injection.md) |
| Service boundaries, sync versus async, timeouts, breakers, sagas | [distributed-architecture.md](references/distributed-architecture.md) |
| Env, secrets, pools, health checks, shutdown | [configuration-and-connectors.md](references/configuration-and-connectors.md) |
| Logs, correlation ids, tracing, metrics | [logging-observability.md](references/logging-observability.md) |
| Schemas, relationships, migrations, indexes, explain plans | [schema-and-indexing.md](references/schema-and-indexing.md) |
| Error classes, the central handler, response shape | [errors-and-api-responses.md](references/errors-and-api-responses.md) |
| Tests per layer and architecture tests | [testing-and-fitness.md](references/testing-and-fitness.md) |
| Running an audit | [architecture-auditing.md](references/architecture-auditing.md) |
| Choosing a shape, or checking a decision | [decision-guide.md](references/decision-guide.md) |
| Before production | [production-checklist.md](references/production-checklist.md) |

## Done means

Cleaner folders are not the result. The change is done when each piece has
one clear job, dependencies point the way the design says and a check
enforces it, modules talk through their public APIs, business logic tests run
without infrastructure, config and connections have a deliberate lifecycle,
errors reach clients in one consistent shape, behaviour is unchanged where it
should be, and the decision is written down where the next engineer will
find it.
