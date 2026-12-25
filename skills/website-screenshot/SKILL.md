---
name: website-screenshot
description: Capture full-page desktop or mobile PNG screenshots of any public URL with automatic Anchor Browser to Firecrawl failover (1 cr, $0.01 x402, $0 on failures).
---

# Website Screenshot Skill (Suprsonic)

Capture full-page desktop or mobile PNG screenshots of any public URL with automatic Anchor Browser to Firecrawl failover (1 cr, $0.01 x402, $0 on failures).

## Endpoints

- **Authenticated REST**: `POST https://suprsonic.ai/v1/screenshots/capture` (`Authorization: Bearer $SUPRSONIC_API_KEY`, 1 credit/capture ($0 on failures))
- **Keyless pay-per-call (x402 / Stripe MPP)**: `POST https://suprsonic.ai/api/pay/screenshot` ($0.01 USDC per call)
- **Interactive browser tool**: https://suprsonic.ai/website-screenshot

## Example

```bash
curl -s -X POST https://suprsonic.ai/v1/screenshots/capture \
  -H "Authorization: Bearer $SUPRSONIC_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://stripe.com/pricing","full_page":true,"viewport_width":1440}'
```

Keyless via x402 / Stripe MPP:

```bash
npx mppx https://suprsonic.ai/api/pay/screenshot -X POST \
  -H "Content-Type: application/json" \
  -d '{"url":"https://stripe.com/pricing","full_page":true,"viewport_width":1440}'
```

Get 25 free API credits (no card) at https://suprsonic.ai/get-api-key.
