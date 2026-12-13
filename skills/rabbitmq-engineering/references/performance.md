# Performance

Prefetch, concurrency, throughput, backpressure, and queue growth. Measure
before tuning; most RabbitMQ performance problems are long queues or a
connection per message, not broker limits.

## Concept

Throughput is limited by the slowest of: publisher round trips, broker disk
and replication, network, and consumer processing. Latency grows with queue
length. The healthy state is short queues and consumers that keep up.

## Why it exists

A broker hides overload until it fails all at once: queues grow, memory or
disk alarms trip, and the broker blocks every publisher. Tuning keeps it in
the healthy state and makes overload visible early.

## Prefetch (QoS)

`channel.prefetch(n)` caps unacked messages per consumer. It is the main
knob.

| Workload | Start at | Why |
|---|---|---|
| Slow jobs (seconds or more), uneven cost | 1 | Fair dispatch; a busy worker gets nothing new |
| Fast handlers (ms), I/O bound | 10-50 | Hides network round trips |
| Very fast, tiny messages | 100-300 | Throughput; measure memory |
| Priority queue | 1-5 | Prefetched messages cannot be reprioritised |

Unlimited prefetch (0) lets the broker push the whole queue into one
consumer's memory. Never ship it. Quorum queues do not support global
(per-channel) QoS; use per-consumer prefetch.

## Concurrency in Node.js

Node runs handlers on one thread. With prefetch `n`, up to `n` messages are
in flight, and the handlers interleave at `await` points. That is the
concurrency for I/O-bound work. CPU-bound work needs more processes
(containers, cluster, worker threads), each with its own connection.

```ts
await ch.prefetch(Number(process.env.CONSUMER_PREFETCH ?? 10));
await ch.consume(queue, (msg) => {
  if (msg) void handle(msg); // up to `prefetch` handlers in flight
}, { noAck: false });
```

Ordering dies at prefetch above 1 with async handlers: message 2 can finish
before message 1. Ordered consumers use prefetch 1 or per-key serialisation.

## Publisher throughput

- One long-lived connection per process; a channel per concurrent
  publishing context.
- Confirms: publish a batch, then `waitForConfirms()`, instead of awaiting
  each message. Or track confirms per message with callbacks.
- Keep messages small (tens of KB at most). Put large payloads in object
  storage and send a reference (claim check).
- Persistence and quorum replication add latency per confirm, not per
  message, when you batch.

## Backpressure

Two layers:

1. **Client buffer.** `channel.publish()` returns `false` when its write
   buffer is full. Stop publishing until the channel emits `drain`.
2. **Broker flow control.** When memory passes the high watermark (default
   0.6 of RAM) or free disk drops below the limit, the broker blocks
   publishing connections. amqplib emits `blocked` and `unblocked` on the
   connection. Publishers must not pile up unbounded in-process buffers
   while blocked; fail the request or shed load.

```ts
async function publishWithBackpressure(ch: amqp.ConfirmChannel, ex: string, key: string, body: Buffer, opts: amqp.Options.Publish) {
  if (!ch.publish(ex, key, body, opts)) await new Promise((r) => ch.once("drain", r));
}
conn.on("blocked", (reason) => { logger.warn({ reason }, "broker blocked publishing"); health.degrade("amqp"); });
conn.on("unblocked", () => health.restore("amqp"));
```

## Queue growth

- A queue that grows steadily means consumers are too slow. Add consumers,
  raise prefetch for I/O-bound work, or fix the slow dependency.
- Set `max-length` or `max-length-bytes` with a deliberate overflow choice
  (`reject-publish` pushes back on producers; `drop-head` sheds the oldest).
- Long backlogs cost recovery time on restart and memory for indexes.
  Streams are the tool for retained history.
- `x-queue-mode: lazy` is not a fix; it has been ignored since 3.12.

## Load balancing

- Consumers on one queue share work by prefetch. Spread consumers across
  nodes; clients reconnect to any node.
- Quorum queue leaders should spread across cluster nodes (the default
  placement does this). A hot queue is limited by its leader's node; shard
  into several queues if one queue is the bottleneck.

## Real-world use case

Image processing at 50 jobs/s, 2 s each: 100 jobs must run at once. Resizing
is CPU-bound, so that means about 100 worker processes (for example 25 pods
with 4 workers each), each with its own connection and prefetch 1, on a
quorum queue. Autoscale on queue depth and consumer utilisation, not CPU
alone. If the job were I/O-bound (calling a resize API), 10 processes with
prefetch 10 would do the same work.

## Common mistakes

- A new connection or channel per publish.
- Prefetch 0 (unlimited) or 1000 on slow jobs.
- Ignoring `publish()` returning false and the `blocked` event.
- Measuring throughput with an empty queue and tiny messages, then
  promising it in production.
- Using a priority queue or lazy mode to cover for too few consumers.

## Production considerations

- Load test with production-like message sizes, persistence, confirms, and
  queue types, using RabbitMQ PerfTest (the `pivotalrabbitmq/perf-test`
  image) or your own harness (see `testing.md`).
- Alert on memory and disk alarms, publisher blocking, queue depth growth
  rate, and consumer utilisation.
- Raise the disk free limit above the small default on production nodes;
  running out of disk stops every publisher.

## Interview-level understanding

- **What does prefetch control?** The number of unacked messages a consumer
  may hold. Low means fair and slow; high means fast and less fair.
- **Why does a growing queue hurt even with enough disk?** Latency rises
  linearly with depth, restarts take longer, and the broker spends more on
  indexes. Short queues are fast queues.
- **What is flow control?** The broker throttling or blocking publishers
  when memory or disk crosses a threshold.
