# Distributed patterns

The architecture patterns RabbitMQ usually serves: message kinds, the
transactional outbox and inbox, sagas, request-reply, and what eventual
consistency asks of the product.

## Message kinds

Name the kind in the design record; it decides the exchange, the naming,
and who owns the contract.

| Kind | Meaning | Owner of the contract | Routing |
|---|---|---|---|
| Event | "This happened" (past tense). Producer does not know or care who listens. | Producer | Topic exchange, many subscribers |
| Command | "Do this" (imperative). One logical handler. | Consumer | Direct exchange or default exchange, one queue |
| Notification | Event with minimal data; consumers fetch details | Producer | Topic or fanout |
| Event-carried state transfer | Event with the full state consumers need | Producer | Topic; consumers keep a local copy |
| Job | A unit of background work for a worker pool | The service that runs it | Work queue |

Notifications keep payloads small but add read load on the producer.
Event-carried state removes that load but makes the payload a public API.
Pick per event, on purpose.

## Work queue and competing consumers

Background jobs (thumbnails, PDFs, exports) go to one queue consumed by a
scalable worker pool. See `queue-patterns.md`.

## Publish/subscribe

One topic exchange per producing context; one queue per subscribing service.
Subscribers scale and fail independently. See `exchange-patterns.md`.

## Transactional outbox

### Why it exists

```text
 BEGIN; INSERT order; COMMIT;   ──►   publish(order.placed)
                               ▲
                     crash here: the order exists, the event never does
```

Publishing first has the opposite failure: an event for an order that rolled
back. The outbox makes the event part of the same transaction.

### How it works

```text
 request ──► BEGIN
              INSERT INTO orders ...
              INSERT INTO outbox (id, exchange, routing_key, payload, created_at)
             COMMIT
                         relay (loop or CDC)
 outbox ──► SELECT ... WHERE sent_at IS NULL ORDER BY created_at LIMIT 100 FOR UPDATE SKIP LOCKED
            publish each with messageId = outbox.id, wait for confirms
            UPDATE outbox SET sent_at = now() WHERE id IN (...)
```

```ts
// Relay, PostgreSQL. Several relay instances can run; SKIP LOCKED splits the work.
async function relayOnce(db: Db, publisher: Publisher) {
  await db.transaction(async (tx) => {
    const rows = await tx.query<OutboxRow>(
      `select * from outbox where sent_at is null order by created_at limit 100 for update skip locked`,
    );
    for (const row of rows) {
      await publisher.publishRaw(row.exchange, row.routing_key, row.payload, { messageId: row.id });
    }
    if (rows.length) await tx.query(`update outbox set sent_at = now() where id = any($1)`, [rows.map((r) => r.id)]);
  });
}
```

`publishRaw` is the publisher's confirmed publish for an already-built
envelope. A crash after publishing and before the update republishes the
batch with the same ids, so consumers must be idempotent. Ordering across
rows is best effort; if a consumer needs order per aggregate, put a
per-aggregate sequence number in the payload and have the consumer check
it.

Alternatives to polling: change data capture (Debezium reading the WAL)
when the team already runs it. Clean up sent rows on a schedule.

### Inbox

The consumer-side twin: record each processed `messageId` in the same
transaction as the side effect (see `reliability.md`). Outbox plus inbox
gives effectively-once processing over at-least-once delivery.

## Saga

A business transaction across services, built from local transactions and
messages, with compensating actions instead of a distributed rollback.

```text
Choreography (events)                         Orchestration (commands)
 orders:  order.placed ─────────┐              order-saga (state machine, persisted)
 payment: on order.placed →     │               ├─► cmd reserve-stock   → stock.reserved / stock.failed
          payment.captured |    │               ├─► cmd capture-payment → payment.captured / payment.failed
          payment.failed        │               ├─► on failure: cmd release-stock (compensate)
 stock:   on payment.captured → │               └─► cmd confirm-order
          stock.reserved |      │
          stock.failed → refund ┘
```

| Style | Good for | Cost |
|---|---|---|
| Choreography | Two or three steps, stable flow | The flow lives in no single place; hard to see and change |
| Orchestration | Four or more steps, branching, timeouts | A coordinator service with persisted state |

Saga rules: every step is idempotent; every step with a side effect has a
compensation; the orchestrator persists state before sending each command
(via outbox); timeouts are delayed messages or scheduler rows that the
orchestrator checks on arrival.

## Request-reply

Sometimes a caller needs an answer over the broker (a legacy worker, a
service with no HTTP). Use direct reply-to: consume from
`amq.rabbitmq.reply-to` with `noAck: true`, publish the request with
`replyTo: "amq.rabbitmq.reply-to"` and a `correlationId`, and match replies
by that id with a timeout. Prefer HTTP or gRPC for request-reply between
services you control; the broker adds latency and hides failures.

## Eventual consistency

After an async step, other parts of the system lag. Design for it:

- The UI shows a pending state ("Order received, confirming payment")
  instead of pretending the work is done.
- Read models expose staleness or are updated from the same event.
- Business rules that need a strong invariant (no overselling the last
  item) keep that check in one transactional store, not across messages.

## Real-world use case

Checkout: the order service writes the order and an `order.placed.v1`
outbox row. An orchestrated saga reserves stock, captures payment, and
confirms the order, releasing stock if payment fails. Email and analytics
subscribe to `order.*` events and never sit in the checkout path.

## Common mistakes

- Publishing inside the DB transaction (before commit) or right after it
  with no outbox.
- A saga with no compensation for a step that charges money.
- Choreography grown to eight services, where nobody can say which events
  complete an order.
- Request-reply over the broker for user-facing reads.
- Event payloads that are serialized ORM entities.

## Production considerations

- Monitor outbox lag (oldest unsent row age) and alert on it.
- Persist saga state and expose it to support staff; "where is my order"
  must have an answer.
- Version events and commands like public APIs; see
  `nodejs-implementation.md` for evolution rules.

## Interview-level understanding

- **What problem does the outbox solve?** The dual write: a database commit
  and a broker publish cannot be atomic, so the event is stored in the same
  commit and published afterwards.
- **Choreography or orchestration?** Choreography for short, stable flows;
  orchestration once the flow branches, times out, or needs to be visible.
- **Command versus event?** A command asks one handler to do something and
  can fail; an event states a fact that already happened.
