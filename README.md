[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


<div align="center">

# 🚀 Awesome MCP Servers

**The MCP ecosystem for Cursor, Claude Code, and Kimi Code. One config file. Real superpowers.**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Servers](https://img.shields.io/badge/Servers-15-blue)](#servers)

<br/>

[What is MCP?](#what-is-mcp) • [Servers](#servers) • [Quick Start](#quick-start) • [Categories](#categories) • [FAQ](#faq) • [Contributing](CONTRIBUTING.md)

</div>

---

## What is MCP?

The **Model Context Protocol (MCP)** is an open standard that lets AI coding assistants connect to external tools, databases, and services. Instead of your AI working in isolation, MCP gives it superpowers — it can query your database, manage your repos, browse the web, and much more.

---

## The Before / After

<table>
<tr>
<td width="50%" valign="top">

### ❌ Without MCP

```
You: "Check our Postgres for the user count"
AI:  "I can't access your database."

You: "Look at the latest issues on GitHub"
AI:  "I don't have access to GitHub."

You: "What does the React docs say about hooks?"
AI:  "My training data may be outdated."
```

</td>
<td width="50%" valign="top">

### ✅ With MCP

```
You: "Check our Postgres for the user count"
AI:  → Queries your DB → "You have 14,832 users."

You: "Look at the latest issues on GitHub"
AI:  → Reads issues → "3 open bugs, 2 feature requests."

You: "What does the React docs say about hooks?"
AI:  → Fetches live docs → "Here's the latest API..."
```

</td>
</tr>
</table>

**MCP turns your AI from a smart autocomplete into a full-stack engineering teammate.**

---

## Servers

| # | Server | Category | Description | Package |
|---|--------|----------|-------------|---------|
| 1 | [Filesystem](servers/filesystem.md) | 📁 Files | Read, write, and manage local files | `@modelcontextprotocol/server-filesystem` |
| 2 | [GitHub](servers/github.md) | 🔧 Development | Repos, issues, PRs, and code search | `@modelcontextprotocol/server-github` (archived) |
| 3 | [PostgreSQL](servers/postgres.md) | 🗄️ Databases | Query and explore PostgreSQL databases | `@modelcontextprotocol/server-postgres` (archived) |
| 4 | [Redis](servers/redis.md) | 🗄️ Databases | Cache, pub/sub, and key-value operations | `@modelcontextprotocol/server-redis` (archived) |
| 5 | [Web Search](servers/web-search.md) | 🌐 Web | Search the web with Brave or Google | `@modelcontextprotocol/server-brave-search` (archived) |
| 6 | [Memory](servers/memory.md) | 🧠 Knowledge | Persistent memory and knowledge graph | `@modelcontextprotocol/server-memory` |
| 7 | [Puppeteer](servers/puppeteer.md) | 🌐 Web | Browser automation and web scraping | `@modelcontextprotocol/server-puppeteer` (archived) |
| 8 | [Slack](servers/slack.md) | 💬 Communication | Send messages and manage channels | `@modelcontextprotocol/server-slack` (archived) |
| 9 | [Context7](servers/context7.md) | 📚 Documentation | Up-to-date library documentation | `@upstash/context7-mcp` |
| 10 | [Kleap](servers/kleap.md) | 🌐 Web | Create, edit, and publish websites | `kleap-cli` |
| 11 | [ContextStream](servers/contextstream.md) | 🔧 Development | Shared project context for AI coding agents — hosted MCP with code search plus decisions, lessons, and plans | `@contextstream/mcp-server` |
| 12 | [Agent QA](servers/agent-qa.md) | 🔧 Development | Author and run QA tests, then triage results | `agent-qa` |
| 13 | [Geonode](servers/geonode.md) | 🌐 Web | Hosted web extraction, crawling, URL discovery and search | Remote: https://mcp.geonode.com/mcp |
| 14 | [Poptin](servers/poptin.md) | 💬 Communication | Hosted lead-capture, popup/form analytics and email campaign workflows | Remote: https://mcp.popt.in/mcp |
| 15 | [ThreeNative Sculpt MCP](servers/threenative-sculpt-mcp.md) | 🔧 Development | Fail-closed tools that guide and gate turning a reference image into procedural Three.js source | `threenative-sculpt-mcp` |

---

## Categories

| Category | Servers | Description |
|----------|---------|-------------|
| [🔧 Development](by-category/development.md) | GitHub, ContextStream, Agent QA, ThreeNative Sculpt MCP | Code, repos, shared project context, QA testing, reference-to-Three.js guidance |
| [🗄️ Databases](by-category/databases.md) | PostgreSQL, Redis | Query, store, cache |
| [💬 Communication](by-category/communication.md) | Slack, Poptin | Messaging |
| 📁 Files | Filesystem | Local file operations |
| [🌐 Web](by-category/web.md) | Web Search, Puppeteer, Kleap, Geonode | Search, browser automation, web extraction, site publishing |
| 🧠 Knowledge | Memory, Context7 | Persistent context, live docs |

---

## Quick Start

Add an MCP server to your AI coding assistant in under 30 seconds.

### Cursor

1. Create or edit `.cursor/mcp.json` in your project root:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/your/project"]
    }
  }
}
```

2. Restart Cursor. The MCP server icon appears in the bottom status bar.

### Claude Code

```bash
# Add a server with one command
claude mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem /path/to/your/project

