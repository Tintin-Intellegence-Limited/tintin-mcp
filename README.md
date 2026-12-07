# TinTin MCP Server: AI product photography for fashion sellers

A remote MCP server that lets Claude, ChatGPT, Cursor or any MCP client audit a Shopify store's listing photos and turn garment photos into on-model try-on shots.

- **Endpoint (streamable HTTP):** `https://api.tintin-x.com/api/mcp`
- **Official MCP Registry:** `com.tintin-x/tryon`
- **Also on:** [Glama](https://glama.ai/mcp/connectors/com.tintin-x/tryon), Smithery
- **Docs:** https://tintin-x.com/mcp?utm_source=github&utm_medium=referral&utm_campaign=tintin-mcp

No install and no account needed to start. Four of the seven tools are free and work anonymously. Add an API key later, when your agent starts generating photos.

## Tools

| Tool | What it does | Auth |
|---|---|---|
| `audit_store` | Scans a Shopify store's public product sitemap for stale photos (6+ months), season mismatches and upcoming retail windows. Returns fix orders with credit estimates. | Free, no account |
| `get_seasonal_guide` | Which retail shoot windows (Labor Day, Halloween, Fall/Winter, Black Friday, Holiday) are open or urgent right now, with deadlines and per-category shot guides. | Free, no account |
| `create_preview_job` | One free 2K on-model preview per store: pass the store and one of its listing photo URLs. | Free, no account |
| `get_preview_status` | Polls a free preview and returns the image URL. | Free, no account |
| `create_tryon_job` | Turns a garment or product photo URL into an on-model try-on photo. 1 credit at 2K, 2 credits at 4K. | API key |
| `get_job_status` | Polls a generation job and returns the finished image URLs. | API key |
| `get_credits_balance` | Studio credit balance and top-up link, so your agent can quote before it spends. | API key |

## Connect

### Claude Code

```bash
claude mcp add tintin --transport http https://api.tintin-x.com/api/mcp
```

### Claude (claude.ai / Desktop) connectors

Settings → Connectors → Add custom connector

- Name: `TinTin Tryon`
- URL: `https://api.tintin-x.com/api/mcp`

### ChatGPT (developer mode)

Settings → Connectors → Advanced → Developer mode → Add MCP server, URL `https://api.tintin-x.com/api/mcp`

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "tintin": {
      "url": "https://api.tintin-x.com/api/mcp"
    }
  }
}
```

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "tintin": {
      "type": "http",
      "url": "https://api.tintin-x.com/api/mcp"
    }
  }
}
```

### Any other client (via mcp-remote)

```json
{
  "mcpServers": {
    "tintin": {
      "command": "npx",
      "args": ["mcp-remote", "https://api.tintin-x.com/api/mcp"]
    }
  }
}
```

## Try it on Glama

TinTin is listed on [Glama](https://glama.ai/mcp/connectors/com.tintin-x/tryon). There you can browse the server's tools and test it online with the [MCP Inspector](https://glama.ai/mcp/inspector) before connecting it to your own client.

## First prompts (free tier, no key)

- "Audit my store mystore.com for stale and off-season listing photos."
- "Which seasonal shoot windows are open for womenswear right now?"
- "Make a free on-model preview of the worst listing from that audit."

## API key (for generation)

1. Sign in at [tintin-x.com](https://tintin-x.com/single-try-on?utm_source=github&utm_medium=referral&utm_campaign=tintin-mcp) (Google login works).
2. Account → API keys → Create key. It looks like `ttn_…` and is shown once.
3. Paste it when your agent asks, or send it as an `Authorization: Bearer ttn_…` header in your client's connector settings.

Audits are free (up to 5 per store per day). Generation uses the same credits as the TinTin studio, 1 credit per 2K photo. See [pricing](https://tintin-x.com/pricing?utm_source=github&utm_medium=referral&utm_campaign=tintin-mcp).

## About this repo

TinTin is a hosted service, so this repo holds the docs and the [`server.json`](server.json) registry manifest rather than server source code. Questions or issues: open an issue here or email support@tintin-x.com.

Maintained by the TinTin team.
