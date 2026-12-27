# Leadsets MCP Server

> Last updated: 2026 | Status: Stable | Maintained by: Leadsets

## What It Does

Leadsets hosts a remote MCP server that gives AI agents B2B contact data: search people and companies, enrich records, verify work emails, and scrape public company and careers pages. The endpoint is `https://mcp.leadsets.ai` (streamable HTTP); there is no package to install. Authentication uses OAuth sign-in or an API key header and requires a Leadsets account. A free plan is available, and paid plans start at $29/mo.

## Quick Setup

### Cursor

```json
// .cursor/mcp.json
{
  "mcpServers": {
    "leadsets": {
      "url": "https://mcp.leadsets.ai",
      "headers": { "Authorization": "Bearer ls_live_..." }
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http leadsets https://mcp.leadsets.ai \
  --header "Authorization: Bearer $LEADSETS_KEY"
```

### Kimi Code

```markdown
<!-- AGENTS.md -->
## MCP Servers
- leadsets: https://mcp.leadsets.ai
```

## What You Can Do

- Search B2B people and companies with filters
- Enrich person and company records
- Verify work emails
- Scrape public company and careers pages

## Requirements

- Hosted remote server: no local install and no published package
- OAuth sign-in or API key header with a Leadsets account
- Free plan: 1,000 free enrichments plus 100 free search records, no card; paid plans from $29/mo: https://www.leadsets.ai
- Hosted entry is not an endorsement; review the vendor's data and billing terms before connecting an account

## Links

- [GitHub](https://github.com/leadsets/leadsets-mcp)
- [Documentation](https://www.leadsets.ai/docs/mcp)
- [Website](https://www.leadsets.ai/)
- [Hosted MCP](https://mcp.leadsets.ai)
