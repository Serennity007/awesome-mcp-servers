# Altworthy MCP Server

> Last updated: 2026-12 | Status: Active | Maintained by: Scheduled B.V.

## What It Does

Altworthy helps people find alternatives to Big Tech apps and check who owns each service. It compares up to four products and links ownership, pricing and licensing facts to dated sources. The hosted server uses Streamable HTTP at `https://altworthy.com/mcp`.

## Quick Setup

### Cursor

Add this server to `.cursor/mcp.json` in your project.

```json
{
  "mcpServers": {
    "altworthy": {
      "url": "https://altworthy.com/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http altworthy https://altworthy.com/mcp
```

### Kimi Code

Use the same JSON as the Cursor example in `.kimi-code/mcp.json` at the repository root. If the file exists, add the `altworthy` entry to its `mcpServers` object. Run `/mcp` to check the connection. See the [Kimi Code configuration guide](https://moonshotai.github.io/kimi-code/en/customization/mcp.html).

## What You Can Do

- Find free alternatives to Gmail with `find_alternatives`.
- Check who owns Signal with `get_owner`.
- Compare Proton Mail and Tuta with `compare_products`, then follow the sources to check the details.

## Requirements

- Use an MCP client with Streamable HTTP support. There is no local server package to install.
- Ten lookup tools are free without an account or API key. The daily limit is 1,000 products returned per person or address.
- Submitting a product, proposing a correction and checking submission status require an Altworthy account and OAuth. Vendors can pay for labeled placements.

## Links

- [Public setup repository and client configurations](https://github.com/robertkeus/altworthy-mcp)
- [Setup guide and examples](https://altworthy.com/agents)
- [Website](https://altworthy.com)
