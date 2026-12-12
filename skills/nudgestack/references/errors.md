# Errors and retries

Errors are RFC 9457 `application/problem+json` with a stable `code`. Catalogue: https://nudgestack.co.in/docs/errors.md.

| SDK class | Kind | Action |
|---|---|---|
| `ValidationError` | invalid input (`fieldErrors`) | fix the input |
| `AuthenticationError` | key missing, revoked, mistyped | check the key |
| `AuthorizationError` | key may not do this (`insufficient_scope` names the scopes) | ask a person to widen the key |
| `NotFoundError` | no such ID in this Business | check the ID |
| `ConflictError` | state forbids it (`conversation_window_closed`, `no_ready_sender`, …) | act on `code` |
| `LimitError` | a cap (`send_cap_reached`, `rate_limited`, resend spacing) | wait; never loop |
| `UpstreamError`, `UnavailableError`, `InternalError`, `ConnectionError`, `TimeoutError` | temporary (already retried) | retry later with the same idempotency key |
| `ConfigurationError` | bad client options | fix the code |

```ts
import { ApiError, LimitError } from "@nudgestack/node";

try {
  await nudge.verifications.resend(v.id);
} catch (err) {
  if (err instanceof LimitError && err.code === "verification_resend_too_soon") {
    // tell the customer to wait until v.next_resend_at
  } else if (err instanceof ApiError) {
    logger.error({ code: err.code, requestId: err.requestId }); // quote requestId to support
  }
  throw err;
}
```

- The SDK retries network errors, timeouts, 500/502/503/504, `idempotency_request_in_progress` and 429 with `Retry-After`; never other 4xx.
- Raw HTTP: retry only those, with backoff, reusing the `Idempotency-Key`. Same key + different body → `idempotency_key_reused`.
- `err.portalUrl`: the portal page where a person can fix the cause (no ready Sender, a missing language, a key's scopes).
