# NestJS implementation

RabbitMQ in a NestJS service. Three routes in, each with defaults that break
the hard rules in `SKILL.md` unless you override them. Read
`nodejs-implementation.md` first: the contracts, ack decisions, and
lifecycle rules there apply here unchanged. This file covers what Nest
changes. Checked against the NestJS v12 docs and the
`@golevelup/nestjs-rabbitmq` README (2026-12).

## Pick the route

| Route | Fits | Main limits |
|---|---|---|
| Built-in RMQ transport (`@nestjs/microservices`, `Transport.RMQ`) | Nest talking to Nest; one work queue per microservice; request-reply between Nest apps | Queue-centric: one queue per server and Nest's own message envelope. Topic routing needs `wildcards: true`. Non-Nest producers need a custom deserializer. |
| `@golevelup/nestjs-rabbitmq` | Explicit exchanges, topic routing, several queues per service, mixed-language producers and consumers | Default error behaviour requeues forever; the handler gets no channel, so it cannot `reject` |
| Custom module around the core wrapper | You need confirms, reject semantics, and shutdown you can see and test; or the repo already has the wrapper | You own the code (about 150 lines, in `nodejs-implementation.md`) |

Use what the repo already uses. For a new integration: the built-in
transport when it is Nest-to-Nest and queue-shaped, golevelup when exchanges
and routing matter, the custom module when reliability rules must be exact.

Whichever route: business logic lives in a provider (service). Controllers
and handlers decode, validate, call the service, and settle the message.

## Traps that apply to every route

- **Shutdown hooks are off by default.** Call `app.enableShutdownHooks()` in
  `main.ts`, or `onApplicationShutdown` never runs on SIGTERM and in-flight
  messages are cut off.
- **Global prefetch fails on quorum queues.** Keep prefetch per consumer
  (`isGlobalPrefetchCount: false` in the built-in transport).
- **Two registrations, two consumers.** A handler class provided in two
  modules subscribes twice. Provide it once.
- **Messaging setup in a request-scoped provider** creates connections per
  request. Keep it in singleton providers.

## Route 1: built-in RMQ transport

Install: `npm i @nestjs/microservices amqplib amqp-connection-manager`.

### Consumer (hybrid app)

```ts
// main.ts
const app = await NestFactory.create(AppModule);
app.connectMicroservice<MicroserviceOptions>({
  transport: Transport.RMQ,
  options: {
    urls: [process.env.AMQP_URL!],
    queue: "billing.order-placed",
    queueOptions: {
      durable: true,
      arguments: { "x-queue-type": "quorum", "x-dead-letter-exchange": "billing.dlx" },
    },
    noAck: false,               // default is true: auto-ack, messages lost on any crash
    nackOnInternalError: true,  // 12.6.1+: an unexpected throw dead-letters instead of staying unacked
    prefetchCount: 10,
    isGlobalPrefetchCount: false,
    gracefulShutdown: true,     // default false
    gracePeriod: 20_000,        // ms; keep below the container's termination grace period
  },
});
app.enableShutdownHooks();
await app.startAllMicroservices();
await app.listen(3000);
```

The transport asserts the queue, not the DLX exchange or DLQ it points at.
Declare those in definitions or a bootstrap provider (see Route 3's
topology step), or dead-lettered messages are dropped.

```ts
// billing/order-events.controller.ts
import { Controller } from "@nestjs/common";
import { Ctx, EventPattern, Payload, RmqContext } from "@nestjs/microservices";
import type { Channel, ConsumeMessage } from "amqplib";

@Controller()
export class OrderEventsController {
  constructor(private readonly billing: BillingService) {}

  @EventPattern("order.placed.v1")
  async onOrderPlaced(@Payload() data: unknown, @Ctx() ctx: RmqContext) {
    const channel = ctx.getChannelRef() as Channel;
    const msg = ctx.getMessage() as ConsumeMessage;

    const parsed = OrderPlacedV1.schema.safeParse(data);
    if (!parsed.success) return channel.reject(msg, false); // permanent: DLQ, no retry

    try {
      await this.billing.chargeForOrder(parsed.data.payload, { eventId: parsed.data.eventId });
      channel.ack(msg);
    } catch (err) {
      if (err instanceof PermanentError) return channel.reject(msg, false);
      // Quorum 4.3+ with delayed-retry policy and delivery-limit: reject with requeue.
      // Older brokers: republish to a retry tier, then ack (retry-and-dlq.md).
      channel.reject(msg, true);
    }
  }
}
```

An `RpcException` thrown from a handler is treated as a business error and
left unacked; settle the message yourself as above instead of relying on
what the transport does with exceptions.

### Producer

