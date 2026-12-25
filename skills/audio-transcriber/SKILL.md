---
name: audio-transcriber
description: Transcribe any public YouTube, TikTok, Instagram, podcast, or direct MP3/WAV/M4A URL with speaker diarization and timestamps (3 cr per 10 min, $0.05 x402, $0 on failures).
---

# Audio Transcriber Skill (Suprsonic)

Transcribe any public YouTube, TikTok, Instagram, podcast, or direct MP3/WAV/M4A URL with speaker diarization and timestamps (3 cr per 10 min, $0.05 x402, $0 on failures).

## Endpoints

- **Authenticated REST**: `POST https://suprsonic.ai/v1/audio/transcribe` (`Authorization: Bearer $SUPRSONIC_API_KEY`, 3 credits per 10 min (+1 cr per extra 2 min, $0 on failures))
- **Keyless pay-per-call (x402 / Stripe MPP)**: `POST https://suprsonic.ai/api/pay/transcribe` ($0.05 USDC per call)
- **Interactive browser tool**: https://suprsonic.ai/audio-transcriber

## Example

```bash
curl -s -X POST https://suprsonic.ai/v1/audio/transcribe \
  -H "Authorization: Bearer $SUPRSONIC_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/podcast-episode.mp3","diarize":true}'
```

Keyless via x402 / Stripe MPP:

```bash
npx mppx https://suprsonic.ai/api/pay/transcribe -X POST \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/podcast-episode.mp3","diarize":true}'
```

Get 25 free API credits (no card) at https://suprsonic.ai/get-api-key.
