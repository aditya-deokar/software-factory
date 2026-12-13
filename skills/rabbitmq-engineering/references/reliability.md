# Reliability

Acks, confirms, persistence, and idempotency: what keeps a message from
being lost or applied twice. Read this before writing any publisher or
consumer that does real work.

## Concept

A message can be lost at three handoffs and duplicated at two. Each handoff
has its own mechanism.

```text
 Producer ──(1) publish──► Broker ──(2) store──► Queue ──(3) deliver──► Consumer ──► side effect
           publisher           durable queue +        manual ack after
           confirms            persistent message     the side effect commits
           + mandatory         (quorum: replicated)   + idempotent handler

 Duplicates: producer retries a publish whose confirm was lost (1);
             consumer dies after the side effect, before the ack (3).
```

## Why it exists

Networks drop, processes crash, and brokers restart. Without these
mechanisms "it worked in dev" becomes silent loss in production.

## Publisher side

**Confirms.** Put the channel in confirm mode. The broker acks each publish
once the message is safely in every target queue (for quorum queues, once a
majority of replicas has written it) or nacks it if it could not. Wait for
the confirm before telling anyone the event was published, and before
deleting an outbox row.

**Unroutable messages.** A message that matches no binding is confirmed
anyway, because the broker handled it correctly by dropping it. Set
`mandatory: true` and handle `return` events, or give the exchange an
alternate exchange, when a missing binding is a bug.

**Retry on failure.** Republish on nack, timeout, or connection loss, with
the same `messageId`. This creates duplicates by design; consumers absorb
them.

## Broker side

- Classic queues: the queue must be `durable` and the message `persistent`
  (delivery mode 2). Either alone loses messages on restart.
- Quorum queues: durable and persistent always. Survive the loss of a
  minority of nodes.
- Confirms on a persistent message to a durable queue arrive after the
  write is safe, which is what makes confirms meaningful.

## Consumer side

**Manual acks.** Consume with `noAck: false`. Ack only after the side
effect commits.

| Outcome | Call | Effect |
|---|---|---|
| Done | `ack(msg)` | Deleted |
| Permanent failure (bad data, unknown version) | `reject(msg, false)` or `nack(msg, false, false)` | Dead-lettered if a DLX is set, else dropped |
| Transient failure, quorum 4.3+ with delayed retry | `reject(msg, true)` | Requeued after the policy's delay; counts toward `x-delivery-limit` |
| Transient failure, otherwise | Route to a retry queue (see `retry-and-dlq.md`) | Delayed, counted retry |
| Crash before ack | Nothing | Redelivered with `redelivered = true` |

On quorum queues from 4.3, `basic.nack` with requeue no longer increments
`delivery-count`, so a nack-requeue loop never reaches the delivery limit.
Use `basic.reject` when you want the limit to apply.

**Consumer timeout.** If a consumer holds a message without acking longer
than the broker's delivery acknowledgement timeout (`consumer_timeout`;
recent versions default to 30 minutes, check the target broker), the broker
closes the channel or cancels the consumer and requeues the message.
Long jobs need a higher timeout set deliberately (per queue or consumer from
4.3 via `x-consumer-timeout` or the `consumer-timeout` policy), or a design
that acks early and tracks progress elsewhere.

## Idempotency

At-least-once means every consumer that changes state must make a repeated
message harmless.

| Technique | How | Fits |
|---|---|---|
| Natural idempotency | The operation is a set, not an increment (`status = 'shipped'`) | State transitions |
| Processed-message table (inbox) | Insert `messageId` with a unique constraint in the same transaction as the side effect; on conflict, ack and skip | Database side effects |
| Idempotency key at the third party | Pass `messageId` as the provider's idempotency key | Payments, email providers that support it |
| Version check | Apply only if `event.version > row.version` | Event-carried state, out-of-order arrival |

```ts
// Inbox pattern: the dedupe record and the side effect commit together.
await db.transaction(async (tx) => {
  const inserted = await tx.query(
    "insert into processed_messages (message_id, consumer) values ($1, $2) on conflict do nothing",
    [msg.properties.messageId, "billing.order-placed"],
  );
  if (inserted.rowCount === 0) return; // duplicate: already applied
  await chargeOrder(tx, envelope.payload);
});
ch.ack(msg);
```

A Redis `SETNX` dedupe check outside the transaction is not enough: the
process can die between the check and the commit.

## Node.js example: confirmed publish with returns

```ts
const ch = await conn.createConfirmChannel();
ch.on("return", (msg) => {
  logger.error({ routingKey: msg.fields.routingKey, messageId: msg.properties.messageId }, "unroutable message");
  metrics.increment("amqp.unroutable");
});

function publishConfirmed(exchange: string, key: string, body: Buffer, opts: amqp.Options.Publish) {
  return new Promise<void>((resolve, reject) => {
    ch.publish(exchange, key, body, { ...opts, persistent: true, mandatory: true }, (err) =>
      err ? reject(err) : resolve(),
    );
  });
}
```

## Real-world use case

Payment captured → `payment.captured.v1`. The payment service writes the
capture and an outbox row in one transaction; a relay publishes with
confirms and marks the row sent. The fulfilment consumer inserts the
`messageId` into its inbox and creates the shipment in one transaction,
then acks. A relay crash republishes; a consumer crash redelivers; neither
ships twice.

## Use when

Always, for any message whose loss or duplication costs money, data, or
trust. Cheaper settings (no confirms, auto-ack) are a deliberate choice for
telemetry or live updates where loss is acceptable, and the design record
says so.

## Common mistakes

- `noAck: true` "for performance" on business work.
- Acking at the top of the handler, then processing.
- Treating `redelivered = false` as proof of first delivery.
- Catching every error and acking, which turns failures into silent loss.
- Waiting for confirms with no timeout; a lost connection leaves the promise
  hanging. Reject pending confirms when the channel closes.
- Deduplicating by payload hash; two legitimate identical orders collide.

## Production considerations

- Track publish nacks, returns, redeliveries, and DLQ rate as metrics.
- Keep inbox tables bounded: expire rows older than the longest possible
  redelivery window.
- Quorum queues add a replication round trip to confirm latency. Batch
  confirms (publish many, then wait) for throughput.

## Interview-level understanding

- **Publisher confirms versus consumer acks?** Confirms tell the producer
  the broker has the message. Acks tell the broker the consumer is done.
  Different directions, different failures.
- **Why is exactly-once impossible here?** The ack and the side effect are
  two systems; a crash between them forces a choice between loss and
  duplication. Idempotency makes duplication harmless.
- **Durable queue, transient message, broker restart?** The queue comes back
  empty.
