# Configuration and infrastructure connectors

Configuration and connections are the backbone every request depends on.
Done well, a bad setting stops the process at boot with a clear message, and
every database, cache, and broker has one connection owner with a defined
start, health check, and shutdown. Done badly, `process.env.X` is read in 40
files and a pool is opened per request.

## Centralised, validated configuration

One module reads the environment, validates it, and exports a typed, frozen
object. Nothing else reads `process.env`.

```ts
// src/config.ts
import { z } from "zod";

const Env = z.object({
  NODE_ENV: z.enum(["development", "test", "production"]).default("development"),
  PORT: z.coerce.number().int().positive().default(3000),
  DATABASE_URL: z.string().url(),
  DB_POOL_MAX: z.coerce.number().int().min(1).max(100).default(10),
  REDIS_URL: z.string().url().optional(),
  JWT_SECRET: z.string().min(32),
  LOG_LEVEL: z.enum(["fatal", "error", "warn", "info", "debug", "trace"]).default("info"),
});

export type AppConfig = ReturnType<typeof loadConfig>;

export function loadConfig(env: NodeJS.ProcessEnv = process.env) {
  const parsed = Env.safeParse(env);
  if (!parsed.success) {
    // Names only; never print values, they may be secrets
    const bad = parsed.error.issues.map((i) => i.path.join(".")).join(", ");
    throw new Error(`Invalid configuration: ${bad}`);
  }
  const e = parsed.data;
  return Object.freeze({
    env: e.NODE_ENV,
    port: e.PORT,
    db: { url: e.DATABASE_URL, poolMax: e.DB_POOL_MAX },
    redis: e.REDIS_URL ? { url: e.REDIS_URL } : null,
    auth: { jwtSecret: e.JWT_SECRET },
    log: { level: e.LOG_LEVEL },
  });
}
```

Rules:

- Validate at startup, fail fast, and report which keys are wrong without
  printing their values.
- Group by concern (`db`, `auth`, `mail`) and pass only the slice a
  component needs (`new PgPool(config.db)`), which keeps components testable.
- Required means required in every environment. Defaults are for values that
  are safe everywhere (port, pool size), never for secrets or URLs to
  production systems.
- Environment differences come from values, not code branches. Avoid
  `if (env === "production")` scattered through business code; express the
  difference as a config value (`mail.driver`, `features.x`).
- Node 20.6+ can load files with `node --env-file=.env`; `dotenv` works
  everywhere. Load `.env` only in development. Commit `.env.example`, never
  `.env`.
- Secrets in production come from the platform (a secrets manager, Kubernetes
  secrets, the host's encrypted variables). Rotate without code changes.
  Never log the config object whole.

## Connectors and the singleton question

Pools and clients are expensive and meant to be shared: one per resource per
process. That is the real point of the singleton pattern here. Implement it
by creating the instance once in the composition root and passing it around,
not by a global `getInstance()` that business code calls.

```ts
// src/infra/postgres.ts
import { Pool } from "pg";

export function createPgPool(cfg: { url: string; poolMax: number }, log: Logger) {
  const pool = new Pool({
    connectionString: cfg.url,
    max: cfg.poolMax,
    idleTimeoutMillis: 30_000,
    connectionTimeoutMillis: 5_000,
  });
  pool.on("error", (err) => log.error({ err }, "idle pg client error")); // otherwise it crashes the process
  return {
    pool,
    async check() { await pool.query("SELECT 1"); },
    async close() { await pool.end(); },
  };
}
```

```ts
// src/infra/mongo.ts
import mongoose from "mongoose";

export async function connectMongo(cfg: { url: string; poolMax: number }, log: Logger) {
  mongoose.set("strictQuery", true);
  const conn = await mongoose.createConnection(cfg.url, {
    maxPoolSize: cfg.poolMax,
    serverSelectionTimeoutMS: 5_000,
    autoIndex: false,            // build indexes through migrations or a deploy step in production
  }).asPromise();
  conn.on("disconnected", () => log.warn("mongo disconnected"));
  conn.on("reconnected", () => log.info("mongo reconnected"));
  return {
    conn,
    async check() { await conn.db!.admin().ping(); },
    async close() { await conn.close(); },
  };
}
```

Pool sizing: total connections across all instances must stay below the
database's limit. Twenty pods with `max: 20` is 400 connections against a
Postgres default of 100. Size pools from that budget, and put PgBouncer or
the provider's pooler in front when instance counts grow. Serverless
functions need an external pooler or a driver built for it, because every
cold start opens new connections.

The same lifecycle shape applies to Redis clients, HTTP clients with
keep-alive agents, and message broker connections (broker specifics are in
`rabbitmq-engineering`).

## Separate connectors from repositories

The connector module knows how to connect, check, and close. Repositories
receive a pool or client and run queries. A repository never reads a URL or
opens a connection, so tests can hand it a test database's pool.

## Health checks

| Endpoint | Answers | Checks | Probe |
|---|---|---|---|
| `/livez` | Is the process alive and not deadlocked? | Nothing external | Liveness: restart on failure |
| `/readyz` | Can it serve traffic now? | Database ping, required caches, startup finished, not shutting down | Readiness: remove from load balancer on failure |

Do not put dependency checks in liveness. A database blip would make the
orchestrator restart every pod at once, which turns a short outage into a
long one. Keep checks fast (short timeouts) and cache their result for a
second or two under heavy probe traffic.

## Startup order

1. Load and validate config.
2. Create the logger.
3. Open connections and verify them (fail the boot if a required one is
   down, or retry with backoff for a bounded time).
4. Build the object graph (composition root).
5. Start listening and mark ready.

## Graceful shutdown

```ts
export function onShutdown(fn: () => Promise<void>, log: Logger, timeoutMs = 25_000) {
  let closing = false;
  const handler = async (signal: string) => {
    if (closing) return;
    closing = true;
    log.info({ signal }, "shutting down");
    const timer = setTimeout(() => { log.error("shutdown timed out"); process.exit(1); }, timeoutMs);
    timer.unref();
    try { await fn(); process.exit(0); }
    catch (err) { log.error({ err }, "shutdown failed"); process.exit(1); }
  };
  process.on("SIGTERM", handler);
  process.on("SIGINT", handler);
}

// in main.ts, the order matters
onShutdown(async () => {
  ready.set(false);                       // readiness fails, traffic drains
  await new Promise((r) => server.close(r)); // stop accepting, finish in-flight requests
  await workers.stop();                   // consumers stop taking work, finish current jobs
  await pg.close(); await redis?.quit();  // close pools last
}, log);
```

Keep the timeout below the platform's grace period (Kubernetes defaults to 30
seconds). Long-lived keep-alive and WebSocket connections need explicit
closing (`server.closeIdleConnections()` on Node 18.2+).

## Anti-patterns

| Smell | Move |
|---|---|
| `process.env.FOO` in services and repositories | Config module, injected slices |
| `new Pool()` or `mongoose.connect()` inside a request handler | One pool at startup |
| Config defaults for production URLs or secrets | Required, validated, no default |
| Logging the whole config or connection string | Log names and hosts, never credentials |
| No `pool.on("error")` handler | Add it; an idle client error otherwise crashes Node |
| Shutdown that calls `process.exit()` immediately | Drain, finish in-flight work, close pools, then exit |
| Mongoose `autoIndex` on in production | Build indexes deliberately (`schema-and-indexing.md`) |
