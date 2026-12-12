# Connect Claude

Use NudgeStack from Claude on the web, the desktop app and the mobile apps. You add NudgeStack once as a custom connector; the connection then works on every device signed in to your Claude account.

## Add the connector

1. In Claude, open **Customize > Connectors**.
2. Click **+ Add**, then **Add custom connector**.
3. Enter `https://api.nudgestack.co.in/mcp` and click **Continue**.
4. Keep the name (or type `NudgeStack`).
5. Under **Sign-in method** choose **OAuth**, then **Claude's OAuth client (CIMD)**.
6. Click **Add**, then **Connect**.
7. NudgeStack opens: sign in, check which permissions Claude gets (read-only is ticked unless Claude asked for more), and click **Connect**.

On Team and Enterprise plans an owner adds the connector first in **Organization settings > Connectors**; each member then clicks **Connect** and signs in to NudgeStack with their own account.

## Use it

In a chat, click **+** at the lower left, open **Connectors** and switch NudgeStack on. Then ask, for example:

- "Which WhatsApp chats are waiting for an answer?"
- "Send a verification code to +919876543210."
- "Prepare a campaign with the diwali_offer template for these numbers." (It waits for your approval in the portal.)

## Without OAuth

If your organisation prefers keys: create an agent key on the Agent access page (https://app.nudgestack.co.in/agent-access), choose **API key** as the sign-in method, paste the key and send it as the `Authorization` header with `Bearer`.

## Disconnect

On the NudgeStack Agent access page (https://app.nudgestack.co.in/agent-access), click **Disconnect** next to Claude. It stops at once. Removing the connector in Claude alone does not end NudgeStack's side.

See also: [MCP server](mcp.md) · [Scopes, caps and approvals](safety.md)
