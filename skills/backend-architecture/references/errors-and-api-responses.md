# Errors and API responses

Clients should be able to handle every failure by code, not by parsing
messages, and every response from the API should have the same shape.
Internally, business code should raise errors that mean something without
knowing about HTTP, and one place should translate them.

## An error hierarchy

```ts
// shared/kernel/errors.ts  (no framework imports)
export abstract class AppError extends Error {
  abstract readonly kind: "validation" | "not_found" | "conflict" | "forbidden" | "unauthenticated" | "unavailable";
  constructor(
    readonly code: string,               // stable, documented: "ORDER_NOT_FOUND"
    message: string,                      // safe to show a client
    readonly details?: Record<string, unknown>,
    options?: { cause?: unknown },
  ) {
    super(message, options);
    this.name = new.target.name;
  }
}
export class ValidationError extends AppError { readonly kind = "validation"; }
export class NotFoundError extends AppError { readonly kind = "not_found"; }
export class ConflictError extends AppError { readonly kind = "conflict"; }
export class ForbiddenError extends AppError { readonly kind = "forbidden"; }
export class UnauthenticatedError extends AppError { readonly kind = "unauthenticated"; }
export class DependencyUnavailableError extends AppError { readonly kind = "unavailable"; }
```

Keep the hierarchy shallow. Error codes carry the detail; classes carry the
category that decides the status.

## Operational versus programmer errors

| Operational | Programmer |
|---|---|
| Expected failures in a correct program: invalid input, not found, conflict, a dependency down | Bugs: undefined property access, wrong argument types, broken invariants |
| Handle: map to a 4xx or 503, log at `info`/`warn` | Do not handle locally: log at `error`, return 500, fix the code |
| Keep the process running | For `uncaughtException`, log and exit; let the orchestrator restart a clean process |

Never swallow errors with an empty `catch`. Wrap with context and keep the
original as `cause`.

## Map once, at the edge

```ts
// api/error-handler.ts  (Express; the last middleware)
const STATUS: Record<AppError["kind"], number> = {
  validation: 422, not_found: 404, conflict: 409, forbidden: 403, unauthenticated: 401, unavailable: 503,
};

export function errorHandler(log: Logger): ErrorRequestHandler {
  return (err, req, res, _next) => {
    if (err instanceof AppError) {
      log.info({ code: err.code, kind: err.kind }, "request failed");
      return res.status(STATUS[err.kind]).json(fail(err.code, err.message, err.details));
    }
    if (isSchemaValidationError(err)) {
      return res.status(400).json(fail("INVALID_REQUEST", "Request is invalid", formatIssues(err)));
    }
    log.error({ err }, "unhandled error");
    return res.status(500).json(fail("INTERNAL", "Something went wrong"));
  };
}
```

Fastify: `app.setErrorHandler(...)` with the same mapping. NestJS: a global
exception filter (`@Catch()`) that maps `AppError` kinds; keep Nest's
`HttpException` subclasses out of services so they remain framework-free.

Status code guide: 400 malformed request, 401 not authenticated, 403
authenticated but not allowed, 404 not found (also for resources the caller
may not know exist), 409 state conflict or duplicate, 422 well-formed but
fails business validation, 429 rate limited, 503 dependency unavailable,
500 bug. Teams that prefer 400 for all validation failures can do so; be
consistent and document it.

## Never leak internals

A response never contains stack traces, SQL, ORM error codes, file paths,
internal hostnames, or secrets. Return a stable code, a safe message, and the
request id so support can find the log line. Production and development may
differ only in log verbosity, never in what clients receive by default.

## Response shape

Pick one shape and use it everywhere. Two common choices:

**A simple envelope**

```json
{ "data": { "id": "ord_123", "status": "pending" } }
{ "data": [ ... ], "page": { "nextCursor": "eyJ...", "limit": 20 } }
{ "error": { "code": "ORDER_NOT_FOUND", "message": "Order not found", "requestId": "4f1c..." } }
```

**RFC 9457 problem details for errors** (successor of RFC 7807), served as
`application/problem+json`:

```json
{
  "type": "https://api.example.com/errors/order-not-found",
  "title": "Order not found",
  "status": 404,
  "detail": "No order ord_123 for this account",
  "instance": "/v1/orders/ord_123",
  "code": "ORDER_NOT_FOUND",
  "requestId": "4f1c..."
}
```

Use problem details for public APIs or where clients already expect them.
Either way, the success shape and the error shape are fixed and documented.

Helpers keep controllers short and consistent:

```ts
export const ok = <T>(data: T, meta?: object) => ({ data, ...meta });
export const fail = (code: string, message: string, details?: unknown) => ({
  error: { code, message, details, requestId: requestContext.getStore()?.requestId },
});
```

Do not add `success: true` and also use status codes for the same meaning;
the status code already says it.

## DTOs and serialisation

Map domain objects to response DTOs explicitly (`toOrderDto`). Returning ORM
entities directly exposes internal fields (password hashes, soft-delete
flags), ties the API to the schema, and can serialise lazy relations. Use
response schemas (Fastify serialisers, class-transformer, zod) to strip
unknown fields.

## Pagination, versioning, and consistency

- One pagination style across the API (cursor preferred), with the same
  query parameters and response fields everywhere.
- Version the public API (`/v1`) and change it additively. Breaking changes
  are a new version with a deprecation window.
- Same naming convention (camelCase or snake_case) everywhere, ISO 8601
  timestamps in UTC, money as integer minor units plus currency.

## Anti-patterns

| Smell | Move |
|---|---|
| `res.status(500).json({ error: err.message })` | Central handler; generic message for unknown errors |
| Services throwing `HttpException` or `createError(404)` | Domain errors; map at the edge |
| A different error shape per controller | One helper, one handler |
| `try { ... } catch (e) { return null }` | Let it propagate, or convert to a named domain error |
| Error messages as the client's only signal | Stable codes |
| Returning ORM entities from controllers | Explicit DTOs |
