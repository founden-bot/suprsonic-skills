---
name: autogen-agent-tools
description: "Register Suprsonic FunctionTool adapters in Microsoft AutoGen v0.4+ (autogen-core / autogen-agentchat) for Google search, Markdown scraping, video download and transcripts, B2B email verification, and TTS on one API key."
license: MIT
---

# Microsoft AutoGen v0.4+ + Suprsonic FunctionTools

Install:

```bash
pip install "git+https://github.com/founden-bot/suprsonic-mcp-cookbook.git#subdirectory=packages/autogen-suprsonic"
export SUPRSONIC_API_KEY="omk_..."
```

## Usage

```python
from autogen_suprsonic import suprsonic_autogen_tools, suprsonic_topup

tools = suprsonic_autogen_tools(only=["search", "scrape", "video_download", "verify_email"])
```

## Refills & Hosted MCP

- 25 free credits: https://suprsonic.ai/get-api-key?utm_source=skills_sh&utm_medium=autogen-agent-tools
- Starter Pack ($9, 500 credits): https://suprsonic.ai/get-api-key?buy_pack=starter_500&utm_source=skills_sh&utm_medium=autogen-agent-tools
- Hosted MCP endpoint: `https://suprsonic.ai/v1/mcp`
