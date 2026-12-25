---
name: url-to-markdown
description: Scrape any public webpage or JS-rendered SPA into clean LLM-ready Markdown with optional stealth anti-bot mode (1 cr fast / $1 per 1k balance, $0.01 x402).
---

# Url To Markdown Skill (Suprsonic)

Scrape any public webpage or JS-rendered SPA into clean LLM-ready Markdown with optional stealth anti-bot mode (1 cr fast / $1 per 1k balance, $0.01 x402).

## Endpoints

- **Authenticated REST**: `POST https://suprsonic.ai/v1/scrape` (`Authorization: Bearer $SUPRSONIC_API_KEY`, 1 credit fast ($1/1k) / 2 cr render ($5/1k))
- **Keyless pay-per-call (x402 / Stripe MPP)**: `POST https://suprsonic.ai/api/pay/scrape` ($0.01 USDC per call)
- **Interactive browser tool**: https://suprsonic.ai/url-to-markdown

## Example

```bash
curl -s -X POST https://suprsonic.ai/v1/scrape \
  -H "Authorization: Bearer $SUPRSONIC_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://stripe.com/pricing","mode":"fast","main_content_only":true}'
```

Keyless via x402 / Stripe MPP:

```bash
npx mppx https://suprsonic.ai/api/pay/scrape -X POST \
  -H "Content-Type: application/json" \
  -d '{"url":"https://stripe.com/pricing","mode":"fast","main_content_only":true}'
```

Get 25 free API credits (no card) at https://suprsonic.ai/get-api-key.
