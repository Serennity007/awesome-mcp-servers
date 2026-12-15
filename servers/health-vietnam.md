# Health Vietnam MCP Server

> Last updated: 2026-12 | Status: Stable | Maintained by: Health Vietnam

## What It Does

Health Vietnam hosts a zero-auth Remote MCP server (`https://healthvietnam.com/mcp`, Streamable HTTP) providing evidence-based medical reference search across 8 live languages, a 2-level medical knowledge graph, and 37 stateless clinical calculators (including WHO Asia-Pacific BMI/TDEE, CKD-EPI 2021 eGFR, FIB-4, HbA1c, and SI `mmol/L` ↔ `mg/dL` conversions). There is no package to install and no API key or signup required.

## Quick Setup

### Cursor

```json
// .cursor/mcp.json
{
  "mcpServers": {
    "health-vietnam": {
      "url": "https://healthvietnam.com/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http health-vietnam https://healthvietnam.com/mcp
```

### Kimi Code

```markdown
<!-- AGENTS.md -->
## MCP Servers
- health-vietnam: https://healthvietnam.com/mcp
```

## What You Can Do

- Search evidence-based medical and nutrition reference guides across 8 languages (`vi`, `en`, `zh`, `km`, `lo`, `my`, `th`, `id`) via `search_medical_guides`
- Traverse 28 clinical specialties, 131 sub-specialties, and 961 A-Z topics via `list_health_topics` and `get_medical_knowledge_graph`
- Run 37 stateless clinical calculators and risk screeners via `calculate_health_metric` and inspect formulas via `get_clinical_methodology`
- Install 5 companion `SKILL.md` Agent Skills (`npx skills add healthvietnam/healthvietnam.com`)

## Requirements

- Hosted remote server (`https://healthvietnam.com/mcp`): no local install, no API key, no OAuth, and free to use
- Informational and educational only (non-diagnostic); not a substitute for clinical care

## Links

- [GitHub](https://github.com/healthvietnam/healthvietnam.com)
- [Documentation](https://healthvietnam.com/en/ai-agent)
- [Website](https://healthvietnam.com/en/tools)
- [Hosted MCP](https://healthvietnam.com/mcp)
