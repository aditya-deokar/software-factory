# Production checklist

Run this before an architectural change reaches production, and as the
closing pass of an audit. Mark each item done, not applicable (with a
reason), or open (with an owner). An open Critical item blocks the release.

## Structure

- [ ] Each layer and module has one stated responsibility, written in the
      architecture doc or module README.
- [ ] Controllers contain no queries and no business rules.
- [ ] Services contain no framework request or response types.
- [ ] Modules import each other only through public APIs.
- [ ] No circular dependencies (madge or dependency-cruiser passes in CI).
- [ ] Dependency rules are encoded and enforced in CI, with a baseline for
      known legacy violations.
- [ ] The shared folder holds no business rules.

## Wiring and lifetimes

- [ ] One composition root per process type (API, worker, CLI).
- [ ] No infrastructure constructed inside business code.
- [ ] No request-specific state on singletons.
- [ ] A test builds the full object graph and shuts it down cleanly.

## Configuration and secrets

- [ ] All config read in one module, validated at startup, typed.
- [ ] Missing or malformed required config stops the boot with key names.
- [ ] No secrets in the repo, in defaults, or in logs.
- [ ] `.env.example` lists every variable; production values come from the
      platform's secret store.

## Connections and lifecycle

- [ ] One pool per resource per process, sized against the database's
      connection limit across all instances.
- [ ] Pool error handlers registered.
- [ ] Liveness checks only the process; readiness checks required
      dependencies with short timeouts.
- [ ] SIGTERM: readiness fails, server stops accepting, in-flight requests
      and jobs finish, pools close, exit within the platform's grace period.
- [ ] Outbound HTTP clients have timeouts and keep-alive agents.

## Data

- [ ] Every schema change is a reviewed, versioned migration.
- [ ] Migrations are backward compatible with the currently deployed code
      (expand, migrate, contract).
- [ ] Constraints (unique, foreign keys, not null, checks) enforce
      invariants in the database.
- [ ] Every hot query has an index proven by an explain plan on realistic
      data; unused indexes removed.
- [ ] Lists are paginated with a hard maximum page size.
- [ ] Multi-write operations run in transactions; no external calls inside
      them; events that must not be lost go through an outbox.
- [ ] Backups exist and a restore has been tested.

## Errors and API

- [ ] One success shape and one error shape across the API, documented.
- [ ] Domain errors carry stable codes; one handler maps them to statuses.
- [ ] No stack traces, SQL, internal hosts, or secrets in any response.
- [ ] Input validated at the edge; business validation in services.
- [ ] Public API versioned; breaking changes go to a new version.
- [ ] Responses built from DTOs, not ORM entities.

## Security boundaries

- [ ] Authentication at the edge; authorisation checked for every resource
      access, close to the data (in the service), not only in route
      middleware.
- [ ] Passwords hashed with argon2id or bcrypt; API keys and tokens stored
      hashed.
- [ ] Service-to-service calls authenticated.
- [ ] Rate limits on authentication and expensive endpoints.

## Observability

- [ ] Structured JSON logs with a correlation id on every line.
- [ ] Secrets and personal data redacted.
- [ ] RED metrics per route; pool and event loop saturation metrics.
- [ ] Traces propagate across HTTP calls and messages.
- [ ] Alerts on user-facing symptoms, each with a runbook.

## Distributed parts (if any)

- [ ] Each service owns its data; no shared tables.
- [ ] Timeouts, bounded retries with jitter on idempotent calls, circuit
      breakers, and bulkheads around remote dependencies.
- [ ] Idempotency keys on operations that create or charge.
- [ ] Sagas have compensations, and both steps and compensations are
      idempotent.
- [ ] Contract tests run in both producer and consumer pipelines.
- [ ] Broker-based messaging passes `rabbitmq-engineering`'s production
      checklist.

## Proof and records

- [ ] Existing tests pass; behaviour before and after matches for the
      covered requests.
- [ ] New business logic has unit tests that need no database or server.
- [ ] Repositories have integration tests against a real database.
- [ ] An ADR records each significant decision.
- [ ] The architecture doc matches the code as shipped.
