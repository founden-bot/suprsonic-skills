---
name: text-to-speech
description: Synthesize natural MP3 or raw linear16 PCM speech across 105+ voices and 7 languages with automatic Deepgram Aura-2 to ElevenLabs failover via Suprsonic API or keyless x402 ($0.03/call).
---

# Text-to-Speech Skill (Suprsonic)

Use this skill when the user needs voiceovers, narration, telephony audio, or spoken replies generated from text.

## Endpoints
- **REST API (2 credits/call up to 2,000 chars, $0 on failures):** `POST https://suprsonic.ai/v1/speech/synthesize` with `{"text":"...","voice_model":"aura-2-thalia-en","encoding":"mp3"}` and `Authorization: Bearer $SUPRSONIC_API_KEY`.
- **Keyless x402 / Stripe MPP ($0.03/call):** `POST https://suprsonic.ai/api/pay/tts`.
- **Browser UI:** https://suprsonic.ai/text-to-speech
- **Free 25 credits (no card):** https://suprsonic.ai/get-api-key
