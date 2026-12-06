# VibeProductions MCP server

<img src="logo.png" alt="VibeProductions" width="96" align="right" />

Make vertical AI drama episodes from Claude Code, Claude Desktop, Cursor or any MCP client. One premise in, a finished 9:16 episode out: the script, a consistent cast, sets, storyboard, video clips, voices and captions.

[VibeProductions](https://vibeproductions.app) is an AI drama maker for vertical micro dramas (CEO romance, revenge, werewolf, palace, anime and more). This server gives your agent the whole studio, on the same account, projects and credits.

- **Endpoint:** `https://vibeproductions.app/api/mcp` (remote, streamable HTTP)
- **Auth:** `Authorization: Bearer YOUR_API_KEY`. Sign in at [vibeproductions.app](https://vibeproductions.app) and create a key on the [MCP server page](https://vibeproductions.app/app/mcp). New accounts get free credits.
- **Docs:** [vibeproductions.app/mcp](https://vibeproductions.app/mcp)

## Install

### Claude Code

```bash
claude mcp add --transport http vibeproductions https://vibeproductions.app/api/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

### Cursor, Claude Desktop, Windsurf, VS Code and other clients

```json
{
  "mcpServers": {
    "vibeproductions": {
      "type": "http",
      "url": "https://vibeproductions.app/api/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

Clients that only speak stdio can use [mcp-remote](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "vibeproductions": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://vibeproductions.app/api/mcp", "--header", "Authorization:Bearer ${VIBEPRODUCTIONS_API_KEY}"],
      "env": { "VIBEPRODUCTIONS_API_KEY": "YOUR_API_KEY" }
    }
  }
}
```

## Tools

| Tool | What it does |
| --- | --- |
| `get_account` | Plan, credit balance and what renders cost. Writing scripts is free. |
| `list_dramas` | Your dramas, newest first, the same ones as in the studio. |
| `create_drama` | Starts a 9:16 drama episode from a one to three sentence premise (any language, live action or anime). Writes the script, then draws the cast, sets and first frames. |
| `get_drama` | Moves a drama forward and returns its script, cast, sets, storyboard, clips, credits and the next step. |
| `render_episode` | Approves the storyboard and renders the episode with voices and captions. Spends credits, so agents confirm first. |
| `regenerate` | Redraws one character, set, keyframe or clip and everything built from it. |
| `retry_failed` | Retries only the items that failed (failed renders are refunded), or resumes a stopped project. |

## Example

> Make five vertical drama episodes from these premises with VibeProductions, show me each storyboard, and render the ones I approve.

Good for building a catalog for a short drama app, TikTok or YouTube Shorts series, or pitching story ideas fast. See [how to make a short drama app with an agent](https://vibeproductions.app/articles/ai-short-drama-apps-ios).

## Pricing

Scripts are free. Pictures and video use credits: new accounts get free credits, then plans and credit packs are on [vibeproductions.app/pricing](https://vibeproductions.app/pricing).

## Links

- Website: https://vibeproductions.app
- MCP docs: https://vibeproductions.app/mcp
- Terms: https://vibeproductions.app/terms
- Content policy: https://vibeproductions.app/content-policy
