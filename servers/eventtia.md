# Eventtia MCP Server

> Last updated: 2026-12 | Status: Stable | Maintained by: Eventtia

## What It Does

Eventtia hosts an official MCP server for its event management platform: manage events, attendees, registrations, agendas, check-ins and payments from an AI assistant (51 tools: 26 read, 22 write, 3 delete). The endpoint is `https://connect-mcp.eventtia.com/mcp` (streamable HTTP); there is no package to install. Authentication uses OAuth 2.1 with dynamic client registration and requires an Eventtia account; the server acts with that user's permissions.

## Quick Setup

### Cursor

```json
// .cursor/mcp.json
{
  "mcpServers": {
    "eventtia": {
      "url": "https://connect-mcp.eventtia.com/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http eventtia https://connect-mcp.eventtia.com/mcp
```

### Kimi Code

```markdown
<!-- AGENTS.md -->
## MCP Servers
- eventtia: https://connect-mcp.eventtia.com/mcp
```

## What You Can Do

- Create and update events, sessions, workshops and speakers
- Register, confirm, reject and update attendees and attendee types
- Track check-ins at checkpoints and workshops, and record payments

## Requirements

- Hosted remote server: no local install and no published package
- OAuth sign-in with an Eventtia account (scope `api_access`); actions follow that account's permissions
- Eventtia is a commercial platform; the MCP server is included in every Eventtia plan at no extra cost
- Hosted entry is not an endorsement; review the vendor's data and billing terms before connecting an account

## Links

- [GitHub](https://github.com/Eventtia/connect-mcp-server)
- [Documentation](https://www.eventtia.com/mcp-server/)
- [Website](https://www.eventtia.com/)
- [Hosted MCP](https://connect-mcp.eventtia.com/mcp)
- MCP Registry: `com.eventtia/connect`
