# ThreeNative Sculpt MCP Server

> Last updated: 2026 | Status: Beta | Maintained by: ThreeNative

## What It Does

ThreeNative Sculpt MCP provides twelve fail-closed MCP tools that guide and gate turning a reference image into user-owned procedural Three.js source. The server itself never generates source or launches a browser.

## Quick Setup

### Cursor

```json
// .cursor/mcp.json
{
  "mcpServers": {
    "threenative-sculpt-mcp": {
      "command": "npx",
      "args": ["-y", "threenative-sculpt-mcp"]
    }
  }
}
```

### Claude Code

```bash
claude mcp add threenative-sculpt-mcp -- npx -y threenative-sculpt-mcp
```

### Kimi Code

```markdown
<!-- AGENTS.md -->
## MCP Servers
- threenative-sculpt-mcp: npx -y threenative-sculpt-mcp
```

## What You Can Do

- Validate a sculpt plan and spec against a locked pass order
- Compare a captured frame with the reference image
- Return advance, retry or stop for each pass gate

## Requirements

- Node.js 20+
- An MCP host that supports stdio servers

## Links

- [GitHub](https://github.com/ThreeNativeHQ/threenative-sculpt-mcp)
- [npm](https://www.npmjs.com/package/threenative-sculpt-mcp)
- [Glama](https://glama.ai/mcp/servers/ThreeNativeHQ/threenative-sculpt-mcp)
