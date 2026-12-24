# Tenderline.uk MCP Server

> Last updated: 2026 | Status: Stable | Maintained by: Vivid Analytics Ltd

## What It Does

[Tenderline.uk](https://tenderline.uk/ai-assistant) is a hosted read-only MCP server for UK public procurement intelligence (`https://mcp.tenderline.uk/mcp`, Streamable HTTP, OAuth 2.1 + PKCE S256). It exposes 8 public tools covering Find a Tender and Contracts Finder notices, lot-level competition, contracting authority and winning supplier profiles, and CPV code lookup.

Requires a Tenderline.uk account (Open tier: 25 requests/day, 5 rows per list; Pro tier: 3,000 requests/day, full lists, plus 3 optional private workspace read tools). Published in the Official MCP Registry as `uk.tenderline/supplier-mcp`. MIT client configuration and 4 skills live at [vividanalyticsuk/tenderline-ai-integrations](https://github.com/vividanalyticsuk/tenderline-ai-integrations).

## Quick Setup

### Cursor

```json
// .cursor/mcp.json
{
  "mcpServers": {
    "tenderline": {
      "url": "https://mcp.tenderline.uk/mcp"
    }
  }
}
```

Sign in with your Tenderline.uk account via OAuth when prompted.

### Claude Code

```bash
claude mcp add --transport http tenderline https://mcp.tenderline.uk/mcp
```

### Kimi Code

```markdown
<!-- AGENTS.md -->
## MCP Servers
- tenderline: https://mcp.tenderline.uk/mcp (Streamable HTTP, OAuth 2.1)
```

## What You Can Do

- Search open and historical UK Find a Tender and Contracts Finder notices by CPV, buyer, value, and deadline
- Inspect lot-level details, award notices, and competition benchmarks
- Profile UK contracting authorities and winning suppliers
- Look up official CPV classification codes

## Links

- Setup guide: https://tenderline.uk/ai-assistant
- Client config and MIT skills: https://github.com/vividanalyticsuk/tenderline-ai-integrations
- Official MCP Registry: `uk.tenderline/supplier-mcp`
