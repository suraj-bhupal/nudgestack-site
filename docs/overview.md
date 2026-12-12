# NudgeStack API overview

Verify your customers' phone numbers with WhatsApp one-time codes. Your backend asks NudgeStack to send a code; your customer types it into your app; your backend asks NudgeStack whether it is correct. NudgeStack generates, sends, expires and checks the code, and never shows it to you.

## How it works

1. **Connect a WhatsApp number** in the NudgeStack portal. It becomes a *Sender*. Codes can be sent once its `status` is `ready` (`GET /v1/senders`).
2. **Create a Verification**: `POST /v1/verifications` with the customer's `phone_number` (E.164, e.g. `+919876543210`). The code goes out on WhatsApp. The response tells you how delivery went in `delivery.status`.
3. **Check the code** your customer entered: `POST /v1/verifications/{verification_id}/check` with `code`. `result` is `approved` (done, single use) or `incorrect` (see `check_attempts_remaining`).
4. Optionally **resend** a fresh code: `POST /v1/verifications/{verification_id}/resend`, from `next_resend_at` while `sends_remaining` > 0.

A failed or undelivered WhatsApp message is reported in `delivery.status` and `delivery.error`, never as an HTTP error: the request itself succeeded.

## Webhooks (optional)

Instead of (or as well as) polling `GET` endpoints, register an HTTPS endpoint (`POST /v1/webhook-endpoints`) and NudgeStack POSTs a signed **Event** to it whenever something changes: a code approved, failed or expired, a delivery update from WhatsApp, a Sender needing action. `GET /v1/event-types` lists them; each payload is described in the `webhooks` section of this document.

- Requests are signed per the [Standard Webhooks](https://www.standardwebhooks.com/) spec (`webhook-id`, `webhook-timestamp`, `webhook-signature`, HMAC-SHA256 with the endpoint's `whsec_` secret). Verify the raw body before trusting it.
- Answer 2xx within 10 seconds. Anything else is retried for about a day; an endpoint failing for 3 days is disabled and your team is emailed.
- At-least-once and unordered: skip an Event `id` you already handled; order by `timestamp`.
- Phone numbers in Verification Events are masked (`phone_number_masked`); `GET /v1/verifications/{id}` returns the full number.
- `GET /v1/events` lists the last 30 days of Events; the delivery log (`GET /v1/webhook-deliveries`) shows every attempt and lets you retry one.

## Authentication

Send your API key on every request: `Authorization: Bearer <API key>`. Create keys in the NudgeStack portal; a key is shown once, belongs to one Business and never expires (revoke it in the portal). Keys look like `ns_live_` followed by 49 letters and digits; the last 6 are a checksum, so a mistyped key is rejected without a lookup. Use keys from your server only, never in a mobile app or web page.

## Base URL

All endpoints are under `/v1`. The production base URL is published at launch.

## Requests and responses

- JSON bodies. Times are UTC, RFC 3339 (`2026-12-01T10:00:00Z`). Phone numbers are E.164.
- IDs are opaque strings with a type prefix (`ver_`, `snd_`, `biz_`, `event_`, `whep_`, `whdl_`). Store them as strings.
- New response fields can appear at any time: ignore fields you do not know.

## Idempotency and retries

Every `POST` and `PATCH` accepts an `Idempotency-Key` header (a UUID is recommended). Repeating a request with the same key and the same body within 24 hours returns the first outcome instead of acting twice, so a retried create never sends a second code and a retried check never uses a second attempt.

- Same key, different request: `idempotency_key_reused`. Use a new key for a new request.
- First request still running: `idempotency_request_in_progress`. Retry shortly with the same key.
- Server errors (5xx) are not stored: retrying with the same key runs the request again safely.

Retry network errors and 5xx responses with backoff, reusing the key. Do not retry other 4xx responses: fix the request first. Codes of kind `limit` are caps (attempts, sends), not rate limits.

## Errors

Errors use RFC 9457 `application/problem+json`:

- `code`: stable, machine-readable. Match on it, never on `title` or `detail` text.
- `kind`: the class of error (`validation`, `authentication`, `authorization`, `not_found`, `conflict`, `limit`, `upstream`, `unavailable`, `internal`). Handle codes you do not know yet by `kind`.
- `request_id`: also in the `X-Request-Id` header of every response. Quote it when contacting support.
- `errors`: per-field problems on validation errors.

Each operation lists the codes it can return. The full catalogue explains every code and how to fix it.

## Pagination

List operations take `limit` and `cursor`. Pass the response's `next_cursor` as `cursor` to get the next page; it is empty on the last page.

## Versioning

The major version is in the path (`/v1`). Within `/v1`, changes are additive only: new endpoints, new optional fields, new response fields, new error codes. Removals and renames only come with a new major version, announced at least 6 months ahead.
