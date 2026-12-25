---
name: website-tech-stack
description: Detect a website's CMS, frontend frameworks, analytics, payment stack, WHOIS, DNS, SPF/DMARC, and SSL metadata ($2/1k balance, 2 cr, $0.01 x402).
---

# Website Tech Stack Skill (Suprsonic)

Detect a website's CMS, frontend frameworks, analytics, payment stack, WHOIS, DNS, SPF/DMARC, and SSL metadata ($2/1k balance, 2 cr, $0.01 x402).

## Endpoints

- **Authenticated REST**: `POST https://suprsonic.ai/v1/sites/intel` (`Authorization: Bearer $SUPRSONIC_API_KEY`, 2 credits/domain ($2/1k balance))
- **Keyless pay-per-call (x402 / Stripe MPP)**: `POST https://suprsonic.ai/api/pay/site-intel` ($0.01 USDC per call)
- **Interactive browser tool**: https://suprsonic.ai/website-tech-stack

## Example

```bash
curl -s -X POST https://suprsonic.ai/v1/sites/intel \
  -H "Authorization: Bearer $SUPRSONIC_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"domain":"linear.app"}'
```

Keyless via x402 / Stripe MPP:

```bash
npx mppx https://suprsonic.ai/api/pay/site-intel -X POST \
  -H "Content-Type: application/json" \
  -d '{"domain":"linear.app"}'
```

Get 25 free API credits (no card) at https://suprsonic.ai/get-api-key.
