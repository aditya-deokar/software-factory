# Node.js implementation

A reference shape for RabbitMQ in a Node.js (TypeScript) service: connection
lifecycle with reconnect, topology as code, a confirmed publisher, typed
contracts, a consumer that decides ack, retry, or dead-letter, and graceful
shutdown. Adapt it to the repo: its logger, config, validator, and DI. If
the repo already wraps a client, extend that wrapper instead of adding a
second one.

## Pick the client

| Client | Gives you | Watch out for |
|---|---|---|
| `amqplib` | The low-level AMQP 0-9-1 API most code and examples use | No reconnect; you write it (below) |
| `amqp-connection-manager` | Reconnect around amqplib; setup functions re-run on every connect | Buffers publishes in memory while disconnected; a crash loses them. Pair with an outbox for anything important. |
| `rabbitmq-client` | Reconnect, confirmed publisher, consumer with concurrency, built in | Different API from amqplib examples |
| NestJS (`@nestjs/microservices` RMQ transport, `@golevelup/nestjs-rabbitmq`) | Decorators and DI over amqp-connection-manager | Unsafe defaults (auto-ack, requeue forever); see `nestjs-implementation.md` |
| RabbitMQ's AMQP 1.0 JavaScript client | AMQP 1.0, the core protocol from 4.0 | Newer, smaller ecosystem; check the package name and maturity before adopting |

Use what the repo already uses. In a new integration, `amqplib` with the
small lifecycle wrapper below keeps every behaviour visible and testable.

## Layout

```text
src/messaging/
  connection.ts    lifecycle, reconnect, blocked/unblocked
  topology.ts      exchanges, queues, bindings, DLX: one place, idempotent
  contracts/       one file per message: schema, version, exchange, routing key
  publisher.ts     confirmed publish of a contract
  consumer.ts      decode, validate, run handler, ack / retry / dead-letter
src/<domain>/...   business logic: imports a publisher port or receives a decoded message, never amqplib
```

## Contracts

```ts
// src/messaging/contracts/envelope.ts
import { z } from "zod"; // or the repo's validator

export const envelope = <P extends z.ZodTypeAny>(payload: P) =>
  z.object({
    eventId: z.string().min(1),
    eventType: z.string(),
    eventVersion: z.number().int().positive(),
    occurredAt: z.string().datetime(),
    producer: z.string(),
    correlationId: z.string(),
    causationId: z.string().optional(),
    payload,
  });

export function defineContract<P extends z.ZodTypeAny>(c: {
  exchange: string;
  eventType: string;
  eventVersion: number;
  payload: P;
}) {
  return { ...c, routingKey: `${c.eventType}.v${c.eventVersion}`, schema: envelope(c.payload) };
}

export type AnyContract = ReturnType<typeof defineContract<z.ZodTypeAny>>;
export type EnvelopeOf<C extends AnyContract> = z.infer<C["schema"]>;
export type PayloadOf<C extends AnyContract> = z.infer<C["payload"]>;

// src/messaging/contracts/order-placed.v1.ts
export const OrderPlacedV1 = defineContract({
  exchange: "orders.events",
  eventType: "order.placed",
  eventVersion: 1,
  payload: z.object({
    orderId: z.string(),
    customerId: z.string(),
    totalCents: z.number().int().nonnegative(),
    currency: z.string().length(3),
  }),
});
```

Evolution rules: adding an optional field is compatible (consumers must
ignore unknown fields, so do not use `.strict()` on payloads). Removing,
renaming, or changing a field's meaning is a new major version
(`order.placed.v2`), published alongside v1 until every consumer moves.

## Connection lifecycle

