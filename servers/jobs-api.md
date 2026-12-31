# Jobs API

> Last updated: 2026-12 | Status: Stable | Maintained by: The Jobs API

## What It Does

Search job postings by title and location from an MCP client. The local server uses stdio and calls The [Jobs API](https://thejobsapi.com) over HTTPS. Its free US sample contains 500 postings refreshed daily.

## Quick Setup

### Cursor

Add this entry to `.cursor/mcp.json`.

```json
{
  "mcpServers": {
    "thejobsapi": {
      "command": "npx",
      "args": ["-y", "--package=https://github.com/thejobsapi/mcp-server/releases/download/v1.1.0/thejobsapi-mcp-1.1.0.tgz", "thejobsapi-mcp"]
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport stdio thejobsapi -- npx -y --package=https://github.com/thejobsapi/mcp-server/releases/download/v1.1.0/thejobsapi-mcp-1.1.0.tgz thejobsapi-mcp
```

### Kimi Code

```markdown
<!-- AGENTS.md -->
## MCP Servers
- thejobsapi: npx -y --package=https://github.com/thejobsapi/mcp-server/releases/download/v1.1.0/thejobsapi-mcp-1.1.0.tgz thejobsapi-mcp
```

## What You Can Do

- Ask for three US sample postings with company, title and application link.
- Request the next page using the cursor from the first result.
- Complete a city name before filtering. An empty sample result says little about the full market.

## Requirements

- Node.js 20 or later, npx and internet access. The first run downloads the pinned GitHub release and its dependencies.
- Sample searches and city suggestions work without a key. Full searches, individual job details and country counts require an account and use plan allowances. Configure `THEJOBSAPI_KEY` in the client's private environment.

## Links

- [MIT source and client setup](https://github.com/thejobsapi/mcp-server)
- [Release 1.1.0](https://github.com/thejobsapi/mcp-server/releases/tag/v1.1.0)
- [Service documentation](https://thejobsapi.com/docs/mcp)
