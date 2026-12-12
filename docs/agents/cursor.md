# Connect Cursor

Cursor connects with an agent key. (NudgeStack's sign-in for AI apps uses Client ID Metadata Documents; Cursor registers clients another way, which NudgeStack does not offer.)

1. Create an agent key on the Agent access page (https://app.nudgestack.co.in/agent-access). Give it only the scopes the work needs.
2. Put the key in an environment variable in your shell profile: `export NUDGESTACK_AGENT_KEY=ns_live_…`
3. Add NudgeStack to `.cursor/mcp.json` in the project (or `~/.cursor/mcp.json` for every project):

```json
{
  "mcpServers": {
    "nudgestack": {
      "url": "https://api.nudgestack.co.in/mcp",
      "headers": { "Authorization": "Bearer ${env:NUDGESTACK_AGENT_KEY}" }
    }
  }
}
```

4. Restart Cursor and check that NudgeStack's tools are listed in the MCP settings.

To stop it, revoke the key on the Agent access page.

Building an integration? Install the [Agent Skill](skill.md) or point Cursor at https://nudgestack.co.in/llms.txt.

See also: [MCP server](mcp.md) · [Scopes, caps and approvals](safety.md)
