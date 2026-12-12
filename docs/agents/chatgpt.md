# Connect ChatGPT

ChatGPT connects to remote MCP servers as plugins. Your ChatGPT plan or workspace settings decide whether you may add one.

## Add NudgeStack

1. Go to [chatgpt.com/plugins](https://chatgpt.com/plugins).
2. Click **+**, then **Add custom MCP server**.
3. Name: `NudgeStack`. Description: `WhatsApp verification codes, messages and chats for my business`.
4. Under **Connection** choose the public endpoint and enter `https://api.nudgestack.co.in/mcp`.
5. Choose **OAuth** for authentication, read the warning and select **I understand and want to continue**.
6. Select **Create as a plugin**, review the tools ChatGPT found, and install the plugin.
7. When ChatGPT asks you to sign in, NudgeStack opens: sign in, check the permissions and click **Connect**.

## Use it

Start a new chat, type `@`, pick NudgeStack and ask, for example "Which WhatsApp chats are unread?". If you ask for something the connection may not do yet, ChatGPT asks you to sign in again and NudgeStack offers the extra permission.

## Disconnect

On the NudgeStack Agent access page (https://app.nudgestack.co.in/agent-access), click **Disconnect** next to ChatGPT. It stops at once.

See also: [MCP server](mcp.md) · [Scopes, caps and approvals](safety.md)
