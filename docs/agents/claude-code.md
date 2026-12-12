# Connect Claude Code

## Add the server

```bash
claude mcp add --transport http nudgestack https://api.nudgestack.co.in/mcp
```

Then, in Claude Code, run `/mcp`, choose `nudgestack` and sign in: NudgeStack opens in your browser, you check the permissions and click **Connect**.

Add `--scope user` to use it in every project, or `--scope project` to share the setup with your team through `.mcp.json` (each person still signs in).

## With an agent key instead

For scripts and CI, or if `/mcp` cannot sign in: create an agent key on the Agent access page (https://app.nudgestack.co.in/agent-access), put it in an environment variable (`NUDGESTACK_AGENT_KEY`), and add the server with the header:

```bash
claude mcp add --transport http nudgestack https://api.nudgestack.co.in/mcp \
  --header "Authorization: Bearer ${NUDGESTACK_AGENT_KEY}"
```

Or in a project's `.mcp.json`, so the key never sits in the repository:

```json
{
  "mcpServers": {
    "nudgestack": {
      "type": "http",
      "url": "https://api.nudgestack.co.in/mcp",
      "headers": { "Authorization": "Bearer ${NUDGESTACK_AGENT_KEY}" }
    }
  }
}
```

## Building an integration

Install the [Agent Skill](skill.md) so Claude Code writes NudgeStack code the right way (server-side keys, idempotency, webhook signatures, error codes).

See also: [MCP server](mcp.md) · [Scopes, caps and approvals](safety.md)