```ts
// src/messaging/connection.ts
import * as amqp from "amqplib";

// Logger is the repo's logger type (pino, winston, ...).
export type Conn = Awaited<ReturnType<typeof amqp.connect>>;
type Setup = (conn: Conn) => Promise<void>;

export const sleep = (ms: number) => new Promise((r) => setTimeout(r, ms));
export function withTimeout<T>(p: Promise<T>, ms: number, message: string): Promise<T> {
  let timer: NodeJS.Timeout;
  const timeout = new Promise<never>((_, reject) => (timer = setTimeout(() => reject(new Error(message)), ms)));
  return Promise.race([p, timeout]).finally(() => clearTimeout(timer));
}

export class AmqpConnection {
  private conn?: Conn;
  private closing = false;
  private readonly setups: Setup[] = [];

  constructor(private readonly url: string, private readonly name: string, private readonly log: Logger) {}

  /** Runs on every connect, in registration order: topology first, then publishers, then consumers. */
  register(setup: Setup) {
    this.setups.push(setup);
  }

  async start(): Promise<void> {
    for (let attempt = 0; !this.closing; attempt++) {
      let conn: Conn | undefined;
      try {
        conn = await amqp.connect(this.url, { clientProperties: { connection_name: this.name } });
        conn.on("error", (err) => this.log.error({ err }, "amqp connection error")); // unhandled 'error' crashes Node
        conn.on("blocked", (reason) => this.log.warn({ reason }, "amqp publishing blocked by broker"));
        conn.on("unblocked", () => this.log.info("amqp publishing unblocked"));
        for (const setup of this.setups) await setup(conn);
        conn.on("close", () => this.onClose());
        this.conn = conn;
        this.log.info({ attempt }, "amqp connected");
        return;
      } catch (err) {
        await conn?.close().catch(() => {});
        const delay = Math.min(30_000, 500 * 2 ** attempt) * (0.5 + Math.random() / 2);
        this.log.warn({ err, delay }, "amqp connect failed; retrying");
        await sleep(delay);
      }
    }
  }

  /** Any channel that dies unexpectedly calls this, so every setup re-runs on a fresh connection. */
  restart(reason: string) {
    this.log.warn({ reason }, "amqp restarting connection");
    void this.conn?.close().catch(() => {});
  }

  get connected() {
    return this.conn !== undefined;
  }

  async close() {
    this.closing = true;
    await this.conn?.close().catch(() => {});
  }

  private onClose() {
    this.conn = undefined;
    if (!this.closing) void this.start();
  }
}
```

A channel can close on its own (a `PRECONDITION_FAILED` redeclare, an ack
with a stale tag) while the connection stays up, and a consumer on it then
stops silently. Recycling the whole connection when any channel closes
unexpectedly is crude and reliable.

## Topology

```ts
// src/messaging/topology.ts
export async function declareTopology(conn: Conn) {
  const ch = await conn.createChannel();
  try {
    await ch.assertExchange("orders.events", "topic", { durable: true });
    await ch.assertExchange("billing.dlx", "topic", { durable: true });
    await ch.assertQueue("billing.order-placed.dlq", { durable: true, arguments: { "x-queue-type": "quorum" } });
    await ch.bindQueue("billing.order-placed.dlq", "billing.dlx", "#");
    await ch.assertQueue("billing.order-placed", {
      durable: true,
      arguments: { "x-queue-type": "quorum", "x-dead-letter-exchange": "billing.dlx" },
    });
    await ch.bindQueue("billing.order-placed", "orders.events", "order.placed.v1");
  } finally {
    await ch.close().catch(() => {}); // already closed if an assert failed
  }
}
```

Keep limits, delivery limits, and retry delays in broker policies where the
team can change them without redeploying (see `production-checklist.md`).

## Publisher

