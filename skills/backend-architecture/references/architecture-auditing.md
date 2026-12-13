# Architecture auditing

An audit tells the team where the structure costs them, with evidence, and
what to fix first. It is read-only. A good audit is short enough to act on,
cites files for every claim, and separates real damage from style.

## 1. Map the system

Spend the first part of the audit reading, not judging.

```bash
git ls-files | sed 's|/[^/]*$||' | sort | uniq -c | sort -rn | head -40   # where the code is
cat package.json                                                          # framework, ORM, test runner, scripts
git log --since=6.months --name-only --format= | sort | uniq -c | sort -rn | head -30   # change hotspots
```

Find and read:

- Entry points: `main.ts`, `server.ts`, `app.ts`, `index.ts`, NestJS
  `AppModule`, worker and cron entry points.
- Two real endpoints end to end, from route to database and back. Note every
  file and the job each one does.
- Where connections are created and closed:
  `git grep -nE "new (Pool|PrismaClient|Redis)|mongoose\.(connect|createConnection)|createClient\("`.
- Where config is read: `git grep -n "process\.env" -- src | wc -l` and the
  list of files.
- How errors flow: the error middleware or filter, custom error classes, and
  how services signal failure.
- Wiring: a composition root, a container, module-level singletons.

Measure the import graph:

```bash
npx madge --circular --extensions ts,js src/
npx madge --summary --extensions ts src/ | head -40         # most-depended-on files
npx -p dependency-cruiser depcruise src --include-only "^src" --output-type dot | dot -T svg > deps.svg   # needs Graphviz
```

Hotspots (files that change often and are large) combined with high
fan-in are where structure problems cost the most.

### The map

Write it down before assessing. A compact form:

```text
Stack: Node 22, Express 5, Prisma 6 (Postgres), Jest, Docker Compose
Entry: src/server.ts -> src/app.ts (builds app inline; no composition root)
Request path (POST /orders): routes/orders.ts -> controllers/orders.ts (validation + pricing + prisma calls) -> prisma
Modules: none; folders by technical role (controllers/, services/, models/, utils/)
Connections: PrismaClient created in src/db.ts (module singleton), imported in 31 files
Config: process.env read in 18 files; no validation
Errors: mixed; some controllers res.status(500).json(err), one global handler
Cycles: 3 (services/user <-> services/order, ...)
Tests: 42 unit tests mocking prisma; no API tests
```

## 2. Assess

Go through the dimensions in the skill body. For each, look for evidence,
not conformance to a style.

| Dimension | Evidence to look for |
|---|---|
| Separation of concerns | Controllers with queries or rules; services with `req`/`res` |
| SOLID | God classes, provider `switch` chains, fakes that need many stubs |
| Dependency direction | Lower layers importing higher ones; cycles |
| Module boundaries | Imports into another module's internals; shared tables |
| DI and lifetimes | `new` on infrastructure inside services; request data on singletons |
| Configuration | `process.env` spread; missing validation; secrets with defaults |
| Connectors | Pools per request; no shutdown; no `error` handlers |
| Data layer | N+1 queries; unindexed filters; missing constraints; no migrations |
| Errors and API | Inconsistent shapes; leaked stack traces; HTTP errors in services |
| Observability | `console.log`; no request ids; no health endpoints |
| Testability | Logic only testable through HTTP plus a real DB |
| Security boundaries | Authorisation checks in some handlers and not others; raw secrets stored |

## 3. Classify

| Severity | Meaning | Example |
|---|---|---|
| Critical | Causes incorrect data, security exposure, or outages now | Stack traces with SQL returned to clients; pool created per request under load; no authorisation on a module's routes |
| High | Substantial coupling or reliability risk that slows or endangers most changes | Business rules duplicated across controllers with divergence; cycles between core modules; no transaction around multi-write operations |
| Medium | Debt that limits specific changes | `process.env` in 18 files; repositories returning ORM entities; inconsistent error shapes |
| Low | Consistency or style improvement | Naming, folder layout, a small controller with two lines of logic |

Severity comes from consequence and evidence, not from which principle is
involved. Do not list a principle violation as a finding without saying
what it costs.

## 4. Write it up

```markdown
# Architecture audit: <repo> (<date>, commit <sha>)

## Summary
Three sentences: the overall shape, the two or three things that cost the
most, and the first move.

## Current architecture
The map above, plus a diagram if it helps.

## Findings
### [High] Pricing rules live in three controllers and have diverged
- Where: src/controllers/orders.ts:44, src/controllers/cart.ts:71, src/controllers/quotes.ts:30
- Today: each computes discounts; cart.ts skips the bulk tier (line 88)
- Cost: customers see one price in the cart and another at checkout (issue #212)
- Fix: one PricingService used by all three; characterisation tests first
- Effort: M

## Roadmap
1. (Critical/High, small) ...
2. ...
Each item: what, why, effort, and what it unblocks.

## Not covered
What you could not inspect and why.
```

Order the roadmap by consequence divided by effort, and respect
dependencies (add API tests before moving controller logic). Separate quick
wins from structural changes that need a spec.

## Rules for auditors

- Every finding cites a file and line, from the commit you audited.
- Quote or summarise what the code does; do not describe what it "probably"
  does.
- Recognise what is working. A codebase that is simple and consistent
  should hear that it does not need more structure.
- Do not propose a rewrite. Propose the next three moves.
- Read-only: no edits, no installs into the repo. Tools run through `npx`
  are fine when the user allows downloads.
