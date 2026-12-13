# Testing and validation

How to prove a messaging change works, including when things fail. A test
that publishes one message and sees it consumed is a smoke test, not
evidence of reliability.

## Concept

Three layers, each catching what the others cannot:

| Layer | Broker | Proves |
|---|---|---|
| Unit | None | Handler logic, contract validation, error classification (permanent or transient), idempotency logic against a test DB |
| Integration | Real RabbitMQ in a container | Topology, routing, acks, retries, DLQ, redelivery, restart survival, shutdown |
| Load | Real cluster shaped like production | Throughput, latency, prefetch choice, backpressure behaviour |

Mocking the AMQP client in integration tests proves nothing about the
broker. Mock it only in unit tests of code that should not know it exists.

## Why it exists

The bugs that matter in messaging live in failure paths: a nack loop, a
lost message on restart, a duplicate charge. They never show up in a happy
path test.

## Broker for tests

Pin the broker version production runs. Use Testcontainers when the repo
uses it (or Docker is available to the test runner), Compose otherwise.

```ts
// test/support/broker.ts
import { RabbitMQContainer, type StartedRabbitMQContainer } from "@testcontainers/rabbitmq";

export async function startBroker(): Promise<StartedRabbitMQContainer> {
  return new RabbitMQContainer("rabbitmq:4.4-management").start();
}
// broker.getAmqpUrl() gives the connection URL.
// broker.exec(["rabbitmqctl", "set_policy", ...]) applies policies under test.
```

```yaml
# docker-compose.test.yml
services:
  rabbitmq:
    image: rabbitmq:4.4-management
    ports: ["5672:5672", "15672:15672"]
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "-q", "check_port_connectivity"]
      interval: 5s
      retries: 20
```

Worktrees do not isolate ports. Use random ports (Testcontainers does) or
confirm the port answers your own container before running.

## The failure-path suite

Write these against the real broker. Names are the claims they prove.

```ts
// Vitest shown; use the repo's runner.
describe("billing.order-placed consumer", () => {
  it("routes order.placed.v1 to billing and not order.cancelled.v1", async () => {
    await publish(OrderPlacedV1, order());
    await publish(OrderCancelledV1, cancellation());
    await expectQueueDepthEventually("billing.order-placed", 0);
    expect(await charges.count()).toBe(1);
  });

  it("dead-letters an invalid message without retrying", async () => {
    await publishRaw("orders.events", "order.placed.v1", Buffer.from("{not json"));
    const dead = await getOneEventually("billing.order-placed.dlq");
    expect(dead.properties.headers["x-death"][0].reason).toBe("rejected");
    expect(handlerCalls()).toBe(0);
  });

  it("applies a duplicate delivery once", async () => {
    const evt = order();
    await publish(OrderPlacedV1, evt, { eventId: "evt-dup-1" });
    await publish(OrderPlacedV1, evt, { eventId: "evt-dup-1" });
    await settled();
    expect(await charges.count()).toBe(1);
  });

  it("retries a transient failure, then dead-letters at the limit", async () => {
    paymentProvider.failWith(503);
    await publish(OrderPlacedV1, order());
    const dead = await getOneEventually("billing.order-placed.dlq", { timeoutMs: 60_000 });
    expect(paymentProvider.calls()).toBe(MAX_ATTEMPTS); // derived from the retry policy under test
    expect(dead.properties.headers["x-death"][0].reason).toBe("delivery_limit");
  });

  it("redelivers when the consumer dies before acking, and processes once", async () => {
    handler.blockNext();               // handler starts, side effect not committed
    await publish(OrderPlacedV1, order());
    await handler.waitUntilBlocked();
    await worker.kill();               // close the connection with the message unacked
    await startWorker();
    await settled();
    expect(await charges.count()).toBe(1);
  });

  it("keeps topology and persistent messages across a broker restart", async () => {
    await worker.stop();
    await publish(OrderPlacedV1, order());
    await broker.restart();
    await startWorker();
    await settled();
    expect(await charges.count()).toBe(1);
  });

  it("finishes in-flight work on SIGTERM and loses nothing", async () => {
    handler.slowDown(500);
    await publishMany(OrderPlacedV1, 20);
    await sleep(100);
    await worker.shutdown("SIGTERM");
    await startWorker();
    await settled();
    expect(await charges.count()).toBe(20);
  });
});
```

Helpers like `getOneEventually` poll with `channel.get()` or the management
API until a deadline. Avoid fixed sleeps as assertions; poll for a
condition with a timeout.

Adapt the retry test to the mechanism: on brokers before 4.3, assert the
message passed through each retry tier and that `x-retry-count` reached the
cap. On 4.3+ apply the delayed-retry policy in the test with small delays
(for example `delayed-retry-min` 100 ms) so the suite stays fast.

Ordering, if the design claims it: publish N messages for one key, inject a
failure in the middle, and assert the side effects happened in order.

## Failure injection

| Failure | How |
|---|---|
| Consumer crash | Close the connection mid-handler, or `SIGKILL` the worker process |
| Broker restart | `container.restart()` or `docker restart` |
| Network partition, latency | Toxiproxy between client and broker (`@testcontainers/toxiproxy`) |
| Broker blocking publishers | `rabbitmqctl set_vm_memory_high_watermark 0` trips the memory alarm at once (test broker only); assert the service degrades and recovers after resetting it |
| Dependency down | Fake the dependency to return 5xx or time out |
| Poison message | Publish malformed bytes and unknown versions |

## Load testing

- RabbitMQ PerfTest (`pivotalrabbitmq/perf-test` image) for broker capacity
  with your queue type, message size, confirms, and prefetch:
  `docker run -it --rm pivotalrabbitmq/perf-test --uri amqp://... --queue-args x-queue-type=quorum --size 2000 --confirm 100 --qos 50 --producers 4 --consumers 8`
- Your own harness for end-to-end: publish at the target rate through the
  real publisher, measure consumer lag and p95 handler time, and watch queue
  depth stay flat.
- Report the numbers with the setup, not "it handles the load".

## Evidence for the PR

Feed `test-evidence` with measured output pairs: the suite output, and for
reliability claims the before state (for example, the nack loop reproduced:
the same delivery tag redelivered N times in 2 seconds) and the after state
(dead-lettered after the limit with `x-death` shown). State any failure you
could not test and why.

## Common mistakes

- Integration tests against a mocked channel.
- Sharing one broker and one queue name across parallel tests; use a vhost
  or unique queue names per test.
- Fixed `sleep(2000)` instead of polling for a condition.
- Testing only the happy path and calling the consumer reliable.
- A test broker version newer than production, so a 4.4 feature passes in
  CI and fails in prod.

## Production considerations

- Run the failure suite in CI on every change to messaging code.
- Keep a staging soak test for new queues: run real traffic shapes for a
  day and watch DLQ, redelivery, and memory.

## Interview-level understanding

- **How do you test that a consumer is idempotent?** Deliver the same
  message id twice, and kill the consumer between side effect and ack;
  assert one effect.
- **How do you test retries without slow tests?** Shrink delays through
  policy or config in the test environment, and assert counts and the final
  dead-letter reason.
- **What does a broker restart test prove?** That queues are durable,
  messages persistent, and the client reconnects and re-registers consumers.
