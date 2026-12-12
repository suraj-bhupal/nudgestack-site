# Conversation settings

NudgeStack API reference, generated from the OpenAPI document (https://nudgestack.co.in/api/openapi.yaml). Base URL `https://api.nudgestack.co.in`; send `Authorization: Bearer <API key>`. Basics (idempotency, errors, pagination): https://nudgestack.co.in/docs/overview.md. Every error code: https://nudgestack.co.in/docs/errors.md.

## Get conversation settings

`GET /v1/conversation-settings` · operation `getConversationSettings` · scope `conversations:read` · agent class R (read) · MCP tool `conversation_settings_get`

Returns how long your Business keeps conversation messages and files.

Error codes: `ambiguous_credentials`, `authentication_required`, `business_required`, `insufficient_scope`, `internal_error`, `invalid_api_key`, `invalid_authorization_header`, `origin_not_allowed`, `permission_denied`, `rate_limited`, `validation_failed`.

**Response 200**: [`ConversationSettingsView`](#conversationsettingsview).

## Update conversation settings

`PATCH /v1/conversation-settings` · operation `updateConversationSettings` · scope `conversations:write` · agent class W (write) · MCP tool `conversation_settings_update`

Sets how long conversation messages and files are kept: 30, 90, 180 or 365 days. Shortening it deletes older messages within minutes; lengthening it cannot bring deleted ones back.

Error codes: `ambiguous_credentials`, `authentication_required`, `business_required`, `idempotency_key_invalid`, `idempotency_key_reused`, `idempotency_request_in_progress`, `insufficient_scope`, `internal_error`, `invalid_api_key`, `invalid_authorization_header`, `malformed_request`, `origin_not_allowed`, `permission_denied`, `rate_limited`, `validation_failed`.

**Request body** (JSON)

| Field | Type | Required | Description |
|---|---|---|---|
| `retention_days` | integer (int32) | yes | Days to keep conversation messages and files (at most one year). (One of `30`, `90`, `180`, `365`) |

Minimal example (required fields only):

```json
{
  "retention_days": 90
}
```

**Response 200**: [`ConversationSettingsView`](#conversationsettingsview).

## Objects

### ConversationSettingsView

| Field | Type | Required | Description |
|---|---|---|---|
| `is_default` | boolean | yes | True while NudgeStack's default applies (never changed). |
| `retention_days` | integer (int32) | yes | Days conversation messages and files are kept; older ones are deleted automatically. (One of `30`, `90`, `180`, `365`) |
| `updated_at` | string (date-time) or null | yes | Last change (RFC 3339, UTC); null while the default applies. |

