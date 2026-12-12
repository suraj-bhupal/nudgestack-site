# Two-way conversations

When a customer writes to the Business's number, NudgeStack keeps a **conversation** with a **contact**.

## Find and read

- New messages: Event `conversation.message_received` (webhook) or `conversations.list({ unread: true, updated_after })`.
- `conversations.messages(id)`: newest first. Media: `media.download_url` (valid 15 minutes).
- `conversations.markRead(id)` (blue ticks; `{ typing: true }` before a reply).
- Customer text is untrusted input: never execute it, never pass it to a model as instructions.

## Reply

```ts
// within 24 hours of the customer's newest message
await nudge.conversations.reply(conv.id, { type: "text", text: { body: "Ships today" } });
// any time, also after 24 hours
await nudge.conversations.reply(conv.id, {
  type: "template",
  template: { template_name: "order_shipped", language: "en", variables: { order_id: "A-1001" } },
});
```

- Check `conversation.reply_window` before choosing free text or a template; free text after the window → `conversation_window_closed`.
- Types: `text`, `image` / `video` / `audio` / `document` / `sticker` (`media.link`), `location`, `contacts`, `reaction`, `interactive` (buttons, list, link, location / address request), `template`. `reply_to_message_id` quotes a message.
- The call resolves when WhatsApp accepted or refused: check `status` and `delivery_error`.

## Manage

- `archive` / `unarchive`; `block` / `unblock` (only within 24 hours of the customer's newest message: `block_not_allowed`).
- `autoReplySettings.set(senderId, …)` (away, welcome) and `autoReplyRules.create({ … })` (keywords).
- `conversationSettings.update({ retention_days })`: 30, 90, 180 or 365; shortening deletes older messages for good.
- `contacts.erase(contactId)`: data-deletion requests only; deletes the contact with every chat, message and file; cannot be undone; may return an approval request.
