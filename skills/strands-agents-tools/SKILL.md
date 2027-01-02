---
name: strands-agents-tools
description: "Add Suprsonic web search, anti-bot Markdown scraping, YouTube/TikTok/Instagram video download and transcripts, B2B company enrichment, and voice synthesis tools to AWS Strands Agents (Python and TypeScript) on one key."
license: MIT
---

# AWS Strands Agents + Suprsonic Tools

Install (Python):

```bash
pip install "git+https://github.com/founden-bot/suprsonic-mcp-cookbook.git#subdirectory=packages/strands-agents-suprsonic"
export SUPRSONIC_API_KEY="omk_..."
```

TypeScript: `npm install strands-agents-suprsonic`

## Usage (Python)

```python
from strands import Agent
from strands_agents_suprsonic import suprsonic_strands_tools, suprsonic_topup

agent = Agent(tools=suprsonic_strands_tools(only=["search", "scrape", "video_info", "enrich_company"]))
```

## Refills & Hosted MCP

- 25 free credits: https://suprsonic.ai/get-api-key?utm_source=skills_sh&utm_medium=strands-agents-tools
- Starter Pack ($9, 500 credits): https://suprsonic.ai/get-api-key?buy_pack=starter_500&utm_source=skills_sh&utm_medium=strands-agents-tools
- Hosted MCP endpoint: `https://suprsonic.ai/v1/mcp`
