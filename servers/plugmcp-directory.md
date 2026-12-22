# PlugMCP directory MCP

> Last updated: 2026 | Status: Stable | Maintained by: PlugMCP

## What It Does

PlugMCP directory MCP is a read-only MCP server that lets an agent search the PlugMCP directory for MCP servers and agent skills, compare them, and get the install config for its client. It is hosted at `https://plugmcp.ai/mcp-server` (Streamable HTTP, answers without a key) and also runs locally over stdio with `npx -y plugmcp-mcp`.

## Quick Setup

### Cursor

```json
// .cursor/mcp.json
{
  "mcpServers": {
    "plugmcp": {
      "url": "https://plugmcp.ai/mcp-server"
    }
  }
}
```

Local alternative:

```json
{
  "mcpServers": {
    "plugmcp": {
      "command": "npx",
      "args": ["-y", "plugmcp-mcp"]
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http plugmcp https://plugmcp.ai/mcp-server
# or local:
claude mcp add plugmcp -- npx -y plugmcp-mcp
```

### Kimi Code

```markdown
<!-- AGENTS.md -->
## MCP Servers
- plugmcp: npx -y plugmcp-mcp
```

## What You Can Do

- Search MCP servers by keyword, or get ranked picks for a task described in plain words
- Compare two to five servers side by side
- Get the exact install config for Cursor, Claude Code, Claude Desktop, VS Code, Windsurf, ChatGPT, Codex, Gemini CLI and others
- Search agent skills and get their install commands

## Requirements

- Node.js for the local `npx` package; none for the hosted endpoint
- No key needed; an optional free API key from https://plugmcp.ai/app raises rate limits

## Links

- [GitHub](https://github.com/plugmcp-ai/plugmcp-mcp)
- [npm](https://www.npmjs.com/package/plugmcp-mcp)
- [Documentation](https://plugmcp.ai/directory-mcp)
- [Hosted MCP](https://plugmcp.ai/mcp-server)
