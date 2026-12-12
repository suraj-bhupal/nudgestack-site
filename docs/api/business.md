# Business

NudgeStack API reference, generated from the OpenAPI document (https://nudgestack.co.in/api/openapi.yaml). Base URL `https://api.nudgestack.co.in`; send `Authorization: Bearer <API key>`. Basics (idempotency, errors, pagination): https://nudgestack.co.in/docs/overview.md. Every error code: https://nudgestack.co.in/docs/errors.md.

## Get your Business

`GET /v1/business` · operation `getBusiness` · scope `business:read` · agent class R (read) · MCP tool `business_get`

Returns the Business of the caller (session user or API key).

Error codes: `ambiguous_credentials`, `authentication_required`, `business_required`, `insufficient_scope`, `internal_error`, `invalid_api_key`, `invalid_authorization_header`, `origin_not_allowed`, `permission_denied`, `rate_limited`, `validation_failed`.

**Response 200**: [`BusinessView`](#businessview).

## Objects

### BusinessView

| Field | Type | Required | Description |
|---|---|---|---|
| `country` | string | yes | ISO 3166-1 alpha-2 country of the Business. |
| `created_at` | string (date-time) | yes | Creation time (UTC, RFC 3339). |
| `data_region` | string | yes | Region where the Business's data is stored. (One of `in`) |
| `id` | string | yes | Business ID. |
| `name` | string | yes | Display name. (min length 1; max length 100) |