```ts
// app.module.ts
ClientsModule.register([
  {
    name: "BILLING_QUEUE",
    transport: Transport.RMQ,
    options: { urls: [process.env.AMQP_URL!], queue: "billing.order-placed", persistent: true },
  },
]);

// orders.service.ts
constructor(@Inject("BILLING_QUEUE") private readonly client: ClientProxy) {}

async announce(order: Order) {
  const record = new RmqRecordBuilder(envelopeFor(order))
    .setOptions({ messageId: eventId, contentType: "application/json", persistent: true })
    .build();
  await lastValueFrom(this.client.emit("order.placed.v1", record)); // await so failures surface
}
```

- `emit()` is for events, `send()` for request-reply. `send()` returns a
  cold Observable: nothing is sent until something subscribes. Await both
  with `lastValueFrom` so errors reach your code.
- Without `wildcards`, a client publishes to one named queue. That is
  point-to-point, not publish/subscribe. For fan-out, set `wildcards: true`
  with an `exchange` (topic by default), or use Route 2.
- The client buffers publishes in memory while disconnected (it uses
  amqp-connection-manager), so a crash loses them. Important events go
  through the outbox (`distributed-patterns.md`); the relay calls the
  client.

### Messages from non-Nest producers

The transport's wire format is Nest's own (a JSON body with `pattern` and
`data`). A message published by another stack has no `pattern`, so no
handler matches. Give the server a deserializer that maps your envelope to a
pattern:

```ts
import type { ConsumerDeserializer, IncomingEvent } from "@nestjs/microservices";

export class EnvelopeDeserializer implements ConsumerDeserializer {
  deserialize(value: any): IncomingEvent {
    if (value && typeof value.pattern === "string") return value; // already Nest-shaped
    return { pattern: `${value?.eventType}.v${value?.eventVersion}`, data: value };
  }
}
// options: { ..., deserializer: new EnvelopeDeserializer() }
```

Check what your Nest version passes to `deserialize` and how it derives the
pattern when `wildcards` is on, in a test against a real broker, before you
rely on it. Producers in other stacks then never need to know Nest exists.

## Route 2: `@golevelup/nestjs-rabbitmq`

```ts
// messaging.module.ts
@Module({
  imports: [
    RabbitMQModule.forRoot({ // older releases: forRoot(RabbitMQModule, { ... })
      uri: process.env.AMQP_URL!,
      exchanges: [
        { name: "orders.events", type: "topic" },
        { name: "billing.dlx", type: "topic" },
      ],
      prefetchCount: 10,
      defaultSubscribeErrorBehavior: MessageHandlerErrorBehavior.NACK, // default REQUEUE loops forever
      connectionInitOptions: { wait: true }, // fail fast at boot if the broker is unreachable
    }),
  ],
  providers: [OrderPlacedHandler],
})
export class MessagingModule {}
```

```ts
@Injectable()
export class OrderPlacedHandler {
  constructor(private readonly billing: BillingService, private readonly amqp: AmqpConnection) {}

  @RabbitSubscribe({
    exchange: "orders.events",
    routingKey: "order.placed.v1",
    queue: "billing.order-placed",
    queueOptions: {
      durable: true,
      arguments: { "x-queue-type": "quorum", "x-dead-letter-exchange": "billing.dlx" },
    },
  })
  async handle(msg: unknown, raw: ConsumeMessage): Promise<void | Nack> {
    const parsed = OrderPlacedV1.schema.safeParse(msg);
    if (!parsed.success) return new Nack(false); // to the DLX

    try {
      await this.billing.chargeForOrder(parsed.data.payload, { eventId: parsed.data.eventId });
      return; // void acks
    } catch (err) {
      if (err instanceof PermanentError) return new Nack(false);
      await this.retryLater(raw, err); // republish with a delay and a count, confirmed
      return; // then ack the original
    }
  }
}
```

- **Never `new Nack(true)` for retries.** It is `basic.nack` with requeue:
  an instant loop, and from RabbitMQ 4.3 it does not increment
  `delivery-count`, so the quorum delivery limit never stops it. The handler
  has no channel to call `reject` on, so retries go through
  `AmqpConnection.publish` to a retry tier or with `x-opt-delivery-time`
  (4.4+), as in `retry-and-dlq.md` options B and C.
- `AmqpConnection.publish(exchange, routingKey, message, options)`: set
  `messageId`, `persistent: true`, and `contentType` in `options`. The README
  does not promise publisher confirms; verify in your version, and use the
  outbox for events that must not be lost.
- Reconnects are handled (amqp-connection-manager), with the same in-memory
  buffering caveat as Route 1.
- golevelup's `AmqpConnection` shares a name with the core wrapper's class.
  Alias one on import if both exist.

## Route 3: custom module around the core wrapper

