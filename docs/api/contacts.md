# Contacts

NudgeStack API reference, generated from the OpenAPI document (https://nudgestack.co.in/api/openapi.yaml). Base URL `https://api.nudgestack.co.in`; send `Authorization: Bearer <API key>`. Basics (idempotency, errors, pagination): https://nudgestack.co.in/docs/overview.md. Every error code: https://nudgestack.co.in/docs/errors.md.

## List contacts

`GET /v1/contacts` · operation `listContacts` · scope `contacts:read` · agent class R (read) · MCP tool `contact_list`

Lists End customers who messaged your Business, newest first, with cursor pagination. Find a customer by phone number or by part of their name; poll with `updated_after` to fetch only changes.

Error codes: `ambiguous_credentials`, `authentication_required`, `business_required`, `insufficient_scope`, `internal_error`, `invalid_api_key`, `invalid_authorization_header`, `invalid_cursor`, `origin_not_allowed`, `permission_denied`, `rate_limited`, `validation_failed`.

**Parameters**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `limit` | query | integer (int64) | no | Maximum number of items to return. (min 1; max 100) |
| `cursor` | query | string | no | Opaque cursor from a previous response's next_cursor; omit for the first page. (max length 64) |
| `phone_number` | query | string | no | Only the contact with this phone number (E.164). |
| `search` | query | string | no | Only contacts whose profile name or username contains this text (case-insensitive). (min length 1; max length 64) |
| `updated_after` | query | string (date-time) | no | Only contacts changed after this time (RFC 3339): poll with the newest updated_at you saw. |

**Response 200**: a page of [`ContactView`](#contactview) in `data`; pass `next_cursor` as `cursor` for the next page (empty on the last page).

## Get a contact

`GET /v1/contacts/{contact_id}` · operation `getContact` · scope `contacts:read` · agent class R (read) · MCP tool `contact_get`

Returns an End customer who messaged your Business. Contacts are created automatically from customer messages and deleted with their last message (retention period) or on erasure.

Error codes: `ambiguous_credentials`, `authentication_required`, `business_required`, `contact_not_found`, `insufficient_scope`, `internal_error`, `invalid_api_key`, `invalid_authorization_header`, `origin_not_allowed`, `permission_denied`, `rate_limited`, `validation_failed`.

**Parameters**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `contact_id` | path | string | yes | Contact ID. (max length 64) |

**Response 200**: [`ContactView`](#contactview).

## Erase a contact

`POST /v1/contacts/{contact_id}/erase` · operation `eraseContact` · scope `contacts:erase` · agent class A (write; may wait for a person's approval) · MCP tool `contact_erase`

Deletes the End customer's contact with all their conversations, messages and files, and the conversation Events about them (for a deletion request under data-protection law). Cannot be undone. A new message from the customer starts a new contact. Template messages you sent them follow their own retention.

Error codes: `ambiguous_credentials`, `approval_request_limit_reached`, `authentication_required`, `business_required`, `contact_not_found`, `idempotency_key_invalid`, `idempotency_key_reused`, `idempotency_request_in_progress`, `insufficient_scope`, `internal_error`, `invalid_api_key`, `invalid_authorization_header`, `malformed_request`, `origin_not_allowed`, `permission_denied`, `rate_limited`, `validation_failed`.

**Parameters**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `contact_id` | path | string | yes | Contact ID. (max length 64) |

**Response 200**: [`ContactErasureView`](#contacterasureview).

**Response 202**: [`ApprovalRequestView`](#approvalrequestview).

## List WhatsApp Business app contacts

`GET /v1/senders/{sender_id}/phone-app-contacts` · operation `listPhoneAppContacts` · scope `contacts:read` · agent class R (read) · MCP tool `phone_app_contact_list`

Lists contacts imported from this Sender's WhatsApp Business app, including contacts with no conversation. An entry expires under your conversation retention setting, measured from the latest app contact update.

Error codes: `ambiguous_credentials`, `authentication_required`, `business_required`, `insufficient_scope`, `internal_error`, `invalid_api_key`, `invalid_authorization_header`, `invalid_cursor`, `origin_not_allowed`, `permission_denied`, `rate_limited`, `sender_not_found`, `validation_failed`.

**Parameters**

| Name | In | Type | Required | Description |
|---|---|---|---|---|
| `sender_id` | path | string | yes | Sender ID. |
| `limit` | query | integer (int64) | no | Maximum number of items to return. (min 1; max 100) |
| `cursor` | query | string | no | Opaque cursor from a previous response's next_cursor; omit for the first page. (max length 64) |

**Response 200**: a page of [`PhoneAppContactView`](#phoneappcontactview) in `data`; pass `next_cursor` as `cursor` for the next page (empty on the last page).

## Objects

### ContactView

| Field | Type | Required | Description |
|---|---|---|---|
| `channel` | string | yes | Channel the customer wrote on. (One of `whatsapp`) |
| `created_at` | string (date-time) | yes | Creation time (UTC). |
| `first_arrival` | ArrivalSummaryView or null | yes | Customer's first source still kept (any Sender): the ad, post or link that first brought them. Null when no source is known (they wrote directly) or it passed the retention period. |
| `first_arrival.ad` | Referral or null | yes | The ad or post as WhatsApp reported it (ad, post, other); null for your own links. |
| `first_arrival.ad.body` | string | no | Ad text. (max length 1024) |
| `first_arrival.ad.click_id` | string | no | Click ID for conversion reporting (WhatsApp ctwa_clid). (max length 1024) |
| `first_arrival.ad.headline` | string | no | Ad headline. (max length 1024) |
| `first_arrival.ad.image_url` | string | no | Ad image link. (max length 1024) |
| `first_arrival.ad.media_type` | string | no | image or video. (max length 1024) |
| `first_arrival.ad.ref` | string | no | Your own reference parameter on the ad. (max length 1024) |
| `first_arrival.ad.source_id` | string | no | ID of the ad or post. (max length 1024) |
| `first_arrival.ad.source_type` | string | no | ad or post. (max length 1024) |
| `first_arrival.ad.source_url` | string | no | Link of the ad or post. (max length 1024) |
| `first_arrival.ad.thumbnail_url` | string | no | Ad video thumbnail link. (max length 1024) |
| `first_arrival.ad.video_url` | string | no | Ad video link. (max length 1024) |
| `first_arrival.conversation_id` | string | yes | Conversation the customer arrived in. |
| `first_arrival.id` | string | yes | Arrival ID. |
| `first_arrival.link_id` | string or null | yes | Chat link (QR code or short link) the customer came through, for source_type link; null otherwise. |
| `first_arrival.occurred_at` | string (date-time) | yes | When the customer arrived: their message's send time (UTC). |
| `first_arrival.sender_id` | string | yes | Sender (your number) the customer reached. |
| `first_arrival.signup_link_id` | string or null | yes | Signup link (opt-in link) the customer joined through, for source_type signup_link; null otherwise, and for a link made outside NudgeStack. |
| `first_arrival.source_type` | string | yes | What brought the customer: ad (Click-to-WhatsApp ad), post (Facebook or Instagram post), link (your QR code or short link), signup_link (your opt-in link), other (a referral WhatsApp named differently). New values may be added: treat unknown ones as other. (One of `ad`, `post`, `link`, `signup_link`, `other`) |
| `first_message_at` | string (date-time) | yes | Customer's first message still kept (UTC). |
| `id` | string | yes | Contact ID. |
| `last_message_at` | string (date-time) | yes | Customer's newest message (UTC). |
| `latest_arrival` | ArrivalSummaryView or null | yes | Customer's newest source (any Sender); the same as first_arrival when they arrived once. Null when no source is known. |
| `latest_arrival.ad` | Referral or null | yes | The ad or post as WhatsApp reported it (ad, post, other); null for your own links. |
| `latest_arrival.ad.body` | string | no | Ad text. (max length 1024) |
| `latest_arrival.ad.click_id` | string | no | Click ID for conversion reporting (WhatsApp ctwa_clid). (max length 1024) |
| `latest_arrival.ad.headline` | string | no | Ad headline. (max length 1024) |
| `latest_arrival.ad.image_url` | string | no | Ad image link. (max length 1024) |
| `latest_arrival.ad.media_type` | string | no | image or video. (max length 1024) |
| `latest_arrival.ad.ref` | string | no | Your own reference parameter on the ad. (max length 1024) |
| `latest_arrival.ad.source_id` | string | no | ID of the ad or post. (max length 1024) |
| `latest_arrival.ad.source_type` | string | no | ad or post. (max length 1024) |
| `latest_arrival.ad.source_url` | string | no | Link of the ad or post. (max length 1024) |
| `latest_arrival.ad.thumbnail_url` | string | no | Ad video thumbnail link. (max length 1024) |
| `latest_arrival.ad.video_url` | string | no | Ad video link. (max length 1024) |
| `latest_arrival.conversation_id` | string | yes | Conversation the customer arrived in. |
| `latest_arrival.id` | string | yes | Arrival ID. |
| `latest_arrival.link_id` | string or null | yes | Chat link (QR code or short link) the customer came through, for source_type link; null otherwise. |
| `latest_arrival.occurred_at` | string (date-time) | yes | When the customer arrived: their message's send time (UTC). |
| `latest_arrival.sender_id` | string | yes | Sender (your number) the customer reached. |
| `latest_arrival.signup_link_id` | string or null | yes | Signup link (opt-in link) the customer joined through, for source_type signup_link; null otherwise, and for a link made outside NudgeStack. |
| `latest_arrival.source_type` | string | yes | What brought the customer: ad (Click-to-WhatsApp ad), post (Facebook or Instagram post), link (your QR code or short link), signup_link (your opt-in link), other (a referral WhatsApp named differently). New values may be added: treat unknown ones as other. (One of `ad`, `post`, `link`, `signup_link`, `other`) |
| `phone_number` | string or null | yes | Customer's phone number, E.164; null when the channel has not shared it (WhatsApp customers using a username). |
| `profile_name` | string or null | yes | Name the customer set in the app (their choice, not verified). |
| `updated_at` | string (date-time) | yes | Last change (UTC): poll with the newest updated_at you saw. |
| `user_id` | string or null | yes | Customer's user ID on the channel (WhatsApp business-scoped user ID); stays the same when they hide their number behind a username. |
| `username` | string or null | yes | Customer's username on the channel, if they set one. |

### ContactErasureView

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | string | yes | The erased contact's ID (no longer found). |
| `messages_deleted` | integer (int64) | yes | Conversation messages deleted with it. |

### ApprovalRequestView

| Field | Type | Required | Description |
|---|---|---|---|
| `created_at` | string (date-time) | yes | When it was asked (UTC). |
| `decided_at` | string (date-time) or null | yes | When a person approved or rejected it; null otherwise. |
| `decided_by_membership_id` | string or null | yes | Member who decided; null otherwise. |
| `error` | ApprovalErrorView or null | yes | Why it failed; null unless status is failed. |
| `error.code` | string | yes | Stable error code, as the operation itself would return it (see the error catalogue), or approval_execution_gave_up. |
| `error.detail` | string | yes | What went wrong. |
| `expires_at` | string (date-time) | yes | A pending request expires at this time (UTC) unless decided. |
| `finished_at` | string (date-time) or null | yes | When it reached a final status; null while pending or approved. |
| `id` | string | yes | Approval request ID. |
| `note` | string or null | yes | The decider's note, e.g. why it was rejected; null when none. |
| `operation_id` | string | yes | The operation that waits. (One of `deleteTemplate`, `createCampaign`, `addCampaignRecipients`, `resumeCampaign`, `eraseContact`) |
| `portal_url` | string (uri) | yes | Portal page where a person approves or rejects it. Hand it to a person; an API key can never approve. |
| `preview` | object | yes | Details for the approver, counted when the request was made. Everything is checked again when it runs. |
| `preview.campaign_id` | string or null | yes | Campaign involved (cmp_ ID). |
| `preview.campaign_name` | string or null | yes | Its label. |
| `preview.contact_id` | string or null | yes | Contact involved (ctc_ ID). |
| `preview.contact_phone_masked` | string or null | yes | The contact's number with the middle digits hidden. |
| `preview.invalid_count` | integer (int64) or null | yes | Rows refused by the checks (bad numbers, duplicates): never stored. (min 0) |
| `preview.language` | string or null | yes | Template language the action uses. |
| `preview.recipient_count` | integer (int64) or null | yes | End customers who would be messaged (checks passed, offers not stopped), as counted when the request was made. (min 0) |
| `preview.scheduled_at` | string (date-time) or null | yes | Campaign start; null = as soon as approved. |
| `preview.sender_id` | string or null | yes | Sender that would send (snd_ ID). |
| `preview.skipped_count` | integer (int64) or null | yes | Customers who stopped offers: stored as skipped, not messaged. (min 0) |
| `preview.template_id` | string or null | yes | Template involved (tpl_ ID). |
| `preview.template_name` | string or null | yes | Its name. |
| `requested_by` | object | yes | Who asked. |
| `requested_by.api_key_id` | string or null | yes | API key that made the request; it runs as this key once approved. Null for an AI app connection. |
| `requested_by.name` | string | yes | The key's label, or the connected app's name. |
| `requested_by.oauth_grant_id` | string or null | yes | AI app connection that made the request; it runs as this connection once approved. Null for an API key. |
| `requested_by.type` | string | yes | Credential type: api_key, or oauth_grant (an AI app a member connected over OAuth). (One of `api_key`, `oauth_grant`) |
| `requested_by.via` | string | yes | How it asked: rest (the HTTP API or SDK) or mcp (an AI app through the MCP server). (One of `rest`, `mcp`) |
| `result` | ApprovalResultView or null | yes | Outcome of the run; null until it ran. |
| `result.http_status` | integer (int64) | yes | HTTP status the operation answered. (min 200; max 599) |
| `result.resource_id` | string or null | yes | ID of the resource the operation created or changed (template, campaign, contact); null when it names none. Read it with its own GET operation. |
| `status` | string | yes | pending: waits for a person. approved: approved, running or retried after a temporary failure. rejected / expired: never ran. executed: ran successfully (see result). failed: ran and was refused, or gave up (see error). Final: rejected, expired, executed, failed. (One of `pending`, `approved`, `rejected`, `expired`, `executed`, `failed`) |
| `summary` | string | yes | One sentence saying what will happen and to how many customers. |
| `updated_at` | string (date-time) | yes | Last change (UTC). |

### PhoneAppContactView

| Field | Type | Required | Description |
|---|---|---|---|
| `changed_at` | string (date-time) | yes | Last address-book update reported by WhatsApp (UTC). |
| `contact_id` | string | yes | Contact ID. Use it with eraseContact to remove chat history and all phone address-book entries for this customer. |
| `first_name` | string or null | yes | First name saved by the Business in its phone address book. |
| `full_name` | string or null | yes | Full name saved by the Business in its phone address book. |
| `phone_number` | string or null | yes | E.164 phone number when WhatsApp shares it. |
| `user_id` | string or null | yes | WhatsApp business-scoped user ID. |
| `username` | string or null | yes | WhatsApp username when known. |

