---
name: background-removal
description: Remove backgrounds from product photos and portraits at full resolution (up to 25 MP) into transparent PNG, WebP, or JPG on white via Suprsonic API or keyless x402 ($0.02/call).
---

# Full-Resolution Background Removal Skill (Suprsonic)

Use this skill when the user wants to remove the background of an image URL cleanly into a transparent PNG, transparent WebP, or white-background JPG.

## Endpoints
- **REST API (2 credits/cutout, remove.bg + IS-Net failover, $0 on failures):** `POST https://suprsonic.ai/v1/images/remove-background` with `{"image_url":"https://example.com/photo.jpg","size":"auto","format":"png"}`.
- **Keyless x402 / Stripe MPP ($0.02/call):** `POST https://suprsonic.ai/api/pay/bg-remove`.
- **Browser UI:** https://suprsonic.ai/background-remover
- **Free 25 credits (no card):** https://suprsonic.ai/get-api-key