```ts
// src/messaging/publisher.ts
import { randomUUID } from "node:crypto";

export class BrokerUnavailableError extends Error {}

export class Publisher {
  private ch?: amqp.ConfirmChannel;

  constructor(private readonly amqpConn: AmqpConnection, private readonly producer: string, private readonly log: Logger) {
    amqpConn.register(async (conn) => {
      const ch = await conn.createConfirmChannel();
      ch.on("error", (err) => this.log.error({ err }, "publisher channel error"));
      ch.on("return", (msg) =>
        this.log.error({ routingKey: msg.fields.routingKey, messageId: msg.properties.messageId }, "unroutable message"),
      );
      ch.on("close", () => {
        if (this.ch === ch) {
          this.ch = undefined;
          this.amqpConn.restart("publisher channel closed");
        }
      });
      this.ch = ch;
    });
  }

  /** Resolves once the broker confirms. Pass eventId when republishing (outbox relay) so duplicates share an id. */
  async publish<C extends AnyContract>(
    contract: C,
    payload: PayloadOf<C>,
    meta: { correlationId: string; causationId?: string; eventId?: string },
    timeoutMs = 10_000,
  ): Promise<string> {
    const ch = this.ch;
    if (!ch) throw new BrokerUnavailableError("no channel");

    const env = contract.schema.parse({
      eventId: meta.eventId ?? randomUUID(),
      eventType: contract.eventType,
      eventVersion: contract.eventVersion,
      occurredAt: new Date().toISOString(),
      producer: this.producer,
      correlationId: meta.correlationId,
      causationId: meta.causationId,
      payload,
    });

    let accepted = true;
    const confirmed = new Promise<void>((resolve, reject) => {
      accepted = ch.publish(
        contract.exchange,
        contract.routingKey,
        Buffer.from(JSON.stringify(env)),
        {
          persistent: true,
          mandatory: true,
          contentType: "application/json",
          messageId: env.eventId,
          type: contract.routingKey,
          correlationId: meta.correlationId,
          appId: this.producer,
          timestamp: Math.floor(Date.now() / 1000),
          headers: {
            "x-event-version": contract.eventVersion,
            ...(meta.causationId ? { "x-causation-id": meta.causationId } : {}),
          },
        },
        (err) => (err ? reject(err) : resolve()),
      );
    });
    if (!accepted) await new Promise((r) => ch.once("drain", r)); // client buffer full: backpressure
    await withTimeout(confirmed, timeoutMs, "publish confirm timed out");
    return env.eventId;
  }
}
```

A timeout or nack does not mean the message was not delivered; it means you
do not know. Retry with the same `eventId`, or leave the outbox row unsent
so the relay retries.

## Consumer

```ts
// src/messaging/consumer.ts
export class PermanentError extends Error {}

type Handler<C extends AnyContract> = (env: EnvelopeOf<C>, ctx: { messageId: string; redelivered: boolean }) => Promise<void>;

export function consume<C extends AnyContract>(
  amqpConn: AmqpConnection,
  o: { queue: string; contract: C; prefetch: number; handler: Handler<C>; log: Logger },
) {
  let ch: amqp.Channel | undefined;
  let tag: string | undefined;
  let stopping = false;
  const inFlight = new Set<Promise<void>>();

  amqpConn.register(async (conn) => {
    const channel = await conn.createChannel();
    channel.on("error", (err) => o.log.error({ err, queue: o.queue }, "consumer channel error"));
    channel.on("close", () => {
      if (ch === channel && !stopping) amqpConn.restart(`consumer channel closed: ${o.queue}`);
    });
    await channel.prefetch(o.prefetch);
    const { consumerTag } = await channel.consume(
      o.queue,
      (msg) => {
        if (!msg) return amqpConn.restart(`consumer cancelled by broker: ${o.queue}`); // queue deleted, or timeout
        const p = handle(channel, msg).finally(() => inFlight.delete(p));
        inFlight.add(p);
      },
      { noAck: false },
    );
    ch = channel;
    tag = consumerTag;
  });

  async function handle(channel: amqp.Channel, msg: amqp.ConsumeMessage) {
    const messageId = msg.properties.messageId ?? "(none)";
    let env: EnvelopeOf<C>;
    try {
      env = o.contract.schema.parse(JSON.parse(msg.content.toString("utf8")));
    } catch (err) {
      o.log.error({ err, messageId, queue: o.queue }, "invalid message; dead-lettering");
      return settle(() => channel.reject(msg, false));
    }
    try {
      await o.handler(env, { messageId, redelivered: msg.fields.redelivered });
      settle(() => channel.ack(msg));
    } catch (err) {
      if (err instanceof PermanentError) {
        o.log.error({ err, messageId }, "permanent failure; dead-lettering");
        return settle(() => channel.reject(msg, false));
      }
      o.log.warn({ err, messageId }, "transient failure; retrying");
      // Quorum 4.3+ with a delayed-retry policy and delivery-limit: reject with requeue.
      // Older brokers: replace with retryOrDeadLetter() from retry-and-dlq.md.
      settle(() => channel.reject(msg, true));
    }
  }

  function settle(fn: () => void) {
    try {
      fn();
    } catch (err) {
      // Channel already closed: the broker will redeliver. Idempotency covers it.
      o.log.warn({ err, queue: o.queue }, "could not settle message; it will be redelivered");
    }
  }

  return {
    /** Stop taking new messages, wait for in-flight handlers, then close the channel. */
    async stop(graceMs = 25_000) {
      stopping = true;
      if (ch && tag) await ch.cancel(tag).catch(() => {});
      await Promise.race([Promise.allSettled([...inFlight]), sleep(graceMs)]);
      await ch?.close().catch(() => {});
    },
  };
}
```

