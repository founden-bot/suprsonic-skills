---
name: json-extractor
description: Extract typed structured JSON from any public webpage URL or raw text using a plain-English prompt or JSON Schema via Suprsonic API or keyless x402 ($0.04/call).
---

# Structured JSON Extractor Skill (Suprsonic)

Use this skill when the user wants structured JSON fields extracted from a webpage URL or pasted text/HTML matching a prompt or JSON Schema.

## Endpoints
- **REST API (3 credits/call, $0 on failures):** `POST https://suprsonic.ai/v1/documents/extract` with `{"url":"https://stripe.com/pricing","extraction_prompt":"Extract pricing plans"}` and `Authorization: Bearer $SUPRSONIC_API_KEY`.
- **Keyless x402 / Stripe MPP ($0.04/call):** `POST https://suprsonic.ai/api/pay/documents`.
- **Browser UI:** https://suprsonic.ai/json-extractor
- **Free 25 credits (no card):** https://suprsonic.ai/get-api-key
