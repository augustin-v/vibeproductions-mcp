# VibeProductions MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-augustin-v-vibeproductions-mcp-7031115a/badge.svg)](https://www.tensorblock.co/mcp/servers/github-augustin-v-vibeproductions-mcp-7031115a)

<img src="logo.png" alt="VibeProductions" width="96" align="right" />

Make vertical AI drama episodes from Claude, ChatGPT, Claude Code, Cursor or any MCP client. One premise in, a finished 9:16 episode out: the script, a consistent cast, sets, storyboard, video clips, voices and captions.

[VibeProductions](https://vibeproductions.app) is an AI drama maker for vertical micro dramas (CEO romance, revenge, werewolf, palace, anime and more). This server gives your agent the whole studio, on the same account, projects and credits.

- **Endpoint:** `https://vibeproductions.app/api/mcp` (remote, streamable HTTP)
- **Auth:** OAuth 2.1. Add the URL and sign in with your VibeProductions account when your app asks. New accounts get free credits. API keys from the [MCP server page](https://vibeproductions.app/app/mcp) also work, for scripts and clients without sign-in.
- **Docs:** [vibeproductions.app/mcp](https://vibeproductions.app/mcp)

## Install

### Claude (claude.ai, Desktop, mobile)

Settings > Connectors > Add custom connector, paste `https://vibeproductions.app/api/mcp`, then sign in.

### ChatGPT

Settings > Apps > Create app (developer mode), paste `https://vibeproductions.app/api/mcp`, choose OAuth, then sign in.

### Claude Code

```bash
claude mcp add --transport http vibeproductions https://vibeproductions.app/api/mcp
```

Then run `/mcp` and pick VibeProductions to sign in. Or install it as a plugin:

```bash
/plugin marketplace add augustin-v/vibeproductions-mcp
/plugin install vibeproductions@vibeproductions
```

### Cursor, VS Code, Windsurf and other clients

```json
{
  "mcpServers": {
    "vibeproductions": {
      "type": "http",
      "url": "https://vibeproductions.app/api/mcp"
    }
  }
}
```

The client opens a browser window to sign in the first time.

### API key

For scripts and clients without OAuth, create a key at [vibeproductions.app/app/mcp](https://vibeproductions.app/app/mcp) and send `Authorization: Bearer YOUR_API_KEY`:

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

Clients that only speak stdio can use [mcp-remote](https://www.npmjs.com/package/mcp-remote): `npx -y mcp-remote https://vibeproductions.app/api/mcp` (it handles the sign-in).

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
- Privacy: https://vibeproductions.app/privacy
- Terms: https://vibeproductions.app/terms
- Content policy: https://vibeproductions.app/content-policy
