# Marketing preferences

NudgeStack API reference, generated from the OpenAPI document (https://nudgestack.co.in/api/openapi.yaml). Base URL `https://api.nudgestack.co.in`; send `Authorization: Bearer <API key>`. Basics (idempotency, errors, pagination): https://nudgestack.co.in/docs/overview.md. Every error code: https://nudgestack.co.in/docs/errors.md.

## List marketing preferences

`GET /v1/marketing-preferences` · operation `listMarketingPreferences` · scope `messages:read` · agent class R (read) · MCP tool `marketing_preference_list`

Lists End customers who stopped (or resumed) marketing messages from your Business, newest first: in WhatsApp ("Stop offers") or by sending a stop / start word such as STOP or START in the chat. A customer is named by phone number, WhatsApp user ID, or both. NudgeStack refuses marketing sends to stopped customers; use this list to update your own. Poll with `updated_after`, or subscribe to `marketing_preference.updated`. A customer who never chose has no entry.

Error codes: `ambiguous_credentials`, `authentication_required`, `business_required`, `insufficient_scope`, `internal_error`, `invalid_api_key`, `invalid_authorization_header`, `invalid_cursor`, `origin_not_allowed`, `permission_denied`, `rate_limited`, `validation_failed`.

**Parameters**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `limit` | query | integer (int64) | no | Maximum number of items to return. (min 1; max 100) |
| `cursor` | query | string | no | Opaque cursor from a previous response's next_cursor; omit for the first page. (max length 64) |
| `phone_number` | query | string | no | Only this End customer's preference (E.164). |
| `user_id` | query | string | no | Only this End customer's preference, by WhatsApp user ID. (max length 160) |
| `status` | query | string | no | Only preferences with this status. (One of `stopped`, `resumed`) |
| `updated_after` | query | string (date-time) | no | Only preferences changed after this time (RFC 3339): poll with the newest updated_at you saw. |

**Response 200**: a page of [`PreferenceView`](#preferenceview) in `data`; pass `next_cursor` as `cursor` for the next page (empty on the last page).

## Objects

### PreferenceView

| Field | Type | Required | Description |
|---|---|---|---|
| `changed_at` | string (date-time) | yes | When the customer chose (UTC). |
| `channel` | string | yes | Channel the choice applies to. (One of `whatsapp`) |
| `created_at` | string (date-time) | yes | First record for this customer (UTC). |
| `phone_number` | string or null | yes | End customer's phone number, E.164 (full: you need it to update your own lists). Null for a customer known only by username (see user_id). |
| `source` | string | yes | customer: the customer chose in WhatsApp ("Stop offers", or a stop / start word such as STOP or START sent in the chat). send_refused: Meta refused a marketing message because the customer had stopped offers. (One of `customer`, `send_refused`) |
| `status` | string | yes | stopped: the customer stopped offers; NudgeStack refuses marketing messages to them (utility messages still go). resumed: the customer chose to receive offers again. (One of `stopped`, `resumed`) |
| `updated_at` | string (date-time) | yes | Last change (UTC): poll with the newest updated_at you saw. |
| `user_id` | string | no | End customer's WhatsApp user ID; present when known. Template sends by user_id are checked against it. |

