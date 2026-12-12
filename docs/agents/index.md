# Use NudgeStack with AI

AI can work with NudgeStack in three ways. All of them go through the same API as your own software, under the same rules: permissions (scopes), daily send caps, and a person's approval for bulk or permanent actions.

## 1. Connect an AI app

A member of your team connects NudgeStack to an AI app they already use. The AI can then find chats waiting for an answer, reply to customers, send verification codes and template messages, and prepare campaigns for you to approve. It uses the hosted MCP server at `https://api.nudgestack.co.in/mcp`.

- Setup: [Claude](claude.md) · [ChatGPT](chatgpt.md) · [Claude Code](claude-code.md) · [Cursor](cursor.md) · [VS Code](vscode.md)
- How it works: [MCP server](mcp.md)
- What an AI may do: [Scopes, caps and approvals](safety.md)

## 2. Your own AI agent

Your developers build an agent (a support bot, an operations assistant) that calls the MCP server or the REST API with an **agent key**. Create one on the Agent access page of the portal (https://app.nudgestack.co.in/agent-access). An agent key starts read-only, has caps (100 sends a day, 60 requests a minute unless you change them) and, by default, holds bulk or permanent actions until a person approves them.

## 3. Coding agents that build your integration

Point a coding agent (Claude Code, Cursor, Copilot, Codex) at https://nudgestack.co.in/llms.txt, or install the [Agent Skill](skill.md): it teaches the agent how to integrate NudgeStack correctly (server-side keys, idempotency, the 24-hour reply window, webhook signatures, error codes).

## What stays with people

Only people signed in to the portal can connect WhatsApp numbers, invite team members, create keys, connect or disconnect AI apps, approve requests and change Business settings. An AI can never approve its own requests or widen its own access.

## Your data

Results of the tools go to the AI provider you chose. Your Business decides which provider and what it may see: connect only AI apps whose terms you accept, and give them only the permissions a task needs. See the [Privacy Policy](https://nudgestack.co.in/privacy.html).
