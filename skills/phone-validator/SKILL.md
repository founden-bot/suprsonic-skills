---
name: phone-validator
description: Validate any international phone number into E.164 format, country, carrier, and line type (mobile/landline/VoIP) via REST or keyless x402 ($0.01).
---

# Phone Validator Skill (Suprsonic)

Validate any international phone number into E.164 format, country, carrier, and line type (mobile/landline/VoIP) via REST or keyless x402 ($0.01).

## Endpoints

- **Authenticated REST**: `POST https://suprsonic.ai/v1/phones/verify` (`Authorization: Bearer $SUPRSONIC_API_KEY`, 3 credits/lookup (free live preview on suprsonic.ai/phone-validator))
- **Keyless pay-per-call (x402 / Stripe MPP)**: `POST https://suprsonic.ai/api/pay/phone-verify` ($0.01 USDC per call)
- **Interactive browser tool**: https://suprsonic.ai/phone-validator

## Example

```bash
curl -s -X POST https://suprsonic.ai/v1/phones/verify \
  -H "Authorization: Bearer $SUPRSONIC_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"phone":"+14155552671"}'
```

Keyless via x402 / Stripe MPP:

```bash
npx mppx https://suprsonic.ai/api/pay/phone-verify -X POST \
  -H "Content-Type: application/json" \
  -d '{"phone":"+14155552671"}'
```

Get 25 free API credits (no card) at https://suprsonic.ai/get-api-key.