The handler is business code. It receives a validated envelope, does its
work idempotently (inbox table, see `reliability.md`), and throws
`PermanentError` for failures retrying cannot fix.

## Wiring and graceful shutdown

```ts
const amqpConn = new AmqpConnection(config.amqpUrl, "billing-worker", log);
amqpConn.register(declareTopology);
const publisher = new Publisher(amqpConn, "billing", log);
const orders = consume(amqpConn, {
  queue: "billing.order-placed",
  contract: OrderPlacedV1,
  prefetch: config.prefetch,
  handler: (env, ctx) => billing.chargeForOrder(env.payload, { eventId: env.eventId, ...ctx }),
  log,
});
await amqpConn.start();

let shuttingDown = false;
async function shutdown(signal: string) {
  if (shuttingDown) return;
  shuttingDown = true;
  log.info({ signal }, "shutting down");
  await httpServer?.close();   // stop new requests that would publish
  await orders.stop();         // finish in-flight messages
  await amqpConn.close();      // then close channels and the connection
  process.exit(0);
}
process.once("SIGTERM", () => void shutdown("SIGTERM"));
process.once("SIGINT", () => void shutdown("SIGINT"));
```

Set the container's termination grace period longer than the consumer's
`graceMs`. Anything still unacked at exit is redelivered, which is safe
only because handlers are idempotent.

Health checks: report not-ready while `amqpConn.connected` is false or the
broker is blocking publishers, so load balancers stop sending traffic that
would publish.

## Real-world use case

An ecommerce API publishes `order.placed.v1` through the outbox relay using
`Publisher.publish(..., { eventId: row.id })`. A billing worker consumes it
with prefetch 10, charges through the payment provider with the event id as
the idempotency key, and dead-letters orders whose currency the provider
rejects.

## Common mistakes

- No `error` listener on the connection or channel; the process crashes on
  the first broker hiccup.
- Reconnecting the connection but not re-creating channels and consumers.
- Sharing one channel between the publisher and consumers; a consumer
  channel error then breaks publishing.
- Parsing JSON outside a try block, so one bad message crashes the worker
  and it redelivers forever.
- Business modules importing `amqplib`; tests then need a broker for logic.
- `process.exit()` on SIGTERM without draining in-flight work.

## Production considerations

- Log `messageId`, `correlationId`, routing key, queue, and redelivered on
  every failure. Propagate trace context in headers (W3C `traceparent`) so a
  trace spans publish and consume.
- Metrics per queue: handled, failed, dead-lettered, handler duration,
  in-flight.
- Read the URL from config with TLS (`amqps://`) in production; never commit
  credentials.

## Interview-level understanding

- **Why a channel per consumer?** A channel error closes only that channel;
  isolation keeps one bad consumer from stopping the rest, and acks must go
  back on the delivering channel anyway.
- **What must happen on reconnect?** Redeclare topology, re-create
  channels, re-apply prefetch, re-register consumers, and fail or retry
  publishes that were awaiting confirms.
- **Why do unknown fields need to be ignored?** So producers can add
  optional fields without a lockstep deploy of every consumer.
