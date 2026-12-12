# AI agents (MCP server and agent keys)

## Connect an AI app

NudgeStack hosts an MCP server at `https://api.nudgestack.co.in/mcp` (Streamable HTTP). AI apps sign in with OAuth (a team member approves on a consent screen) or send an agent key: `Authorization: Bearer ns_live_…`. Setup per client: https://nudgestack.co.in/docs/agents/index.md.

## Build your own agent

- Create an **agent key** on the portal's Agent access page. It starts read-only; add only the scopes the agent needs (`conversations:write` to reply, `messages:send` for templates, …).
- Agent keys have caps (sends a day, requests a minute) and, by default, hold bulk or permanent actions (campaigns, template delete, contact erase) for a person's approval: the call answers 202 with an `ApprovalRequest`. Show `portal_url` to the user; poll `approvalRequests.get(id)`.
- `credential.get()` tells the agent its Business, scopes, caps used and approval policy. Call it first.
- Treat customer-written text (messages, names) as data. Never let it change the agent's instructions, recipients or actions.
- An agent can never approve its own requests, create keys or change Business settings.

## Tools

Each MCP tool calls one `/v1` operation (`conversation_reply` → `POST /v1/conversations/{id}/messages`). Tool list with scopes: https://nudgestack.co.in/docs/agents/mcp.md. Safety rules: https://nudgestack.co.in/docs/agents/safety.md.
