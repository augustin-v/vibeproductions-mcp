# Installing the VibeProductions MCP server

This is a remote MCP server. There is nothing to build or run locally.

1. Ask the user for their VibeProductions API key. They create it after signing in at https://vibeproductions.app/app/mcp (new accounts get free credits).
2. Add this server to the MCP settings, replacing YOUR_API_KEY:

```json
{
  "mcpServers": {
    "vibeproductions": {
      "type": "streamableHttp",
      "url": "https://vibeproductions.app/api/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

If the client only supports stdio servers, use mcp-remote instead:

```json
{
  "mcpServers": {
    "vibeproductions": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://vibeproductions.app/api/mcp", "--header", "Authorization:Bearer YOUR_API_KEY"]
    }
  }
}
```

3. Check it works by calling `get_account`, which returns the plan and credit balance.

Rendering video spends credits: confirm with the user before calling `render_episode` or `regenerate`.
