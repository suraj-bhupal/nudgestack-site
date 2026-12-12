# Usernames

NudgeStack API reference, generated from the OpenAPI document (https://nudgestack.co.in/api/openapi.yaml). Base URL `https://api.nudgestack.co.in`; send `Authorization: Bearer <API key>`. Basics (idempotency, errors, pagination): https://nudgestack.co.in/docs/overview.md. Every error code: https://nudgestack.co.in/docs/errors.md.

## Get the Sender's username

`GET /v1/senders/{sender_id}/username` · operation `getSenderUsername` · scope `full` · agent class R (read)

Reads the WhatsApp username of the Sender's number live from WhatsApp. A WhatsApp username lets customers find your business by searching its exact name in WhatsApp, without saving your number (your number stays visible on your profile). WhatsApp is turning usernames on country by country: until it reaches your customers' country, an accepted username is reserved (yours, not yet shown). Each number has one username; WhatsApp allows 2 changes in any 14 days (10 while reserved).

Error codes: `ambiguous_credentials`, `authentication_required`, `business_required`, `insufficient_scope`, `internal_error`, `invalid_api_key`, `invalid_authorization_header`, `origin_not_allowed`, `permission_denied`, `rate_limited`, `sender_not_found`, `username_channel_access_denied`, `username_channel_error`, `username_sender_unavailable`, `validation_failed`.

**Parameters**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `sender_id` | path | string | yes | Sender ID. (max length 64) |

**Response 200**: [`UsernameView`](#usernameview).

## Set the Sender's username

`PUT /v1/senders/{sender_id}/username` · operation `setSenderUsername` · scope `full` · agent class W (write)

Claims or changes the WhatsApp username of the Sender's number. Asking for the username it already has changes nothing. The answer's status is reserved until usernames launch in your customers' country, then approved (sender.username_changed). Usernames from getSenderUsernameSuggestions are the easiest to get. A WhatsApp username lets customers find your business by searching its exact name in WhatsApp, without saving your number (your number stays visible on your profile). WhatsApp is turning usernames on country by country: until it reaches your customers' country, an accepted username is reserved (yours, not yet shown). Each number has one username; WhatsApp allows 2 changes in any 14 days (10 while reserved).

Error codes: `ambiguous_credentials`, `authentication_required`, `business_required`, `insufficient_scope`, `internal_error`, `invalid_api_key`, `invalid_authorization_header`, `origin_not_allowed`, `permission_denied`, `rate_limited`, `sender_not_found`, `username_change_limit_reached`, `username_channel_access_denied`, `username_channel_error`, `username_channel_rejected`, `username_link_required`, `username_managed_in_business_app`, `username_not_available`, `username_not_eligible`, `username_on_other_number`, `username_other_reserved`, `username_sender_unavailable`, `validation_failed`.

**Parameters**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `sender_id` | path | string | yes | Sender ID. (max length 64) |

**Request body** (JSON)

| Field | Type | Required | Description |
|---|---|---|---|
| `transfer` | boolean | no | Move the username from another WhatsApp number in your Meta business portfolio to this Sender (that number loses it). Needed after username_on_other_number. |
| `username` | string | yes | The username: 3-35 English letters, digits, periods and underscores, with at least one letter; no period at the start or end or two in a row; not starting with www. or ending in a domain (.com, .net, …). Case is ignored when WhatsApp compares usernames; periods and underscores are not. (min length 3; max length 35) |

Minimal example (required fields only):

```json
{
  "username": "chaipoint"
}
```

**Response 200**: [`UsernameView`](#usernameview).

## Delete the Sender's username

`DELETE /v1/senders/{sender_id}/username` · operation `deleteSenderUsername` · scope `full` · agent class W (write)

Removes the WhatsApp username from the Sender's number; customers can no longer find it by that name. Deleting does not reset WhatsApp's change limit. A number without a username is returned unchanged.

Error codes: `ambiguous_credentials`, `authentication_required`, `business_required`, `insufficient_scope`, `internal_error`, `invalid_api_key`, `invalid_authorization_header`, `origin_not_allowed`, `permission_denied`, `rate_limited`, `sender_not_found`, `username_channel_access_denied`, `username_channel_error`, `username_channel_rejected`, `username_managed_in_business_app`, `username_sender_unavailable`, `validation_failed`.

**Parameters**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `sender_id` | path | string | yes | Sender ID. (max length 64) |

**Response 200**: [`UsernameView`](#usernameview).

## List usernames reserved for you

`GET /v1/senders/{sender_id}/username-suggestions` · operation `getSenderUsernameSuggestions` · scope `full` · agent class R (read)

Lists usernames WhatsApp holds for your business (for example your brand name, held for its owner), read live. Claim one with setSenderUsername.

Error codes: `ambiguous_credentials`, `authentication_required`, `business_required`, `insufficient_scope`, `internal_error`, `invalid_api_key`, `invalid_authorization_header`, `origin_not_allowed`, `permission_denied`, `rate_limited`, `sender_not_found`, `username_channel_access_denied`, `username_channel_error`, `username_sender_unavailable`, `validation_failed`.

**Parameters**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `sender_id` | path | string | yes | Sender ID. (max length 64) |

**Response 200**: [`UsernameSuggestionsView`](#usernamesuggestionsview).

## Objects

### UsernameView

| Field | Type | Required | Description |
|---|---|---|---|
| `changed_at` | string (date-time) | yes | When the username or its status last changed, as far as NudgeStack knows (UTC). |
| `checked_at` | string (date-time) | yes | When NudgeStack last confirmed this with WhatsApp (UTC). |
| `revoked_at` | string (date-time) or null | yes | When WhatsApp last took a username back from this number (removed it, or replaced it with a generated one); null otherwise. Cleared when you set a new one. |
| `sender_id` | string | yes | Sender (WhatsApp number) the username belongs to. |
| `status` | string | yes | none: no username. reserved: WhatsApp accepted it for this number but does not show it yet (usernames have not launched in the country); it turns approved by itself. approved: customers can find you by searching it. Extensible: treat unknown values as not visible. (One of `none`, `reserved`, `approved`) |
| `username` | string or null | yes | The username; null when the number has none. |

### UsernameSuggestionsView

| Field | Type | Required | Description |
|---|---|---|---|
| `data` | array of string | yes | Usernames WhatsApp reserved for your business (for example your brand name); they have a higher chance of approval. Empty when there are none. |
| `sender_id` | string | yes | Sender asked about. |

