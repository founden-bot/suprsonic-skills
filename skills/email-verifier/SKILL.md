---
name: email-verifier
description: Verify email deliverability (MX, SPF, DMARC, disposable, role-account, catch-all, and live SMTP check) before sending outreach (1 cr, $6/1k balance, $0.01 x402).
---

# Email Verifier Skill (Suprsonic)

Verify email deliverability (MX, SPF, DMARC, disposable, role-account, catch-all, and live SMTP check) before sending outreach (1 cr, $6/1k balance, $0.01 x402).

## Endpoints

- **Authenticated REST**: `POST https://suprsonic.ai/v1/emails/verify` (`Authorization: Bearer $SUPRSONIC_API_KEY`, 1 credit/email ($6/1k balance))
- **Keyless pay-per-call (x402 / Stripe MPP)**: `POST https://suprsonic.ai/api/pay/email-verify` ($0.01 USDC per call)
- **Interactive browser tool**: https://suprsonic.ai/email-verifier

## Example

```bash
curl -s -X POST https://suprsonic.ai/v1/emails/verify \
  -H "Authorization: Bearer $SUPRSONIC_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"email":"press@stripe.com"}'
```

Keyless via x402 / Stripe MPP:

```bash
npx mppx https://suprsonic.ai/api/pay/email-verify -X POST \
  -H "Content-Type: application/json" \
  -d '{"email":"press@stripe.com"}'
```

Get 25 free API credits (no card) at https://suprsonic.ai/get-api-key.
