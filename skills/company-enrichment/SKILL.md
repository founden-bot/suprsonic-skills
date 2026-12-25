---
name: company-enrichment
description: Enrich any company domain into structured firmographics (industry, headcount, revenue, HQ, founded year, LinkedIn) and live brand identity (3 cr, $10/1k balance, $0.03 x402, $0 misses).
---

# Company Enrichment Skill (Suprsonic)

Enrich any company domain into structured firmographics (industry, headcount, revenue, HQ, founded year, LinkedIn) and live brand identity (3 cr, $10/1k balance, $0.03 x402, $0 misses).

## Endpoints

- **Authenticated REST**: `POST https://suprsonic.ai/v1/companies/find` (`Authorization: Bearer $SUPRSONIC_API_KEY`, 3 credits/company ($10/1k balance, $0 on misses))
- **Keyless pay-per-call (x402 / Stripe MPP)**: `POST https://suprsonic.ai/api/pay/companies` ($0.03 USDC per call)
- **Interactive browser tool**: https://suprsonic.ai/company-enrichment

## Example

```bash
curl -s -X POST https://suprsonic.ai/v1/companies/find \
  -H "Authorization: Bearer $SUPRSONIC_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"domain":"stripe.com"}'
```

Keyless via x402 / Stripe MPP:

```bash
npx mppx https://suprsonic.ai/api/pay/companies -X POST \
  -H "Content-Type: application/json" \
  -d '{"domain":"stripe.com"}'
```

Get 25 free API credits (no card) at https://suprsonic.ai/get-api-key.
