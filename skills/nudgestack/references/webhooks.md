# Webhooks

NudgeStack POSTs a signed Event to an HTTPS endpoint when something changes. Polling (`events.list`, `get` calls) works too; webhooks are optional.

## Set up once

```ts
const endpoint = await nudge.webhookEndpoints.create({
  url: "https://api.example.com/nudgestack/webhooks",
  enabled_events: ["verification.approved", "message.status_updated", "conversation.message_received"],
});
// endpoint.secret (whsec_…) is shown only here: put it in the secret store
await nudge.webhookEndpoints.sendTest(endpoint.id);
```

## Receive

```ts
import express from "express";
import { verifyWebhook } from "@nudgestack/node";

app.post("/nudgestack/webhooks", express.raw({ type: "application/json" }), (req, res) => {
  let event;
  try {
    event = verifyWebhook(req.body, req.headers, process.env.NUDGESTACK_WEBHOOK_SECRET!);
  } catch {
    return res.sendStatus(400);
  }
  res.sendStatus(204); // answer within 10 seconds, then process (e.g. enqueue)
  // switch (event.type) { … }
});
```

- Verify the **raw** body: a JSON body parser before `verifyWebhook` breaks the signature.
- At-least-once and unordered: skip an `event.id` already handled; order by `event.timestamp`.
- Failed deliveries retry for about a day; an endpoint failing for 3 days is disabled and the team is emailed. `events.list` catches up after downtime.
- Standard Webhooks signatures (`webhook-id`, `webhook-timestamp`, `webhook-signature`): any Standard Webhooks library verifies them outside Node.
- Phone numbers in Verification Events are masked; `verifications.get` returns the full number.
- `webhookEndpoints.rotateSecret(id)`: the old secret keeps signing for 24 hours.
