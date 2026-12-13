# Queue patterns

Queue type, properties, and the consumption patterns built on them. Verify
the broker version first; several features here are version-gated.

## Concept

A queue is an ordered buffer with a type and a set of arguments. The type
decides replication and which features exist. Arguments are fixed at
declaration; policies can change most of them later without redeclaring.

| Type | What it is | Choose when |
|---|---|---|
| Quorum | Replicated (Raft) durable FIFO queue | The default for anything that must survive a node loss: work queues, event subscriptions, commands |
| Classic | Single-node queue, durable or transient | Transient, exclusive, or server-named queues; reply queues; single-node dev |
| Stream | Append-only replicated log, non-destructive reads | Replay, very large fan-out, time-travel reads, high throughput logs |

Classic mirrored queues no longer exist (removed in 4.0). Quorum queues
replace them.

## Why it exists

Different work needs different trade-offs. Replication costs latency and
disk; a temporary reply queue needs none of it. Streams keep history, which
a queue never does.

## Properties

| Property | Meaning | Notes |
|---|---|---|
| `durable` | Queue definition survives broker restart | Quorum and stream queues are always durable |
| `persistent` (message) | Message written to disk | Needed on classic queues; quorum queues persist every message |
| `exclusive` | Owned by one connection, deleted when it closes | Classic only |
| `autoDelete` | Deleted when the last consumer unsubscribes | Classic only; use for temporary subscriptions |
| `x-expires` | Delete the queue after it is unused this long (ms) | Cleans up abandoned per-client queues |
| `x-message-ttl` | Messages expire after this long (ms) | Expired messages can be dead-lettered |
| `x-max-length` / `x-max-length-bytes` | Cap the queue | `x-overflow`: `drop-head` (default), `reject-publish`, `reject-publish-dlx` (classic only) |
| `x-single-active-consumer` | Only one consumer receives at a time; others wait as standby | The tool for ordered processing with failover |
| `x-delivery-limit` | Quorum: dead-letter or drop after N failed deliveries | Default 20 from 4.0; `-1` disables (not recommended) |
| `x-dead-letter-exchange` / `x-dead-letter-routing-key` | Where rejected, expired, or over-limit messages go | Every quorum queue should have one |

## Patterns

### Work queue (competing consumers)

```text
 Producer ──► [ media.resize-image ] ──► Worker A  (prefetch 1)
                                    ├──► Worker B  (prefetch 1)
                                    └──► Worker C  (prefetch 1)
```

One queue, many consumers. The broker round-robins deliveries, limited by
each consumer's prefetch, so a slow worker gets less. Scale by adding
workers. Order across the queue is not preserved once there are two
consumers or any redelivery.

### Publish/subscribe

One exchange, one queue per subscribing service. Each service gets every
matching message and scales its own consumers on its own queue.

### Ordered processing

FIFO holds within one queue with one consumer and no requeues. To keep order
with failover, use `x-single-active-consumer: true`. To keep order per key
at higher throughput, shard: N queues, route by a hash of the key
(consistent-hash exchange plugin or a computed routing key), one active
consumer per shard. Streams with single active consumer are another option.

### Priority

- **Classic:** declare `x-max-priority` (keep it small, such as 5 or 10;
  each level has a cost). Messages carry the `priority` property.
- **Quorum, 4.3+:** strict priority over 32 levels (0-31), always on, no
  argument. A message without a priority counts as 4. `x-max-priority` is
  ignored. Strict means low priorities can starve while high ones keep
  arriving.
- Returned messages lose their priority position and requeue in the order
  they were returned.

Priority only matters when the queue has a backlog. With prefetch high,
consumers already hold low-priority messages, so keep prefetch low on
priority queues.

### Temporary and reply queues

Server-named (`assertQueue("")`), exclusive, auto-delete classic queues for
RPC replies or per-connection subscriptions. For request-reply, prefer
direct reply-to (`amq.rabbitmq.reply-to`), which needs no queue at all.

### Lazy queues

`x-queue-mode: lazy` has been ignored since 3.12; classic queues (v2, the
only version in 4.x) already keep most messages on disk, and quorum queues
never keep message bodies in memory. Remove the argument and any `lazy`
policy you find. Do not add it.

## Node.js example

```ts
const DLX = "billing.dlx";
await ch.assertExchange(DLX, "topic", { durable: true });
await ch.assertQueue("billing.order-placed.dlq", { durable: true, arguments: { "x-queue-type": "quorum" } });
await ch.bindQueue("billing.order-placed.dlq", DLX, "#");

await ch.assertQueue("billing.order-placed", {
  durable: true,
  arguments: {
    "x-queue-type": "quorum",
    "x-dead-letter-exchange": DLX,
    "x-delivery-limit": 5,
  },
});

// Ordered per account: one active consumer, others on standby.
await ch.assertQueue("ledger.postings", {
  durable: true,
  arguments: { "x-queue-type": "quorum", "x-single-active-consumer": true, "x-dead-letter-exchange": DLX },
});
```

Prefer policies for limits, TTLs, and DLX settings in production
(`rabbitmqctl set_policy ... --apply-to quorum_queues`). Queue arguments
cannot change without deleting the queue; policies can.

## Real-world use case

Product image processing: `media.resize-image` quorum queue, prefetch 1,
autoscaled workers, delivery limit 5, DLQ for images that keep failing.
Email: a quorum queue per notification type, DLQ with an alert. Live price
updates to browsers: classic, exclusive, auto-delete queue per websocket
gateway instance, bound to a fanout exchange; losing messages there is fine.

## Do not use when

- Quorum queues for throwaway, per-connection queues. They cannot be
  exclusive or non-durable.
- A queue as a database. Queues are fast when short. Long-lived backlogs of
  millions belong in a stream or a store.
- Priority to fix capacity. If high-priority work waits, add consumers.

## Common mistakes

- Declaring `x-queue-type: quorum` on a queue that already exists as
  classic. The declaration fails; migrate with a new queue name and a
  cutover.
- Expecting `x-max-priority` to work on a quorum queue.
- One queue shared by two different consumer services, each discarding the
  other's messages.
- Per-message TTL on a classic queue expecting exact timing; classic queues
  expire messages only when they reach the head.

## Production considerations

- Quorum queues need three or five nodes to tolerate one or two failures.
  On a single node they work but replicate nothing.
- Set length limits on any queue that could grow without bound, with an
  overflow behaviour you chose on purpose.
- Watch ready and unacked counts per queue, and consumer count; zero
  consumers on a work queue is an outage.

## Interview-level understanding

- **Why quorum over classic for work queues?** Replication across nodes with
  Raft, poison-message handling through the delivery limit, and no message
  bodies in memory. Classic is for transient or exclusive needs.
- **How do you keep order and still scale?** Partition by key into several
  queues, each with a single active consumer.
- **Why does priority need low prefetch?** Prefetched messages are already
  on the consumer; a high-priority arrival waits behind them.
