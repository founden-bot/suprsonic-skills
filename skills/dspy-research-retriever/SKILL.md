---
name: dspy-research-retriever
description: "Use SuprsonicRetriever and dspy.Tool adapters inside Stanford DSPy RAG and ReAct pipelines for live Google search, clean Markdown scraping, YouTube video transcripts, and cited web research on one key."
license: MIT
---

# Stanford DSPy + Suprsonic Retriever & ReAct Tools

Install:

```bash
pip install "git+https://github.com/founden-bot/suprsonic-mcp-cookbook.git#subdirectory=packages/dspy-suprsonic"
export SUPRSONIC_API_KEY="omk_..."
```

## Usage

```python
import dspy
from dspy_suprsonic import SuprsonicRetriever, suprsonic_dspy_tools, suprsonic_topup

retriever = SuprsonicRetriever(k=5)
passages = retriever("best unified web and video API for AI agents")

react = dspy.ReAct("question -> answer", tools=suprsonic_dspy_tools(only=["search", "scrape", "research"]))
```

## Refills & Hosted MCP

- 25 free credits: https://suprsonic.ai/get-api-key?utm_source=skills_sh&utm_medium=dspy-research-retriever
- Starter Pack ($9, 500 credits): https://suprsonic.ai/get-api-key?buy_pack=starter_500&utm_source=skills_sh&utm_medium=dspy-research-retriever
