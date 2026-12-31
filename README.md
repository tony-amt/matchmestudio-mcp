# MatchMeStudio MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-tony-amt-matchmestudio-mcp-42849a0b/badge.svg)](https://www.tensorblock.co/mcp/servers/github-tony-amt-matchmestudio-mcp-42849a0b)

Official hosted **Streamable HTTP MCP server** for [**MatchMeStudio**](https://matchmestudio.com) — giving AI coding and creative agents (**Claude Code, ChatGPT/Codex, Cursor, Antigravity**) **27 production tools** to plan, quote, generate, upscale, and dub vertical and horizontal videos.

- **Hosted MCP Endpoint (`Streamable HTTP`)**: `https://matchmestudio.com/api/mcp`
- **30-Second Token & Setup Guide**: https://matchmestudio.com/mcp
- **Pricing & Free Trial**: https://matchmestudio.com/pricing

## Why MatchMeStudio MCP?

- **Quote-before-render safety (0 credits)**: Inspect models, draft multi-scene storyboards, and fetch exact credit quotes before committing any paid render.
- **Keep real clips intact (Product Ads)**: Upload real 1080p product footage and generate or swap only the 3-second AI opening hook so real product labels never morph.
- **Fast 480p drafts → 1080p winners (Story Studio)**: Draft stories with `Auto` 1–300s pacing and locked art style at **3 credits/sec (480p)**, then upscale winning cuts to **1080p at 1 credit/sec**.
- **Consistent audio & dubbing**: Native Seed Audio 1.5 voiceovers and full-track dubbing.
- **No forced subscription**: Start free with **100 welcome credits** (valid 7 days after email verification). Paid options start at **$9.90/mo (Starter)** or a **$10 one-time 500-credit pack** valid for 1 full year. Failed or undelivered renders **auto-refund 100%**.

## Quick Setup (30 Seconds)

1. Generate a **Personal MCP Access Token** at [matchmestudio.com/mcp](https://matchmestudio.com/mcp).
2. Add the hosted endpoint to your client:

### Claude Code
```bash
claude mcp add --transport http matchmestudio https://matchmestudio.com/api/mcp \
  --header "Authorization: Bearer YOUR_MCP_TOKEN"
```

### Cursor (`~/.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "matchmestudio": {
      "url": "https://matchmestudio.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MCP_TOKEN"
      }
    }
  }
}
```

### Codex CLI (`~/.codex/config.toml`)
```toml
[mcp_servers.matchmestudio]
url = "https://matchmestudio.com/api/mcp"
bearer_token_env_var = "MATCHMESTUDIO_MCP_TOKEN"
```

### Antigravity (`~/.gemini/config/mcp_config.json`)
```json
{
  "mcpServers": {
    "matchmestudio": {
      "httpUrl": "https://matchmestudio.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MCP_TOKEN"
      }
    }
  }
}
```

## Verify Connection (0 Credits)

Ask your agent:
> Check my MatchMeStudio credit balance and list the available video models without spending any credits.

## Links

- Homepage: https://matchmestudio.com
- Product Video Ads: https://matchmestudio.com/product-ads
- AI Story Studio: https://matchmestudio.com/story
- Free 9:16 Safe-Zone Checker: https://matchmestudio.com/tools/9-16-video-cropper