Reuse `AmqpConnection`, `Publisher`, `consume`, and `declareTopology` from
`nodejs-implementation.md` and give them a Nest lifecycle.

```ts
// messaging/messaging.module.ts
export const AMQP = Symbol("AMQP");

@Global()
@Module({
  providers: [
    {
      provide: AMQP,
      inject: [ConfigService, Logger],
      useFactory: (cfg: ConfigService, log: Logger) => {
        const conn = new AmqpConnection(cfg.getOrThrow("AMQP_URL"), cfg.get("SERVICE_NAME", "app"), log);
        conn.register(declareTopology); // registered first, so topology precedes channels
        return conn;
      },
    },
    {
      provide: Publisher,
      inject: [AMQP, ConfigService, Logger],
      useFactory: (conn: AmqpConnection, cfg: ConfigService, log: Logger) =>
        new Publisher(conn, cfg.get("SERVICE_NAME", "app"), log),
    },
    MessagingLifecycle,
  ],
  exports: [Publisher],
})
export class MessagingModule {}

// messaging/messaging.lifecycle.ts
@Injectable()
export class MessagingLifecycle implements OnApplicationBootstrap, OnApplicationShutdown {
  private readonly consumers: { stop(): Promise<void> }[] = [];

  constructor(@Inject(AMQP) private readonly conn: AmqpConnection, private readonly billing: BillingService, private readonly log: Logger) {}

  async onApplicationBootstrap() {
    this.consumers.push(
      consume(this.conn, {
        queue: "billing.order-placed",
        contract: OrderPlacedV1,
        prefetch: 10,
        handler: (env, ctx) => this.billing.chargeForOrder(env.payload, { eventId: env.eventId, ...ctx }),
        log: this.log,
      }),
    );
    await this.conn.start();
  }

  async onApplicationShutdown() {
    await Promise.all(this.consumers.map((c) => c.stop())); // drain in-flight work
    await this.conn.close();
  }
}
```

With `app.enableShutdownHooks()`, SIGTERM drains consumers before the
connection closes. Services inject `Publisher` and call
`publish(OrderPlacedV1, payload, meta)`, which resolves on the broker's
confirm. Once there are several consumers, a small `@Consume(queue, contract)`
decorator read through `DiscoveryService` keeps handlers next to their
services; build it only when the list gets long.

## Testing in Nest

- Build the real module graph with `Test.createTestingModule`, point it at a
  broker from Testcontainers, and run the failure-path suite from
  `testing.md`. Mock services, not the transport.
- `await app.close()` runs the shutdown hooks; use it to test graceful
  shutdown with messages in flight.
- Unit-test controllers and handlers by calling them with a fake
  `RmqContext` (or a raw `ConsumeMessage`) and asserting which settle call
  happened: ack, reject without requeue, or retry.

## Real-world use case

A NestJS ecommerce backend: the API app writes orders and outbox rows; a
relay provider publishes `order.placed.v1` with the custom `Publisher`. A
separate Nest worker app uses golevelup to subscribe billing, email, and
analytics queues to `orders.events` by routing key, with
`defaultSubscribeErrorBehavior: NACK`, a DLX per service, and retries
republished through delay tiers.

## Common mistakes

- Leaving `noAck` at its default `true` in the built-in transport.
- Leaving golevelup's default REQUEUE behaviour, or returning `new Nack(true)`.
- Forgetting `app.enableShutdownHooks()`, or leaving `gracefulShutdown` off.
- Calling `client.send()` without subscribing, then wondering why nothing
  arrived.
- Expecting the built-in client to fan out to several services without an
  exchange.
- Pointing a non-Nest producer at a Nest RMQ server with no deserializer.
- `isGlobalPrefetchCount: true` with quorum queues.
- Business logic in the controller, so the logic cannot be tested without a
  message.

## Production considerations

- Name connections per app (the `connection_name` client property, wherever
  your route lets you set connection options) so the management UI shows
  which Nest app owns each one.
- Expose broker connectivity in `@nestjs/terminus` health checks, so the
  app reports not-ready while disconnected.
- Keep queue arguments identical in every app that declares the same queue;
  a mismatch closes the channel with `PRECONDITION_FAILED`. Prefer one owner
  (definitions or one app) and `noAssert: true` elsewhere.

## Interview-level understanding

- **Why can a default Nest RMQ setup lose messages?** `noAck` defaults to
  true, so messages are acked on delivery, before the handler runs.
- **Why is `new Nack(true)` worse on RabbitMQ 4.3+?** `basic.nack` no longer
  counts toward the quorum delivery limit, so the loop never dead-letters.
- **Built-in transport or golevelup?** Built-in for queue-shaped Nest-to-Nest
  work and request-reply; golevelup when exchanges, topic routing, and
  non-Nest peers are part of the design.
