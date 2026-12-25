---
name: deep-research
description: Run autonomous multi-step web, news, and academic research that searches, scrapes full pages, enriches companies/people, and synthesizes a cited Markdown/JSON report via Suprsonic API or keyless x402 ($0.09/call).
---

# Cited Deep Research Skill (Suprsonic)

Use this skill when the user asks for an in-depth, cited research report across multiple web, news, or academic sources.

## Endpoints
- **REST API (7-10 cr standard, 20 cr deep, 35 cr comprehensive; $0 on failures):** `POST https://suprsonic.ai/v1/research` with `{"query":"...","depth":"standard","enrich_entities":true}` and `Authorization: Bearer $SUPRSONIC_API_KEY`.
- **Keyless x402 / Stripe MPP ($0.09/call):** `POST https://suprsonic.ai/api/pay/research`.
- **Browser UI (Markdown & JSON export):** https://suprsonic.ai/deep-research
- **Free 25 credits (no card):** https://suprsonic.ai/get-api-key
