# AgentFirmware MCP Server

> Last updated: 2027 | Status: Beta | Maintained by: Kenneth E. Sweet Jr. / PromptFluid

## What It Does

AgentFirmware is a hosted remote MCP server. It gives AI agents one-use tools for exact math, dates, lists and text, with a receipt for every run. The endpoint is `https://agentfirmware.com/mcp` (Streamable HTTP, OAuth sign-in). There is no package to install. It is in beta and free during the beta.

## Quick Setup

### Cursor

The public README shows this Cursor setting and notes that the author has not tried Cursor yet.

```json
// .cursor/mcp.json
{
  "mcpServers": {
    "agentfirmware": {
      "url": "https://agentfirmware.com/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http agentfirmware https://agentfirmware.com/mcp
```

### Kimi Code

The project documents Claude, Claude Code, Cursor and VS Code. It does not document a Kimi Code setup. The same remote address is `https://agentfirmware.com/mcp`.

## What You Can Do

- Send one task in plain words, up to 4,000 characters, to the `firmware_execute` tool
- Get an answer for exact math, dates, lists and text, with a receipt for the run
- Connect over Streamable HTTP and sign in with OAuth

## Requirements

- Hosted remote server: nothing to install
- OAuth sign-in with an AgentFirmware account
- Beta, free during the beta
- Setup guide: https://agentfirmware.com/connect

## Links

- [GitHub](https://github.com/SweetKenneth/agentfirmware-mcp)
- [Documentation](https://agentfirmware.com/connect)
- [Website](https://agentfirmware.com)
- [Hosted MCP](https://agentfirmware.com/mcp)
