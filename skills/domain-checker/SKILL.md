---
name: domain-checker
description: Check live bulk domain availability and prices for up to 50 domains (1 cr), search 50+ TLDs (2 cr), or generate verified brandable domain names (5 cr) via Suprsonic API or keyless x402 ($0.01/call).
---

# Domain Availability & Name Generator Skill (Suprsonic)

Use this skill when the user needs live domain availability checks, TLD search, or AI brandable domain suggestions with pricing.

## Endpoints
- **REST API (1-5 credits by mode, read-only, $0 on failures):** `POST https://suprsonic.ai/v1/domains` with `{"mode":"check-availability","domains":["example.ai","example.dev"]}` and `Authorization: Bearer $SUPRSONIC_API_KEY`.
- **Keyless x402 / Stripe MPP ($0.01/call):** `POST https://suprsonic.ai/api/pay/domains`.
- **Browser UI:** https://suprsonic.ai/domain-checker
- **Free 25 credits (no card):** https://suprsonic.ai/get-api-key
