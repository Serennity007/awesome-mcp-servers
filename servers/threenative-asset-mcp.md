# ThreeNative Asset MCP Server

> Last updated: 2026 | Status: Experimental | Maintained by: ThreeNative

## What It Does

ThreeNative Asset MCP is an MCP server for AI agents to search, inspect and download game-ready 3D models, textures, HDRIs, animations and audio from many sources. It also converts owned Unreal/Fab and Unity packs to GLB. The project marks it experimental.

## Quick Setup

### Cursor

```json
// .cursor/mcp.json
{
  "mcpServers": {
    "threenative-asset-mcp": {
      "command": "npx",
      "args": ["-y", "threenative-asset-mcp"]
    }
  }
}
```

### Claude Code

```bash
claude mcp add threenative-asset-mcp -- npx -y threenative-asset-mcp
```

### Kimi Code

```markdown
<!-- AGENTS.md -->
## MCP Servers
- threenative-asset-mcp: npx -y threenative-asset-mcp
```

## What You Can Do

- Search and inspect game-ready 3D models, textures, HDRIs, animations and audio
- Download the assets an agent picks
- Convert owned Unreal/Fab and Unity packs to GLB

## Requirements

- Node.js 20.19+
- Some features need environment variables; see the project's configuration docs

## Links

- [GitHub](https://github.com/ThreeNativeHQ/threenative-asset-mcp)
- [npm](https://www.npmjs.com/package/threenative-asset-mcp)
- [Glama](https://glama.ai/mcp/servers/ThreeNativeHQ/threenative-asset-mcp)
