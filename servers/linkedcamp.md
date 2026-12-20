# LinkedCamp MCP Server

> Last updated: 2026 | Status: Stable | Maintained by: LinkedCamp

## What It Does

LinkedCamp hosts an MCP server for LinkedIn and email outreach from an AI assistant: build and manage campaigns and sequences, manage leads, triage the unified inbox, and pull reports. The endpoint is `https://mcp.linkedcamp.com/mcp` (streamable HTTP); there is no npm package to install. Authentication uses OAuth 2.1 with PKCE, or an API key, and requires a LinkedCamp Pro or Agency plan.

## Quick Setup

### Cursor

```json
// .cursor/mcp.json
{
  "mcpServers": {
    "linkedcamp": {
      "url": "https://mcp.linkedcamp.com/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http linkedcamp https://mcp.linkedcamp.com/mcp
```

### Kimi Code

```markdown
<!-- AGENTS.md -->
## MCP Servers
- linkedcamp: https://mcp.linkedcamp.com/mcp
```

## What You Can Do

- Build and manage LinkedIn and email outreach campaigns and sequences
- Manage leads and activities
- Triage the unified inbox
- Pull campaign and account analytics

## Requirements

- Hosted remote server: no local install and no published package
- OAuth 2.1 + PKCE sign-in, or an API key sent as `X-Api-Key` or a Bearer token
- Paid plan required: LinkedCamp Pro or Agency
- Hosted entry is not an endorsement; review the vendor's data and billing terms before connecting an account

## Links

- [GitHub](https://github.com/LinkedCamp/linkedcamp-mcp)
- [Documentation](https://docs.linkedcamp.com/mcp/overview)
- [Website](https://www.linkedcamp.com/)
- [Hosted MCP](https://mcp.linkedcamp.com/mcp)
- [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=linkedcamp)
