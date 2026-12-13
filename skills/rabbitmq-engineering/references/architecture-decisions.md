# Architecture decisions

Whether RabbitMQ belongs in this system, where, and instead of what. Read
this in the Diagnose step, before designing any topology.

## Concept

A broker trades simplicity for decoupling. It adds a stateful service to
run, a failure mode to monitor, eventual consistency to explain, and a test
surface. The trade is worth it only when a named workflow needs what it
buys.

## Sync or async

| Keep it synchronous when | Make it asynchronous when |
|---|---|
| The caller needs the result to continue | The caller only needs to know the work was accepted |
| The work is fast and its dependency is reliable | The work is slow, bursty, or its dependency is flaky |
| A failure must be shown to the user now | A failure can be retried without the user |
| Strong consistency across the steps is required | Steps can complete later and in any order |
| One component cares about the outcome | Several independent components react to it |

## Is RabbitMQ the right broker?

| Need | RabbitMQ | Kafka | Redis Streams | BullMQ (Redis) | Postgres job table / outbox |
|---|---|---|---|---|---|
| Flexible routing (topic, headers, fan-out by binding) | Strong | Weak (topics and consumer-side filtering) | Weak | None | None |
| Per-message ack, retry, dead-lettering | Strong, built in | Offsets, not per-message; DLQ is your code | Pending lists and claims; DIY DLQ | Strong for jobs | Your code |
| Replay history, event sourcing feeds, analytics firehose | Streams only | Strong | Limited by memory | No | Possible, slow at scale |
| Ordering | Per queue, single consumer | Per partition, at scale | Per stream | Per queue, limited | By query |
| Throughput | High (tens of thousands per second per queue) | Very high | High, memory-bound | Moderate | Low to moderate |
| Delayed jobs, cron, job UI | Delays from 4.4 natively; no cron | No | No | Strong | With a scheduler |
| Polyglot services | Strong (AMQP 0-9-1, 1.0, MQTT, STOMP) | Strong | Good | Node-first | Anyone with SQL |
| Operating cost when not already run | A cluster of 3 for HA | Highest | Low if Redis exists | Low if Redis exists | None if Postgres exists |

Use this order:

1. **Already have something that works?** Extend it. A Node monolith with
   BullMQ does not need RabbitMQ for one more background job.
2. **Single service, background work, Postgres in place?** A job table or
   pg-boss style queue with `SKIP LOCKED` may be enough and keeps work in
   the same transaction.
3. **Several services, routing, per-message reliability?** RabbitMQ.
4. **Retained, replayable event log or very high volume analytics?** Kafka
   (or RabbitMQ streams if RabbitMQ is already there).
5. **Managed cloud preference?** SQS/SNS or a managed RabbitMQ (Amazon MQ,
   CloudAMQP) may beat running a cluster.

## Where messaging belongs in a codebase

- At the edges of a bounded context: publishing facts other contexts need,
  consuming facts it needs from them.
- Behind the business logic: domain code calls a publisher port; an adapter
  owns AMQP. Consumers decode and validate, then call the same service
  functions the HTTP layer calls.
- Not inside a single transaction's steps, and not between modules of one
  process that could call each other directly.

## Worked example: ecommerce platform

These are candidates to evaluate, not decisions. Check transaction
boundaries, latency needs, and existing infrastructure first.

| Workflow | Candidate pattern | Usually decided |
|---|---|---|
| Order placed | Event on `orders.events`, via outbox | Async; several consumers react |
| Inventory reservation | Command in an orchestrated saga, or synchronous call | Sync if checkout must not oversell; else saga step |
| Order confirmation email | Background consumer of `order.placed` | Async, retry plus DLQ |
| SMS and push notifications | Topic routing by channel | Async |
| Payment capture | Sync call to the provider in checkout; async for webhooks and reconciliation | Mostly sync; never fire-and-forget |
| Product image processing | Work queue | Async, prefetch 1 |
| Analytics events | Topic subscription, or Kafka if volume is high and replay matters | Async, loss-tolerant |
| Failed notification | Retry plus DLQ | Bounded retries |
| Order reminders (minutes to hours) | Native delay (4.4+) or TTL wait queue | Async |
| Renewal reminders (days) | Scheduler table, publish when due | Not a broker delay |

## Decision record

Write one per significant choice, in the repo's ADR folder or the spec.

```markdown
# ADR: <decision>

Status: proposed | accepted
Context: <workflow, current architecture with file refs, the requirement>
Decision: <pattern, exchange, queue type, contracts, failure handling>
Alternatives: <option> - rejected because <reason> (at least two, including "keep it synchronous" or "use what exists")
Consequences: <operational cost, consistency effect on the product, new monitoring, migration steps>
Verification: <the broker-level tests that prove it>
```

## Use RabbitMQ when

- Several services need decoupled, reliable communication.
- Routing rules matter and will grow.
- Work must be distributed across a scalable worker pool with per-message
  acknowledgement and dead-lettering.
- Traffic spikes need buffering.

## Do not use RabbitMQ when

- The operation is simple synchronous CRUD.
- It is a function call between modules in one process.
- An existing queue already handles the workflow adequately.
- The caller needs an immediate result.
- The team cannot operate another stateful service and no managed option
  fits.

## Common mistakes

- Adding a broker to "make it scalable" with no load that needs it.
- Moving a step async that the user needs to see succeed (payment
  authorisation) and inventing a polling UI to compensate.
- Running RabbitMQ and Kafka and BullMQ for overlapping jobs.
- Choosing Kafka for task queues with per-message retry, or RabbitMQ for a
  replayable history of months, without considering streams.

## Production considerations

- The decision includes who operates the broker, how it is upgraded, and
  who owns each DLQ.
- Revisit when load or team shape changes; record the revisit in the ADR.

## Interview-level understanding

- **RabbitMQ or Kafka?** RabbitMQ is a smart broker for routing and
  per-message work distribution; Kafka is a distributed log for retained,
  replayable, very high-volume streams. Many systems use RabbitMQ for
  commands and jobs and Kafka for analytics.
- **When is BullMQ better?** A Node-centric system with Redis, needing job
  features (cron, rate limits, progress, a dashboard) more than
  cross-language routing.
- **Strongest argument against adding a broker?** Every async hop is a new
  failure mode and a consistency gap the product must explain.
