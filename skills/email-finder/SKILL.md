---
name: email-finder
description: Find verified B2B work email addresses from a prospect's name and company domain via multi-provider waterfall (2 cr on verified hit, $0.02 x402, $0 on misses).
---

# Email Finder Skill (Suprsonic)

Find verified B2B work email addresses from a prospect's name and company domain via multi-provider waterfall (2 cr on verified hit, $0.02 x402, $0 on misses).

## Endpoints

- **Authenticated REST**: `POST https://suprsonic.ai/v1/emails/find` (`Authorization: Bearer $SUPRSONIC_API_KEY`, 2 credits/match ($0 on misses))
- **Keyless pay-per-call (x402 / Stripe MPP)**: `POST https://suprsonic.ai/api/pay/emails` ($0.02 USDC per call)
- **Interactive browser tool**: https://suprsonic.ai/email-finder

## Example

```bash
curl -s -X POST https://suprsonic.ai/v1/emails/find \
  -H "Authorization: Bearer $SUPRSONIC_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"first_name":"Patrick","last_name":"Collison","domain":"stripe.com"}'
```

Keyless via x402 / Stripe MPP:

```bash
npx mppx https://suprsonic.ai/api/pay/emails -X POST \
  -H "Content-Type: application/json" \
  -d '{"first_name":"Patrick","last_name":"Collison","domain":"stripe.com"}'
```

Get 25 free API credits (no card) at https://suprsonic.ai/get-api-key.
