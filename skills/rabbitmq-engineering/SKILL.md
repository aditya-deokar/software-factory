---
name: rabbitmq-engineering
description: >
  Design, build, audit, and test RabbitMQ messaging inside an existing
  codebase the way a senior distributed-systems engineer would. Discover the
  architecture first, decide whether async messaging earns its cost, then
  choose exchanges, queues, contracts, acks, retries, and dead-lettering, and
  prove them against a real broker. Use when a task mentions RabbitMQ, AMQP,
  amqplib, NestJS microservices or @golevelup/nestjs-rabbitmq, exchanges, routing keys, DLX or DLQ, publisher confirms, prefetch,
  poison messages, or duplicate deliveries; when asked to "make this async",
  "add a background worker", "go event-driven", add an outbox or saga; or
  when choosing between RabbitMQ, Kafka, Redis Streams, and BullMQ. Not for
  work that only touches Kafka or BullMQ.
license: MIT
compatibility: >
  Plain markdown, any harness. Examples target Node.js 18+ with amqplib and
  RabbitMQ 4.x, plus NestJS v12 variants; the rules carry to any language
  and client. Proving a change
  needs Docker (or another reachable broker you are allowed to use) for
  integration tests. Audits of a live broker need management API or
  rabbitmqctl access, read-only unless the task says otherwise.
metadata:
  author: software-factory
  version: "1.0"
  signals: "[unsafe-messaging]"
  rabbitmq-baseline: "4.4 (checked against rabbitmq.com docs, 2026-12)"
allowed-tools: Bash(docker *) Bash(node:*) Bash(npm *) Bash(npx *) Bash(git:*) Bash(rabbitmqctl *) Bash(rabbitmqadmin *) Bash(curl *)
---

# RabbitMQ engineering

Knowing the amqplib API is the easy part. The hard part is knowing when a
broker belongs in a system at all, what happens to a message when each piece
crashes, and how to prove the answer. This skill covers that judgement. The
references hold the detail; open only the ones the task needs.

Default tier: `frontier` for architecture and audits, `balanced` for
implementing a design that already exists (see `model-routing`).

## Where it runs

This is a Build-beat skill with hooks into the beats around it.

| Beat | What this skill adds |
|---|---|
| Aim | The judge is a broker-level test, not "messages flow" (see Prove) |
| Spec | Cross-service messaging, a new broker, or an outbox is spec-sized: write the design record below into the tech spec |
| Build | Discover, Diagnose, Design, Implement |
| Prove | Failure-path evidence through `test-evidence` |
| Record | Root causes and broker quirks go to `agent-memory` |

## Pick the mode first

| Asked for | Deliver |
|---|---|
| Architecture ("should we", "design") | Current-state map, opportunity table, chosen topology with alternatives, contracts, failure plan, implementation plan. No code. |
| Implementation | Working code in the repo's conventions, topology as code, tests including failure paths, config, docs |
| Audit | Findings by severity, reliability gaps, performance and security risks, a ranked fix list. Read-only. |

Do not install a broker, add infrastructure, or refactor a service unless
the task asks for it. Propose first.

## Hard rules

Break one of these and the change is wrong, however clean the code is.

1. **No broker without a reason.** Name the workflow, the requirement async
   satisfies, and the simpler option you rejected. A repo with BullMQ or a
   job table that works does not need RabbitMQ for one more job.
2. **At-least-once is the ceiling.** RabbitMQ never gives end-to-end
   exactly-once. Every consumer that causes a side effect is idempotent,
   keyed on a stable message id.
3. **Ack after the work commits.** Never `noAck: true` for work that
   matters. Never ack before the database commit or the external call it
   depends on.
4. **Confirms are not acks.** Publisher confirms prove the broker took the
   message; consumer acks prove a consumer finished it. Reliable publishing
   needs a confirm channel and handling of nacks and returns.
5. **Durability takes two settings on classic queues.** A durable queue
   survives a restart; only persistent messages inside it do too. Quorum
   queues always persist.
6. **Retries are bounded and delayed.** No `nack(requeue=true)` loop. Every
   retry path ends in a dead-letter queue that someone watches.
