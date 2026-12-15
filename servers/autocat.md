# AutoCat MCP Server

> Last updated: 2026 | Status: Stable | Maintained by: AutoCat

## What It Does

AutoCat is a free, read-only Solana MCP server. Ask your assistant about any token and it reads the chain itself: price, market cap, FDV, liquidity, 24h volume, holders, the mint and freeze authority, LP lock, the RugCheck risk score and its open flags. It also indexes the 176 free browser tools on autocatsol.com and 50 decoded Solana errors with the fix for each.

## Quick Setup

### Cursor

```json
// .cursor/mcp.json
{
  "mcpServers": {
    "autocat": {
      "command": "npx",
      "args": ["-y", "https://github.com/ij8055563-wq/auto-cat/releases/download/mcp-v1.0/autocat-mcp-1.0.0.tgz"]
    }
  }
}
```

### Claude Code

```bash
claude mcp add autocat -- npx -y https://github.com/ij8055563-wq/auto-cat/releases/download/mcp-v1.0/autocat-mcp-1.0.0.tgz
```

### Kimi Code

```markdown
<!-- AGENTS.md -->
## MCP Servers
- autocat: npx -y https://github.com/ij8055563-wq/auto-cat/releases/download/mcp-v1.0/autocat-mcp-1.0.0.tgz
```

## What You Can Do

- Read a token's price, market cap, FDV, liquidity and 24h volume from live pools
- Check mint and freeze authority, LP lock status, top holder share and the Token-2022 transfer fee
- Get the RugCheck risk score together with each open flag, not just the number
- Decode a failed Solana transaction error into plain English with a suggested fix
- Find the right free tool for a job among 176 browser tools, with no wallet or signup

## Requirements

- Node.js 18.17 or newer
- An MCP client (Claude Desktop, Cursor, Windsurf, Kimi Code or compatible)
- No API key, no signup, no wallet: the server is read-only and cannot sign or move anything

## Links

- [GitHub](https://github.com/ij8055563-wq/auto-cat)
- [Tools and docs](https://autocatsol.com/ai.html)