# Verify it's running
claude mcp list
```

### Kimi Code

Configure via `config.toml` in your Kimi Code config directory:

```toml
[mcp_servers.filesystem]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/your/project"]
```

---

## Multiple Servers at Once

You can stack as many servers as you need:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "."]
    },
    "memory": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-memory"]
    },
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    }
  }
}
```

---

## FAQ

<details>
<summary><strong>What is MCP?</strong></summary>

The Model Context Protocol (MCP) is an open standard created by Anthropic that defines how AI assistants connect to external tools and data sources. Think of it as a universal adapter for AI — one protocol, any tool.

</details>

<details>
<summary><strong>Is MCP free?</strong></summary>

Yes. MCP itself is an open protocol (MIT licensed). Individual MCP servers are free to run locally. Some may require API keys for third-party services (e.g., GitHub token, Slack token).

</details>

<details>
<summary><strong>Which AI assistants support MCP?</strong></summary>

As of 2026, MCP is supported by:
- **Cursor** — Full support via `.cursor/mcp.json`
- **Claude Code** — Full support via CLI (`claude mcp add`)
- **Kimi Code** — Full support via `AGENTS.md` or `config.toml`
- **Windsurf**, **Cline**, **Continue** — Growing support

</details>

<details>
<summary><strong>Are MCP servers safe?</strong></summary>

MCP servers run locally on your machine. They only have the permissions you grant them. Always review what a server does before adding it. For production use, restrict file paths and use read-only database connections where possible.

</details>

<details>
<summary><strong>Can I build my own MCP server?</strong></summary>

Absolutely. The MCP SDK is available for [TypeScript](https://github.com/modelcontextprotocol/typescript-sdk) and [Python](https://github.com/modelcontextprotocol/python-sdk). See the [official docs](https://modelcontextprotocol.io) to get started.

</details>

<details>
<summary><strong>How do I troubleshoot a server that isn't working?</strong></summary>

1. Ensure Node.js 18+ (or the required runtime) is installed
2. Try running the command manually in your terminal to see errors
3. Check that required environment variables / API keys are set
4. Restart your AI assistant after changing MCP config

</details>

---

## See Also

| Project | Description |
|---------|-------------|
| [**awesome-ai-rules**](https://github.com/liangzhengtao/awesome-ai-rules) | 20 production AI coding rules |
| [**vibe-check**](https://github.com/liangzhengtao/vibe-check) | `npx vibe-check` — Score your project's AI-readiness |
| [**ai-commit**](https://github.com/liangzhengtao/ai-commit) | `npx ai-commit` — AI writes your commit messages |

## Contributing

We love contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for how to add a new MCP server.

---

## License

[MIT](LICENSE) — Use it however you want.

---

<div align="center">

**Built with ❤️ by the MCP community**

[⬆ Back to top](#-awesome-mcp-servers)

</div>

---
