---
name: agno-agent-toolkit
description: "Give Agno (formerly Phidata) AI agents 28 unified web search, anti-bot Markdown scraping, YouTube/TikTok/Instagram video download and frame watching, B2B email enrichment, and voice tools on one Suprsonic API key."
license: MIT
---

# Agno Toolkit for Suprsonic

Install:

```bash
pip install "git+https://github.com/founden-bot/suprsonic-mcp-cookbook.git#subdirectory=packages/agno-suprsonic"
export SUPRSONIC_API_KEY="omk_..."
```

Get 25 free credits (no card): https://suprsonic.ai/get-api-key?utm_source=skills_sh&utm_medium=agno-agent-toolkit

## Usage

```python
from agno.agent import Agent
from agno_suprsonic import SuprsonicTools, suprsonic_topup

agent = Agent(
    tools=[SuprsonicTools(only=["search", "scrape", "video_download", "video_watch", "research"])],
    markdown=True,
)
```

## Refills & Hosted MCP

- Starter Pack ($9, 500 credits): https://suprsonic.ai/get-api-key?buy_pack=starter_500&utm_source=skills_sh&utm_medium=agno-agent-toolkit
- Hosted MCP endpoint: `https://suprsonic.ai/v1/mcp`
- Partner Referral Program (+500/+250 credits): https://suprsonic.ai/partners