7. **Permanent failures skip retries.** A message that fails validation goes
   straight to the DLQ with the reason attached.
8. **Ordering is designed or it does not exist.** Competing consumers,
   retries, and requeues all reorder. If order matters, say per what key,
   and use a single active consumer or a partitioned design.
9. **DB write plus publish needs an outbox.** Writing a row and then
   publishing loses events when the process dies between the two.
10. **Version-gate every feature.** Check the broker version before using
    quorum delayed retry (4.3+), native delayed delivery (4.4+), or quorum
    priorities (4.3+ strict). Never add `x-queue-mode: lazy` (ignored since
    3.12) or classic mirroring `ha-*` policies (removed in 4.0). Never add
    the delayed-message-exchange plugin (archived April 2026).
11. **Contracts are not database rows.** Payloads are explicit, versioned,
    validated at the edge, and never a serialized ORM entity.
12. **Shutdown and reconnect are features.** Consumers stop taking work,
    finish what is in flight, then close. Connections recover with backoff
    and redeclare topology.

## Workflow

### 1. Discover

Read before proposing. Build a short map with file references:

- Entry points, runtimes, frameworks, and the service or module boundaries.
- Where transactions start and commit, and which database.
- Existing async machinery: queues, workers, cron, BullMQ, Kafka, Redis,
  SQS, a jobs table, any RabbitMQ code. Search for `amqplib`,
  `amqp-connection-manager`, `rabbitmq-client`, `assertQueue`, `x-dead-letter`,
  `@nestjs/microservices`, `Transport.RMQ`, `@golevelup/nestjs-rabbitmq`,
  `bullmq`, `kafkajs`.
- Broker version and how it runs: `docker-compose*.yml`, Helm charts,
  definitions JSON, `rabbitmq.conf`, managed services (Amazon MQ, CloudAMQP).
- Logging, metrics, tracing, and how tests run.

Do not invent services, queues, or dependencies that the code does not show.
Search `agent-memory` before re-deriving a broker quirk.

### 2. Diagnose

List candidate workflows and classify each one: keep synchronous, use the
existing job queue, introduce messaging, event-driven workflow, or needs
investigation. For each, write down the latency need, the consistency need,
what a lost or duplicated message costs, and the operating cost. Use
[architecture-decisions.md](references/architecture-decisions.md) for the
criteria and the RabbitMQ versus Kafka, Redis Streams, and BullMQ table.

### 3. Design

Fill in the design record. It goes in the spec or PR body.

| # | Question | Answer with |
|---|---|---|
| 1 | Business reason | Why this must be async, in one sentence |
| 2 | Producers and consumers | Services and modules, by path |
| 3 | Message kind | Command, event, notification, or job |
| 4 | Exchange | Type, name, routing-key scheme, why not the others |
| 5 | Queue | Type, durability, limits, arguments, broker version needed |
| 6 | Crash behaviour | Producer dies before confirm; consumer dies before ack |
| 7 | Failure handling | Ack rules, retry schedule, retry cap, DLQ, idempotency key |
| 8 | Ordering | Required or not; per which key; how it is kept |
| 9 | Throughput | Expected rate, prefetch, concurrency, message size |
| 10 | Operations | Metrics, alerts, DLQ owner, replay procedure |

Pick topology from [exchange-patterns.md](references/exchange-patterns.md)
and [queue-patterns.md](references/queue-patterns.md); pick the failure
strategy from [retry-and-dlq.md](references/retry-and-dlq.md); outbox,
saga, and event styles are in
[distributed-patterns.md](references/distributed-patterns.md).

### 4. Implement

Follow the repo's language, validator, logger, config, and DI conventions.
Keep these concerns apart, in as few files as the repo's style allows:
connection lifecycle, topology declaration, publishers, consumers, contracts,
retry policy, observability. Business logic never imports the AMQP client;
it calls a publisher port or receives a decoded, validated message. That is
`service-layer` applied to messaging.

