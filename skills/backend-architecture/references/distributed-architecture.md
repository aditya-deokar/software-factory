# Distributed architecture

Splitting a system into independently deployed services buys independent
deployment, scaling, and fault isolation. It costs network failure, latency,
distributed data, versioned contracts, and the operations to run it all.
Make the trade only for a reason you can name. Broker-specific design
(exchanges, acks, DLQs) belongs to `rabbitmq-engineering`.

## Monolith, distributed monolith, microservices

| Shape | Deploys | Data | Signals |
|---|---|---|---|
| Monolith (modular or not) | One unit | One database | Simple to run; boundaries only as good as discipline |
| Distributed monolith | Many units that must ship together | Shared database or chatty sync calls | Worst of both: network cost without independence |
| Microservices | Each service on its own | Each service owns its data | Independent teams and releases; needs mature ops |

You have a distributed monolith if releasing one service requires releasing
another, if services share tables, if one request fans out through a chain
of synchronous calls, or if one service's outage takes down the rest.

## When to split

Split a module into a service when at least one holds and the team can run
it:

- It must scale very differently (an image pipeline beside a CRUD API).
- A separate team owns it and needs its own release cadence.
- Its failure must not take down the rest (fault isolation).
- It has a different runtime, language, or compliance boundary.

Operational prerequisites: automated deploys per service, centralised logs
with correlation ids, distributed tracing, health checks, alerting, and a way
to run the system locally. Without them, stay in a modular monolith.

## Service boundaries

Draw them along business capabilities and bounded contexts
(`modular-monolith.md`), never along technical layers (a "database service",
an "auth logic service" that every request calls). A good boundary keeps a
use case inside one service most of the time; if most requests cross three
services, the boundary is wrong.

Inside each service, apply the same layering: API, application, domain,
infrastructure. An API gateway or BFF sits in front for routing,
authentication, rate limiting, and response aggregation; it holds no
business rules.

## Communication

| Style | Use when | Watch for |
|---|---|---|
| REST/HTTP | Simple request-response, public or cross-team APIs | Timeouts, retries, versioning |
| gRPC | Internal, high-throughput, strongly typed contracts, streaming | Needs HTTP/2 and schema tooling; harder to debug by hand |
| Async messages (commands) | The caller does not need the result now; work can be retried | Idempotency, ordering, DLQ |
| Events (pub/sub) | Others react to a fact; the producer should not know who | Eventual consistency, versioned schemas |

Default to async between services for anything that does not need an
immediate answer. Synchronous chains multiply latency and failure: three
services each 99.9% available give about 99.7% for the chain.

## Contracts

- External contracts (public APIs) are versioned (`/v1`, or a media type)
  and changed additively. Removing or renaming a field is a new version.
- Internal contracts are also versioned. Consumers ignore unknown fields;
  producers never repurpose a field.
- Publish schemas (OpenAPI, protobuf, JSON Schema for events) and run
  consumer-driven contract tests (`testing-and-fitness.md`).
- Service-to-service calls authenticate: mTLS, signed tokens with an
  audience per service, or the platform's workload identity. A private
  network is not authentication.

## Reliability patterns

Assume every remote call can be slow, fail, or succeed without you learning
it did.

| Pattern | What it does | Rule of thumb |
|---|---|---|
| Timeout | Bounds how long you wait | Every outbound call has one, shorter than the caller's own deadline |
| Retry with exponential backoff and jitter | Rides out transient failures | Only for idempotent operations or with an idempotency key; cap attempts; never retry 4xx except 408/429 |
| Circuit breaker | Stops calling a failing dependency, fails fast, probes recovery | Around every remote dependency that can take you down |
| Bulkhead | Separate pools or concurrency limits per dependency | One slow dependency cannot exhaust all workers |
| Rate limiting | Protects you and your dependencies | Token bucket per client at the edge; respect upstream limits |
| Idempotency | Repeating a request has the effect of doing it once | `Idempotency-Key` header stored with the result for POSTs that create or charge |
| Fallback | Degraded answer when a dependency is down | Cached or default data, clearly marked |

```ts
// Timeout plus bounded retry with full jitter, for an idempotent GET
async function getWithRetry(url: string, attempts = 3): Promise<Response> {
  for (let i = 0; ; i++) {
    try {
      const res = await fetch(url, { signal: AbortSignal.timeout(2_000) });
      if (res.status < 500 && res.status !== 429) return res;
      if (i === attempts - 1) return res;
    } catch (e) {
      if (i === attempts - 1) throw e;
    }
    const cap = 200 * 2 ** i;
    await new Promise((r) => setTimeout(r, Math.random() * cap));
  }
}
```

For circuit breaking in Node, `opossum` wraps an async function with
timeout, error threshold, and half-open probing. Combine: timeout inside the
breaker, retry outside it only if the operation is idempotent, bulkhead
around the whole.

## Consistency across services

There are no cross-service ACID transactions in practice. Two-phase commit
is rarely available or wise. Use:

- **Transactional outbox**: write the business change and the event to the
  same database in one transaction; a relay publishes the event. Fixes "row
  saved, event lost".
- **Idempotent consumers**: store processed message ids; ignore repeats.
- **Saga**: a sequence of local transactions, each with a compensating
  action. Orchestrated (one coordinator tells each service what to do) is
  easier to follow and monitor; choreographed (services react to each
  other's events) is looser but harder to see end to end. Prefer
  orchestration once there are more than three steps.

```text
Place order saga (orchestrated)
1 Orders: create order PENDING
2 Inventory: reserve stock        -> on failure: cancel order
3 Payments: charge                 -> on failure: release stock, cancel order
4 Orders: mark CONFIRMED
```

Compensations are business actions (refund, release), not database
rollbacks, and they must be idempotent too. Implementation detail for
outbox relays and sagas over a broker is in `rabbitmq-engineering`.

## CAP in practice

During a network partition a distributed store chooses between consistency
(refuse some requests) and availability (serve possibly stale data). Without
partitions the trade is latency versus consistency (PACELC). Decide per use
case: stock reservation and payments want consistency; product listings and
recommendations tolerate staleness.

## Observability is part of the architecture

Distributed systems are undebuggable without correlation ids, structured
logs, traces across service hops, and per-dependency metrics (rate, errors,
latency). See `logging-observability.md`. Health endpoints separate liveness
from readiness (`configuration-and-connectors.md`).

## Anti-patterns

| Smell | Move |
|---|---|
| Microservices for a three-person team and one product | Modular monolith |
| Two services read and write the same tables | One owner; the other calls its API or consumes events |
| Synchronous chain of four services per request | Async events, caching, or merging services |
| Retries at every layer (client, gateway, service, SDK) | Retry in one place; others fail fast |
| No timeouts on outbound HTTP | Timeouts everywhere, with a budget |
| Shared library containing domain models for all services | Each service owns its models; share only contracts |
