---
name: people-enrichment
description: Enrich a LinkedIn profile URL or person name + company into structured title, employer, career history, location, and skills via Suprsonic API (3 credits/match, $0.04 keyless x402, $0 on misses).
---

# People & LinkedIn Profile Enrichment Skill (Suprsonic)

Use this skill whenever an AI agent or workflow needs structured career data for a lead, candidate, speaker, or founder without browser extensions or LinkedIn session cookies.

## Endpoint

- **Authenticated REST**: `POST https://suprsonic.ai/v1/profiles/find` (`Authorization: Bearer $SUPRSONIC_API_KEY`, 3 credits per match, 0 credits on misses)
- **Keyless pay-per-call (x402 / Stripe MPP)**: `POST https://suprsonic.ai/api/pay/profiles` ($0.04 USDC per match)
- **Interactive browser tool (CSV/JSON bulk up to 25 leads)**: https://suprsonic.ai/people-enrichment

## Request (by LinkedIn URL or Name + Company)

```bash
curl -s -X POST https://suprsonic.ai/v1/profiles/find \
  -H "Authorization: Bearer $SUPRSONIC_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"first_name":"Patrick","last_name":"Collison","company":"Stripe","include_image":true}'
```

Or pass `linkedin_url` directly:

```bash
curl -s -X POST https://suprsonic.ai/v1/profiles/find \
  -H "Authorization: Bearer $SUPRSONIC_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"linkedin_url":"https://www.linkedin.com/in/patrickcollison"}'
```

## Response fields

Returns `full_name`, `headline`, `title`, `company`, `location`, `summary`, `experience[]`, `education[]`, `skills[]`, `profile_image_url`, and canonical `linkedin_url`.

## Pair with other Suprsonic B2B skills

- Find verified work email: `POST https://suprsonic.ai/v1/emails/find` (https://suprsonic.ai/email-finder)
- Enrich company firmographics: `POST https://suprsonic.ai/v1/companies/find` (https://suprsonic.ai/company-enrichment)
- Verify deliverability: `POST https://suprsonic.ai/v1/emails/verify` (https://suprsonic.ai/email-verifier)
