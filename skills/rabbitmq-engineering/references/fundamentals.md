# Fundamentals

The model every other reference builds on. Read this when the repo is new to
RabbitMQ or when you need to explain a design to someone who is.

## Concept

RabbitMQ is a message broker. Producers publish messages to an **exchange**.
The exchange copies each message into zero or more **queues** according to
**bindings**. Consumers read from queues and **acknowledge** each message
when they finish with it. The broker deletes a message only after the ack.

Producers never write to queues directly. Even "publish to queue X" goes
through the default exchange, which routes by queue name.

## Why it exists

It decouples who produces work from who does it, in time and in number:

- **Time.** The producer returns before the work is done. Work survives a
  consumer restart because it waits in a queue.
- **Number.** One message can reach many consumers (fan-out), or many
  consumers can share one queue (competing consumers).
- **Rate.** A queue absorbs bursts the consumers cannot handle at once.

## How it works

```text
            publish(exchange, routingKey, body, props)
 Producer ───────────────────────────────► Exchange
                                              │  bindings: (queue, bindingKey, args)
                              ┌───────────────┼───────────────┐
                              ▼               ▼               ▼
                           Queue A         Queue B        (no match:
                              │               │            dropped, or
                     deliver  │               │            returned if
                     (tag 1)  ▼               ▼            mandatory)
                         Consumer 1      Consumer 2
                              │
                         ack(tag 1) ──► broker deletes the message
```

The pieces:

| Term | What it is | Trap |
|---|---|---|
| Connection | One TCP (or TLS) connection to the broker | Expensive. One or two per process, long-lived. |
| Channel | A lightweight session multiplexed on a connection | Not shareable across concurrent publishers in most clients; a channel error closes the channel. |
| Exchange | A routing function | Holds no messages. |
| Queue | An ordered buffer of messages | Where messages live and where limits apply. |
| Binding | A rule linking exchange to queue (or exchange) | Topology is declared by code or definitions; both must agree. |
| Routing key | A string set by the publisher | Meaning depends on the exchange type. |
| Delivery tag | Per-channel counter identifying a delivery | Ack on the same channel that received it, or the ack fails. |
| Virtual host | An isolated namespace of exchanges, queues, and bindings, with its own user permissions | Use one per environment or tenant, not one per service. |

Message properties worth setting on every publish: `messageId` (stable,
used for idempotency), `contentType`, `type` (event or command name),
`correlationId`, `timestamp`, `persistent` (classic queues), `headers`
(contract version, causation id, trace context).

### Lifecycle of one message

1. Publish to an exchange. If no binding matches, the message is dropped,
   unless the publisher set `mandatory` (the broker returns it) or the
   exchange has an alternate exchange.
2. The message is enqueued in each matching queue. With publisher confirms
   on, the broker acks the publish once every target queue has it (for
   quorum queues, once a majority of replicas has it).
3. The broker delivers it to a consumer, up to the consumer's prefetch
   limit of unacked messages.
4. The consumer acks (delete), rejects or nacks without requeue
   (dead-letter or drop), or nacks with requeue (back to the queue).
5. If the channel or connection dies before an ack, the message goes back
   to the queue and is redelivered with `redelivered = true`.

## Delivery semantics

| Semantics | How | Cost |
|---|---|---|
| At-most-once | `noAck: true`, or ack before processing | Loses messages on any crash |
| At-least-once | Publisher confirms, durable queues, persistent messages, manual ack after processing | Duplicates on redelivery |
| Exactly-once | Not offered by RabbitMQ end to end | Get the effect with at-least-once plus idempotent consumers |

## Node.js example

```ts
import * as amqp from "amqplib";

const conn = await amqp.connect(process.env.AMQP_URL!, {
  clientProperties: { connection_name: "orders-api" },
});
const ch = await conn.createConfirmChannel();
await ch.assertExchange("orders.events", "topic", { durable: true });
await ch.assertQueue("billing.order-placed", { durable: true, arguments: { "x-queue-type": "quorum" } });
await ch.bindQueue("billing.order-placed", "orders.events", "order.placed.v1");

ch.publish("orders.events", "order.placed.v1", Buffer.from(JSON.stringify({ orderId: "o_1" })), {
  messageId: "evt_01J...",
  contentType: "application/json",
  persistent: true,
});
await ch.waitForConfirms();
```

## Real-world use case

An order service publishes `order.placed.v1`. Billing, email, and analytics
each bind their own queue. Email being down for an hour delays email only;
orders still go through and the email queue drains when it comes back.

## Use when

- Work can finish after the request returns.
- More than one independent component reacts to the same fact.
- Load arrives in bursts that consumers should smooth out.

## Do not use when

- The caller needs the result to continue. Use a direct call.
- One process does all the work. Use an in-process queue or a job table.

## Common mistakes

- Opening a connection per publish. It exhausts file descriptors and adds
  latency. Reuse one.
- Assuming a published message arrived. Without confirms, a publish into a
  closing channel vanishes silently.
- Publishing to an exchange with no bindings yet and expecting the message
  to wait. It is dropped.
- Acking on a different channel than the one that delivered.

## Production considerations

- Name connections (`connection_name`) so the management UI shows which
  service owns each one.
- Declare topology idempotently at startup or through definitions, and make
  arguments identical everywhere: redeclaring a queue with different
  arguments fails with `PRECONDITION_FAILED` and closes the channel.
- Set a heartbeat (the broker default of 60 seconds is fine) so dead TCP
  connections are detected.

## Interview-level understanding

- **Why can't a producer publish straight to a queue?** It always publishes
  to an exchange; the default exchange routes by queue name, which looks
  like direct publishing.
- **What does `redelivered` tell you?** That the message was delivered at
  least once before and not acked. It does not tell you whether the earlier
  attempt had side effects, so idempotency still decides correctness.
- **Where does a message live between publish and ack?** In the queue. It
  is marked unacked while a consumer holds it and returns to ready if that
  consumer's channel closes.
