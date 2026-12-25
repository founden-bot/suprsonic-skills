---
name: ai-image-generator
description: Generate grounded photography, illustrations, and reference-guided images from 512px (1 cr) to 4K (5 cr) with base64 JSON output via Suprsonic API or keyless x402 ($0.04/call).
---

# AI Image Generator Skill (Suprsonic)

Use this skill when the user asks to generate product shots, editorial illustrations, or reference-guided images via API.

## Endpoints
- **REST API (1-5 credits by resolution, $0 on failures):** `POST https://suprsonic.ai/v1/images/generate` with `{"prompt":"...","aspect_ratio":"1:1","image_size":"1K"}` and `Authorization: Bearer $SUPRSONIC_API_KEY`.
- **Keyless x402 / Stripe MPP ($0.04/call):** `POST https://suprsonic.ai/api/pay/images`.
- **Browser UI:** https://suprsonic.ai/ai-image-generator
- **Free 25 credits (no card):** https://suprsonic.ai/get-api-key