The reference implementation (connection with reconnect, confirm-channel
publisher, typed envelope, consumer with ack, retry, and DLQ decisions,
graceful shutdown) is in
[nodejs-implementation.md](references/nodejs-implementation.md). In a NestJS
repo, also read [nestjs-implementation.md](references/nestjs-implementation.md):
the built-in transport defaults to auto-ack and golevelup to requeue-forever,
and both need overriding. Acks,
confirms, and idempotency are in [reliability.md](references/reliability.md);
delays in [delayed-messaging.md](references/delayed-messaging.md); prefetch
and backpressure in [performance.md](references/performance.md).

### 5. Prove

A test that publishes one message and sees it consumed proves almost
nothing. Run against a real broker (Testcontainers or Compose) and show:

- Routing: each binding receives what it should and nothing else.
- Invalid message goes to the DLQ without retries.
- Transient failure retries on schedule, then dead-letters at the cap.
- Duplicate delivery (same id twice) causes one side effect.
- Consumer killed before ack: the message is redelivered and processed once.
- Broker restart: durable topology and persistent messages survive.
- Graceful shutdown finishes in-flight work and loses nothing.
- Ordering, if the design claims it.

Capture before and after with `test-evidence`. Never claim a guarantee you
did not test; list what you could not cover. Recipes are in
[testing.md](references/testing.md).

### 6. Record

Document topology, contracts, routing keys, retry policy, failure recovery,
and the monitoring each queue needs, where the repo keeps docs (an ADR, the
service README, or the spec). Use
[production-checklist.md](references/production-checklist.md) before any
change that reaches production. Save durable discoveries (a broker setting,
a client bug, a root cause) with `agent-memory`.

## Version gate

Check the running version (`rabbitmqctl version`, the management UI, or the
image tag) before relying on anything here.

| Feature | Needs |
|---|---|
| Quorum queues, `x-delivery-limit` | 3.8+; default limit 20 from 4.0 |
| Classic mirroring (`ha-mode`) | Gone in 4.0. Use quorum queues. |
| `x-queue-mode: lazy` | Ignored from 3.12. Remove it. |
| AMQP 1.0 as a core protocol | 4.0+ |
| Quorum strict priorities 0-31, delayed retry, consumer timeout per queue, `delivery-count` that ignores `nack` | 4.3+ |
| Native delayed delivery (`x-opt-delivery-time`) on quorum queues | 4.4+ |
| Delayed-message-exchange plugin | Archived 2026-04. Do not add; plan its removal. |

## Reference map

| Open when | File |
|---|---|
| Explaining the model, or the repo is new to RabbitMQ | [fundamentals.md](references/fundamentals.md) |
| Choosing an exchange or routing keys | [exchange-patterns.md](references/exchange-patterns.md) |
| Choosing queue type, priority, ordering, limits | [queue-patterns.md](references/queue-patterns.md) |
| Acks, confirms, persistence, idempotency | [reliability.md](references/reliability.md) |
| Retries, DLX, poison messages | [retry-and-dlq.md](references/retry-and-dlq.md) |
| Delays and scheduling | [delayed-messaging.md](references/delayed-messaging.md) |
| Prefetch, concurrency, backpressure, growth | [performance.md](references/performance.md) |
| Writing Node.js code | [nodejs-implementation.md](references/nodejs-implementation.md) |
| Writing NestJS code (built-in RMQ transport, golevelup, custom module) | [nestjs-implementation.md](references/nestjs-implementation.md) |
| Outbox, saga, event styles, request-reply | [distributed-patterns.md](references/distributed-patterns.md) |
| Whether to use RabbitMQ at all | [architecture-decisions.md](references/architecture-decisions.md) |
| Tests and failure injection | [testing.md](references/testing.md) |
| Deploying, securing, monitoring | [production-checklist.md](references/production-checklist.md) |

## Done means

Publishing and consuming a message is the start, not the end. The change is
done when it has a stated reason, explicit versioned contracts, deliberate
routing, ack rules that match the work, bounded retries with a watched DLQ,
idempotent consumers, graceful shutdown and reconnect, metrics and alerts for
every new queue, broker-level tests of the failure paths, and docs an
on-call engineer can act on.
