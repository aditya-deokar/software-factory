# Delayed messaging

Delivering a message later than it was published: retry backoff, reminders,
"cancel if unpaid in 30 minutes". The right tool depends heavily on the
broker version and on how far in the future the delay reaches.

## Concept

| Mechanism | Version | How |
|---|---|---|
| Native delayed delivery | Quorum queues, 4.4+ | Publisher sets header `x-opt-delivery-time` to an absolute Unix time in ms. The queue stores and replicates the message at once and releases it to consumers at that time. |
| Delayed retry | Quorum queues, 4.3+ | Policy delays requeued messages (see `retry-and-dlq.md`). Consumer-side only. |
| TTL + DLX wait queues | Any | Publish to a queue with `x-message-ttl` and no consumers; on expiry it dead-letters to the real destination. |
| Delayed-message-exchange plugin | Archived April 2026 | Kept delays in single-node Mnesia storage, which was removed in 4.3. Do not add it. Migrate off it. |
| Application scheduler | Any | Store the due time in the database; a scheduler publishes when due. |

## Why it exists

Some work must not happen yet. Holding it in the broker avoids a polling
loop in every service, as long as the delay is short and the volume known.

## How it works (native, 4.4+)

```text
 Producer ── publish (x-opt-delivery-time = now + 30 min) ──► exchange ──► quorum queue
            ◄──── confirm as soon as replicated ────────────────────────┘   │
                                                                 held as "Delayed"
                                                                            │ at due time
                                                                            ▼
                                                                        consumer
```

- No plugin, exchange type, or queue argument. Any quorum queue accepts it.
- Routing happens at publish time; the binding in force then decides the
  destination.
- Delayed messages count toward queue length limits and show in the
  management UI's Delayed column.

## Node.js example

AMQP 0-9-1 needs the header as a long. amqplib picks an integer encoding
from the value; make it explicit with a typed field value.

```ts
function publishDelayed(exchange: string, key: string, body: Buffer, delayMs: number, opts: amqp.Options.Publish = {}) {
  const deliverAt = Date.now() + delayMs;
  return publishConfirmed(exchange, key, body, {
    ...opts,
    headers: { ...opts.headers, "x-opt-delivery-time": { "!": "long", value: deliverAt } },
  });
}

// "Cancel the order if it is still unpaid in 30 minutes."
await publishDelayed("orders.commands", "expire-unpaid-order", Buffer.from(JSON.stringify(cmd)), 30 * 60_000, {
  messageId: cmd.commandId,
  contentType: "application/json",
});
```

The consumer re-checks state when it runs ("is the order still unpaid?").
The delay is a hint to look again, not proof the condition still holds.

### Pre-4.4 fallback: TTL wait queue

```ts
await ch.assertQueue("orders.expire-unpaid.wait-30m", {
  durable: true,
  arguments: {
    "x-queue-type": "quorum",
    "x-message-ttl": 30 * 60_000,
    "x-dead-letter-exchange": "orders.commands",
    "x-dead-letter-routing-key": "expire-unpaid-order",
  },
});
// Publish to the wait queue via the default exchange; no consumer reads it.
await publishConfirmed("", "orders.expire-unpaid.wait-30m", body, { messageId, contentType: "application/json" });
```

One wait queue per fixed delay. For quorum queues, set the DLX
`dead-letter-strategy` to `at-least-once` if a lost reminder matters.

## Choosing by horizon

| Delay | Use |
|---|---|
| Seconds to minutes (retry backoff) | Delayed retry (4.3+) or native delay (4.4+); TTL tiers before that |
| Minutes to a few hours, bounded volume | Native delay (4.4+) or TTL wait queues |
| Days, weeks, or must be editable or cancellable | Application scheduler: a `scheduled_jobs` table, polled with `FOR UPDATE SKIP LOCKED`, publishing through the outbox |

A broker is a poor calendar. Delayed messages cannot be listed by due date,
edited, or cancelled individually, and a large backlog of far-future
messages inflates queue length and recovery time.

## Real-world use case

Ecommerce reminders: "abandoned cart" emails at 1 hour use native delay on
a quorum queue; the consumer checks the cart is still abandoned. "Your
subscription renews in 7 days" lives in the scheduler table, because the
user can cancel or change the date before then.

## Use when

- The delay is short relative to the message's useful life.
- The consumer can re-check state at delivery time.
- Volume of pending delayed messages is bounded and known.

## Do not use when

- Users can cancel or reschedule. Store it, then publish when due.
- Precision to the second matters under load; delivery is "at or after".
- The broker is older than 4.4 and the only plan is the plugin.

## Common mistakes

- Sending `x-opt-delivery-time` as a relative delay (it is absolute ms).
- Sending it to a classic queue, which ignores it.
- Per-message `expiration` on a shared classic wait queue: head-of-line
  blocking makes short delays wait for long ones.
- Introducing the archived plugin because an old blog post recommends it.
- Treating delivery as proof the condition holds.

## Production considerations

- Graph the Delayed count per queue; a growing number means producers
  schedule faster than time passes, or a clock is wrong.
- Producer clocks matter for absolute timestamps. Run NTP.
- When migrating off the plugin, drain it first: disabling the plugin
  discards messages it still holds.

## Interview-level understanding

- **How did delays work before 4.4?** TTL plus dead-lettering into the real
  destination, or the now-archived plugin.
- **Why not schedule a 30-day reminder in RabbitMQ?** It cannot be listed,
  changed, or cancelled, and it counts against the queue's length and
  recovery time for a month. A database row can be all of those.
- **What does the native delay confirm mean?** The message is replicated and
  safe; it says nothing about when it will be consumed.
