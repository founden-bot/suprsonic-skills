---
name: sound-effects
description: Generate custom sound effects, UI chimes, foley, and ambient audio loops (0.5s to 22s) as MP3 or PCM via Suprsonic API or keyless x402 ($0.04/call).
---

# AI Sound Effects & Foley Skill (Suprsonic)

Use this skill when the user wants custom SFX, UI sounds, foley, or ambient loops generated from a text prompt.

## Endpoints
- **REST API (4 credits/sound, $0 on failures):** `POST https://suprsonic.ai/v1/sounds/generate` with `{"prompt":"...","duration_seconds":3}` and `Authorization: Bearer $SUPRSONIC_API_KEY`.
- **Keyless x402 / Stripe MPP ($0.04/call):** `POST https://suprsonic.ai/api/pay/sound-generate`.
- **Browser UI:** https://suprsonic.ai/sound-effects-generator
- **Free 25 credits (no card):** https://suprsonic.ai/get-api-key
