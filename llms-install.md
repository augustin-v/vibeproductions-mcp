# Installing the VibeProductions MCP server

This is a remote MCP server with OAuth. There is nothing to build or run locally.

1. Add this server to the MCP settings:

```json
{
  "mcpServers": {
    "vibeproductions": {
      "type": "streamableHttp",
      "url": "https://vibeproductions.app/api/mcp"
    }
  }
}
```

2. The first call returns 401 with OAuth metadata. The client opens a browser window where the user signs in with Google or GitHub and clicks Allow (new accounts get free credits).

If the client does not support OAuth, ask the user for an API key (created at https://vibeproductions.app/app/mcp) and add `"headers": { "Authorization": "Bearer YOUR_API_KEY" }`. For stdio-only clients use `npx -y mcp-remote https://vibeproductions.app/api/mcp`.

3. Check it works by calling `get_account`, which returns the plan and credit balance.

Rendering video spends credits: confirm with the user before calling `render_episode` or `regenerate`.
