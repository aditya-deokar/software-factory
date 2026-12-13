# Logging and observability

A production backend has to answer "what happened to this request" and "is
the system healthy" without anyone attaching a debugger. That takes
structured logs with context, a correlation id that follows the request, and
metrics and traces for the paths that matter.

## One logger, created once

Create the logger in the composition root and pass it (or a child) down.
Pino is the common choice for performance and JSON output; Winston is fine
where it already exists. Do not mix both.

```ts
import pino from "pino";

export function createLogger(cfg: { level: string; pretty: boolean }) {
  return pino({
    level: cfg.level,
    redact: { paths: ["req.headers.authorization", "req.headers.cookie", "*.password", "*.token"], censor: "[redacted]" },
    base: { service: "orders-api" },
    ...(cfg.pretty ? { transport: { target: "pino-pretty" } } : {}),
  });
}
```

Winston equivalent: `winston.createLogger({ level, format: winston.format.combine(winston.format.timestamp(), winston.format.errors({ stack: true }), winston.format.json()), transports: [new winston.transports.Console()] })`.

In containers, log JSON to stdout and let the platform ship it. File
transports are for hosts without a collector.

## What a good log line has

- A level that means something: `error` needs a human, `warn` is unexpected
  but handled, `info` is a business-relevant event, `debug` is for
  development.
- A message that is a stable string, with data in fields:
  `log.info({ orderId, total }, "order placed")`, not template strings.
  Stable messages can be counted and alerted on.
- Context: correlation id, user or tenant id where allowed, route, duration.
- Errors as objects (`{ err }`) so the stack is serialised.

Never log passwords, tokens, full card numbers, session cookies, or whole
request bodies. Configure redaction and keep personal data to what the
privacy policy allows.

## Correlation ids

Accept an incoming id (`x-request-id`, or the W3C `traceparent` header) or
generate one, return it in the response, put it on every log line, and
forward it on outbound calls and messages.

```ts
import { AsyncLocalStorage } from "node:async_hooks";
import { randomUUID } from "node:crypto";

type Ctx = { requestId: string; userId?: string };
export const requestContext = new AsyncLocalStorage<Ctx>();

export function contextMiddleware(req: Request, res: Response, next: NextFunction) {
  const requestId = req.header("x-request-id") ?? randomUUID();
  res.setHeader("x-request-id", requestId);
  requestContext.run({ requestId }, next);
}

// logger mixin adds the id to every line without passing it around
const log = pino({ mixin: () => ({ requestId: requestContext.getStore()?.requestId }) });
```

`pino-http` and Fastify's built-in logger produce per-request child loggers
and request/response logs with durations.

## Request logging

Log one line per request on completion: method, route pattern (not the raw
URL with ids, which explodes cardinality), status, duration, request id.
Skip health checks or log them at `debug`.

## Errors

The central error handler (`errors-and-api-responses.md`) logs once:
operational errors at `warn` or `info` with their code, unexpected errors at
`error` with the stack. Do not log the same error at every layer as it
propagates.

## Metrics

Use RED for every service and endpoint, and USE for resources:

| Metric | What |
|---|---|
| Rate | Requests per second by route and status class |
| Errors | 5xx rate, plus business failures you care about |
| Duration | Latency histograms (p50, p95, p99) by route |
| Utilisation and saturation | Pool usage and wait time, event loop lag, memory, queue depth |

Expose Prometheus metrics (`prom-client`) or send through OpenTelemetry.
Keep label cardinality bounded: route patterns, not user ids.

## Tracing

OpenTelemetry is the standard. The Node SDK with auto-instrumentation covers
HTTP, Express, Fastify, pg, Mongoose, Redis, and more. Start it before any
other import (for example `node --import ./otel.js dist/main.js`), propagate
`traceparent` across services and through message headers, and export to the
team's backend through OTLP. Link logs to traces by adding `trace_id` and
`span_id` fields.

## Alerts

Alert on symptoms users feel (error rate, latency, saturation, DLQ depth),
with a runbook link, not on every logged error. A log nobody reads is cost;
an alert nobody can act on is noise.

## Anti-patterns

| Smell | Move |
|---|---|
| `console.log` in production code paths | Inject the logger |
| `log.error(err.message)` | `log.error({ err }, "what failed")` so the stack survives |
| Catch, log, rethrow at each layer | Log once at the boundary that handles it |
| Logging full request bodies | Log ids and sizes; redact secrets |
| Metrics labelled by user id or raw URL | Route patterns and bounded labels |
| Logger created per module with its own config | One root logger, child loggers per module |
