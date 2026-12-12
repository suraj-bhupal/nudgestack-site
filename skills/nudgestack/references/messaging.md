# Template messages and campaigns

WhatsApp lets a Business message a customer first, or after the 24-hour window, only with a template Meta approved.

## Templates

- `templates.list({ status: "ready" })`, `templates.get(id)`: name, category, languages, variables (the blanks).
- `templates.create({ name, category, languages })`: `category` is `utility` (updates the customer expects) or `marketing` (offers). Meta reviews it (minutes to a day); usable when `status` is `ready`. Subscribe to `template.status_changed` or poll.
- `templates.update`, `templates.unpause`, `templates.delete` (may return an approval request).

## One message

```ts
const m = await nudge.messages.send(
  {
    phone_number: "+919876543210",
    template_name: "order_shipped",
    language: "en", // needed only when the template has several languages
    variables: { order_id: "A-1001" }, // every variable of that language
  },
  { idempotencyKey: `shipped-${orderId}` },
);
// m.status: accepted / failed; later updates in the message.status_updated Event
```

- Give `template_id` or `template_name`; `phone_number` or `user_id`.
- Templates with media headers need `media` (public HTTPS link); copy-code buttons need `coupon_code`.
- Customers who tapped "Stop offers" get no marketing templates: `marketingPreferences.list()`; the send fails with its own code.
- `messages.list({ phone_number, status, template_id, campaign_id, created_after, created_before })`.

## Campaigns (bulk)

```ts
const dry = await nudge.campaigns.create({
  template_name: "diwali_offer",
  recipients: [{ phone_number: "+919876543210", variables: { name: "Asha" } }],
  dry_run: true, // checks everything, sends nothing
});
const c = await nudge.campaigns.create({ template_name: "diwali_offer", recipients, name: "Diwali 2026" });
if (isApprovalRequest(c)) {
  // waiting for a person in the portal: c.portal_url; follow with approvalRequests.get(c.id)
}
```

- 1–10,000 recipients per request; `campaigns.addRecipients(id, { recipients })` for more. `scheduled_at` starts later (≤ 30 days).
- `campaigns.pause` / `resume` / `cancel`; `campaigns.recipients(id)` shows each recipient's status.
- Campaigns pace sends under WhatsApp's per-number throughput and retry temporary refusals. Meta's messaging limit (customers a number may reach per day) still applies: check each recipient's status.
