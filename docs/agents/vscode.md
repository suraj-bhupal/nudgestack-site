# Connect VS Code

VS Code (GitHub Copilot agent mode) connects with an agent key; VS Code asks for it once and keeps it in its secret storage.

1. Create an agent key on the Agent access page (https://app.nudgestack.co.in/agent-access).
2. Add `.vscode/mcp.json` to the workspace:

```json
{
  "inputs": [
    { "type": "promptString", "id": "nudgestack-agent-key", "description": "NudgeStack agent key", "password": true }
  ],
  "servers": {
    "nudgestack": {
      "type": "http",
      "url": "https://api.nudgestack.co.in/mcp",
      "headers": { "Authorization": "Bearer ${input:nudgestack-agent-key}" }
    }
  }
}
```

3. Start the server from the file (or **MCP: List Servers**) and paste the key when asked.

To stop it, revoke the key on the Agent access page.

See also: [MCP server](mcp.md) · [Scopes, caps and approvals](safety.md)
