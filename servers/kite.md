# Kite MCP Server

> Last updated: 2026-12 | Status: Stable | Maintained by: Kite

## What It Does

Kite hosts an MCP server for its design tool: AI agents draw real, editable layers (frames, text, components, auto layout) in the same file a team edits live, and any frame can be copied as HTML, React or Tailwind. The endpoint is `https://kite.new/api/mcp` (streamable HTTP); there is no npm package to install. Authentication uses OAuth and requires a Kite account.

## Quick Setup

### Cursor

```json
// .cursor/mcp.json
{
  "mcpServers": {
    "kite": {
      "url": "https://kite.new/api/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http kite https://kite.new/api/mcp
```

### Kimi Code

```markdown
<!-- AGENTS.md -->
## MCP Servers
- kite: https://kite.new/api/mcp
```

## What You Can Do

- Create and edit frames, text, components and auto layout on a shared design canvas
- Read an existing design file so the agent can extend or restyle it
- Copy any frame as HTML, React or Tailwind for implementation

## Requirements

- Hosted remote server: no local install and no published package
- OAuth sign-in with a Kite account (free plan: unlimited editors, 3 files, 200 agent actions a day)
- Paid plans apply above the free limits: Pro $16 per editor a month billed yearly ($20 monthly)
- Hosted entry is not an endorsement; review the vendor's data and billing terms before connecting an account

## Links

- [GitHub](https://github.com/kitedotnew/kite-agent-plugins)
- [Website](https://kite.new)
- [Hosted MCP](https://kite.new/api/mcp)
