# Retry and dead-lettering

How a failed message gets another chance, how many it gets, and where it
goes when it runs out. Every consumer that can fail needs an answer here.

## Concept

Split failures in two before choosing a mechanism:

| Kind | Examples | Action |
|---|---|---|
| Permanent | Schema invalid, unknown version, business rule says no, 4xx from a dependency | Dead-letter now, with the reason. Retrying cannot help. |
| Transient | Timeout, 5xx, deadlock, rate limit, dependency down | Retry with delay, bounded, then dead-letter |

A **dead-letter exchange (DLX)** is an ordinary exchange that receives
messages a queue gave up on. A **dead-letter queue (DLQ)** is the queue
bound to it. Messages are dead-lettered when they are rejected or nacked
without requeue, expire by TTL, overflow a length limit with `drop-head` or
`reject-publish-dlx`, or exceed a quorum queue's delivery limit.

The broker adds an `x-death` header recording each dead-lettering: `queue`,
`reason` (`rejected`, `expired`, `maxlen`, `delivery_limit`), `count`,
`exchange`, and `routing-keys`.

## Why it exists

Without a bound, a poison message loops forever, burns CPU, and blocks the
messages behind it. Without a DLQ, giving up means deleting data.

## Choosing a retry mechanism

Pick the first row your broker version supports.

| Broker | Mechanism | Backoff |
|---|---|---|
| Quorum, 4.3+ | `reject(msg, true)` + delayed-retry policy + `delivery-limit` + DLX | Linear: `min(min * delivery_count, max)` |
| Quorum, 4.4+ | Consumer republishes a copy with `x-opt-delivery-time`, waits for the confirm, then acks the original | Any (exponential, jitter) |
| Any | Retry ("wait") queues with TTL that dead-letter back to the work exchange | Fixed tiers (5s, 30s, 5m) |
| Not recommended | `nack(requeue=true)` with no delay | None; hot loop |
| Never add | Delayed-message-exchange plugin | Archived April 2026, single-node storage |

### Option A: quorum delayed retry (4.3+)

```bash
rabbitmqctl set_policy billing-retry "^billing\." \
  '{"delivery-limit": 5, "dead-letter-exchange": "billing.dlx", "delayed-retry-type": "failed", "delayed-retry-min": 2000, "delayed-retry-max": 60000}' \
  --priority 10 --apply-to quorum_queues
```

- `delayed-retry-type`: `failed` delays only returns that increment
  `delivery-count` (`basic.reject`, crashes); `returned` delays only those
  that do not (`basic.nack`); `all` delays both.
- The consumer calls `ch.reject(msg, true)` on a transient error. After 5
  failed deliveries the message goes to `billing.dlx` with reason
  `delivery_limit`.
- `basic.nack` with requeue does not count toward the limit from 4.3. Use
  reject.

### Option B: TTL retry queues (any version)

```text
 work exchange ──► [orders.process] ──► consumer
       ▲                 │ transient error: publish to retry exchange with
       │                 │ key "5s"/"30s"/"5m" (by attempt), confirm, then ack
       │                 ▼
       │      retry exchange (direct)
       │        ├─► [orders.process.retry.5s]  x-message-ttl=5000   ┐
       │        ├─► [orders.process.retry.30s] x-message-ttl=30000  ├ x-dead-letter-exchange = work exchange
       │        └─► [orders.process.retry.5m]  x-message-ttl=300000 ┘ x-dead-letter-routing-key = original key
       └──────────────────────────── expired ─┘
 attempts exhausted or permanent error: reject(requeue=false) → DLX → [orders.process.dlq]
```

Use queue-level TTL (`x-message-ttl`), one queue per delay tier. A
per-message `expiration` on a shared classic queue only expires at the head,
so a 5-minute message blocks a 5-second one behind it.

Count attempts in your own header (`x-retry-count`) set when republishing,
or read `x-death[].count` for the retry queue. Your own header is simpler
and survives tooling that strips `x-death`.

```ts
const TIERS = ["5s", "30s", "5m"] as const;

async function retryOrDeadLetter(msg: amqp.ConsumeMessage, err: unknown) {
  const attempt = Number(msg.properties.headers?.["x-retry-count"] ?? 0);
  if (isPermanent(err) || attempt >= TIERS.length) {
    ch.reject(msg, false); // to the DLX, with x-death reason "rejected"
    return;
  }
  await publishConfirmed("orders.retry", TIERS[attempt], msg.content, {
    ...msg.properties,
    headers: { ...msg.properties.headers, "x-retry-count": attempt + 1, "x-last-error": String(err).slice(0, 500) },
  });
  ch.ack(msg); // only after the retry copy is confirmed
}
```

Retries re-enter the work queue at the back, so they reorder messages. If
order matters, retry in place (block the key) instead, or park the key.

### Option C: native delay republish (4.4+)

The same shape as option B, but one hop: publish the copy back to the work
exchange with `headers["x-opt-delivery-time"]` set to `Date.now() + backoff`
(typed as a long, see `delayed-messaging.md`), confirm, then ack. Exponential
backoff with jitter becomes possible without a queue per tier.

## The DLQ

- Every DLQ has an owner, an alert on depth greater than zero (or a rate
  threshold for noisy flows), and a documented replay procedure.
- Keep the original routing key and headers. Dead-lettering preserves them
  and adds `x-death`; add `x-last-error` yourself so the reason is readable.
- Replay is a tool, not a reflex: fix the cause, then move messages back
  with a script or shovel that sets a fresh retry count.
- For quorum queues where losing a dead-lettered message is unacceptable,
  use `dead-letter-strategy: at-least-once`. It requires
  `overflow: reject-publish` and a configured DLX (and the `stream_queue`
  feature flag); with `drop-head` it silently falls back to at-most-once.

## Real-world use case

Notification service: SMS provider returns 503. Option A policy retries at
2s, 4s, 6s, 8s, then dead-letters. A 400 (invalid phone number) is rejected
without requeue on the first attempt. The on-call alert fires on DLQ depth;
the runbook explains how to replay after the provider recovers.

## Common mistakes

- `nack(msg, false, true)` in a catch block: an infinite, instant retry loop.
- A retry queue with no DLX back to the work exchange: messages sit there
  until TTL drops them for good.
- Retrying validation errors.
- A DLQ nobody alerts on. Messages pile up for months.
- Acking the original before the retry copy is confirmed: a crash between
  the two loses the message.
- Relying on the default delivery limit of 20 without a DLX, which drops
  the message at the limit.

## Production considerations

- Cap total retry time below the business deadline (an order confirmation
  email retried for six hours is useless).
- Retries multiply load on a struggling dependency; combine with a circuit
  breaker or lower concurrency when errors spike.
- Put retry policy in policies, not queue arguments, so it can be tuned
  without redeclaring queues.

## Interview-level understanding

- **How do you stop a poison message?** Bound deliveries (`x-delivery-limit`
  or a retry counter) and dead-letter it; classify permanent errors so they
  skip retries entirely.
- **Why one queue per delay tier?** TTL expiry on classic queues happens at
  the head; mixed delays in one queue block each other.
- **What is in `x-death`?** One entry per queue and reason, with a count,
  the exchange, and the routing keys used.
