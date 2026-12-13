# Exchange patterns

Choosing the exchange type and the routing-key scheme. Get this right and new
consumers can subscribe without the producer changing.

## Concept

An exchange decides which bound queues get a copy of each message. The type
decides how it matches.

| Type | Matches on | Typical use |
|---|---|---|
| Direct | Routing key equals binding key | Commands to a named worker pool; routing by a small fixed set (`email`, `sms`) |
| Topic | Routing key matches a dotted pattern | Domain events, where consumers pick by entity, event, or version |
| Fanout | Nothing; every bound queue gets a copy | Broadcast, cache invalidation, "everyone hears this" |
| Headers | Header values, `x-match: all` or `any` | Routing on several attributes that do not fit one key |
| Default (`""`) | Routing key equals queue name | Point-to-point to one queue; quick scripts |

## Why it exists

Routing in the broker means the producer names what happened, and each
consumer decides what it cares about. Adding a consumer is a new binding, not
a producer change.

## How it works

Topic patterns split the key on dots. `*` matches exactly one word and `#`
matches zero or more words.

```text
Exchange: orders.events (topic)

routing key            binding "order.*.v1"   binding "order.#"   binding "#.cancelled.*"
order.placed.v1        yes                    yes                 no
order.cancelled.v1     yes                    yes                 yes
order.item.added.v1    no                     yes                 no
```

A binding of `#` on a topic exchange receives everything, like fanout. A
binding with no wildcards behaves like direct.

## Node.js example

```ts
// One topic exchange per bounded context that emits events.
await ch.assertExchange("orders.events", "topic", { durable: true });

// Each consumer owns its queue and its binding.
await ch.assertQueue("notifications.order-events", { durable: true, arguments: { "x-queue-type": "quorum" } });
await ch.bindQueue("notifications.order-events", "orders.events", "order.placed.*");
await ch.bindQueue("notifications.order-events", "orders.events", "order.shipped.*");

// Commands go to a direct exchange; the key names the action.
await ch.assertExchange("media.commands", "direct", { durable: true });
await ch.assertQueue("media.resize-image", { durable: true, arguments: { "x-queue-type": "quorum" } });
await ch.bindQueue("media.resize-image", "media.commands", "resize-image");

// Headers exchange: route on attributes.
await ch.assertExchange("reports", "headers", { durable: true });
await ch.assertQueue("reports.eu-pdf", { durable: true, arguments: { "x-queue-type": "quorum" } });
await ch.bindQueue("reports.eu-pdf", "reports", "", { "x-match": "all", region: "eu", format: "pdf" });

// Alternate exchange catches anything no binding matched.
await ch.assertExchange("orders.unrouted", "fanout", { durable: true });
await ch.assertExchange("orders.events", "topic", { durable: true, alternateExchange: "orders.unrouted" });
```

Declaring `orders.events` twice with different arguments fails. Decide the
alternate exchange when you first declare it, or set it with a policy
(`alternate-exchange`), which can change later without redeclaring.

## Naming conventions that age well

- Exchange: `<context>.events` for events, `<context>.commands` for
  commands. Context is the owner (`orders`, `billing`), not the consumer.
- Event routing key: `<entity>.<past-tense-verb>.v<major>`, such as
  `order.placed.v1`. The version in the key lets a consumer bind `v1` while
  `v2` rolls out.
- Command routing key: `<imperative-verb>-<noun>`, such as `resize-image`.
- Queue: `<consumer-service>.<purpose>`, such as `billing.order-placed`.
  The queue belongs to the consumer.

## Real-world use case

Ecommerce: `orders.events` (topic) carries `order.placed.v1`,
`order.cancelled.v1`, `order.shipped.v1`. Inventory binds `order.placed.*`
and `order.cancelled.*`; email binds `order.*.v1`; analytics binds `#`. A
new fraud service later binds `order.placed.*` with no change to orders.

## Choosing

```text
Does every consumer need every message?            yes → fanout
Is it a command for one worker pool?               yes → direct (or default exchange)
Do consumers select by entity / event / version?   yes → topic
Does routing depend on several independent attrs?  yes → headers (rare; check topic first)
```

Prefer topic for events even when today's consumers would be fine with
direct. It costs nothing and keeps future consumers cheap.

## Do not use when

- Headers exchanges for something a topic key can express. They are slower
  to reason about and harder to debug in the UI.
- One exchange per message type. It multiplies topology; one topic exchange
  per context is enough.
- Fanout when consumers then discard most messages in code. Use topic and
  let the broker filter.

## Common mistakes

- Consumers declaring the producer's exchange with different arguments.
  Agree on one declaration, or have the owner declare it and consumers only
  check it (`checkExchange`).
- Routing keys that encode data with unbounded values (`order.12345.placed`).
  Bindings cannot match usefully and the key leaks identifiers.
- Forgetting that unroutable messages are dropped. Use `mandatory` with a
  return handler, or an alternate exchange, and alert on it.
- Reusing one queue for two consumers that need different messages. Each
  consumer gets its own queue and binding.

## Production considerations

- Exchange-to-exchange bindings (`bindExchange`) let you split a firehose
  into sub-streams without touching producers.
- Keep the binding count per exchange reasonable; topic matching is fast,
  but thousands of bindings on one exchange is a smell.
- Document every exchange, its key scheme, and its owner next to the code.

## Interview-level understanding

- **Topic `#` versus fanout?** Same delivery, but topic keeps the option to
  narrow later. Fanout ignores the key entirely and is marginally cheaper.
- **What does the default exchange do?** It is a direct exchange that every
  queue is bound to by its own name. You cannot bind to it or delete it.
- **How do you detect messages no one receives?** `mandatory` plus a
  `return` handler on the publisher, or an alternate exchange feeding a
  queue you alert on.
