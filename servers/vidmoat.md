# Vidmoat MCP Server

> Last updated: 2026-12 | Status: Stable | Maintained by: Vidmoat (Buzz Innovations Ltd)

## What It Does

Vidmoat is a hosted AI video editor with a remote MCP server at `https://api.vidmoat.com/api/mcp` (Streamable HTTP; OAuth or a Bearer API key). Agents can import footage, edit a real multi-track timeline, preview rendered frames and render MP4s, and a person can open the same project in the Vidmoat web editor to keep editing. It is listed in the official MCP Registry as `com.vidmoat/vidmoat`.

## Quick Setup

### Cursor

```json
// .cursor/mcp.json
{
  "mcpServers": {
    "vidmoat": {
      "url": "https://api.vidmoat.com/api/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http vidmoat https://api.vidmoat.com/api/mcp
```

### Kimi Code

```markdown
<!-- AGENTS.md -->
## MCP Servers
- vidmoat: https://api.vidmoat.com/api/mcp
```

## What You Can Do

- Create projects and import media into a real multi-track timeline
- Edit with timeline commands: cuts, captions, audio and layout, with layout lint and optional preview frames
- Preview rendered frames before exporting
- Render finished MP4 videos and check render status
- Transcribe audio and generate speech

## Requirements

- Hosted remote server: nothing to run locally
- A Vidmoat account; sign in with OAuth or use a Bearer API key from https://www.vidmoat.com/dashboard/api
- Test keys are free on every plan; live keys need the Studio plan ($49/mo) or above

## Links

- [Documentation](https://developer.vidmoat.com/developer/docs/mcp)
- [Developer portal](https://developer.vidmoat.com/developer)
- [Website](https://www.vidmoat.com)
- [Hosted MCP](https://api.vidmoat.com/api/mcp)
- [Recipes (examples)](https://github.com/fredabila/vidmoat-recipes)
