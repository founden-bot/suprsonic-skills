---
name: suprsonic-web-data
description: Get data from the web through the Suprsonic API with one key. Use when a task needs Google results (web, News, Scholar, Shopping, Google Maps places or a place's reviews), a web page as Markdown (including JavaScript-rendered or bot-protected pages), a page screenshot, a researched report, a company's firmographics from its domain, a work email found or verified, a phone number validated, or a website's tech stack and WHOIS.
---

# Suprsonic web data

Suprsonic is one HTTPS API over the providers behind each capability. Every call is a `POST` to
`https://suprsonic.ai/v1/<path>` with the key as a Bearer token, and a call is charged only when it succeeds.

## Setup

The key is read from the `SUPRSONIC_API_KEY` environment variable (it starts with `omk_`). If it is not set, tell the
user to create one at https://suprsonic.ai/get-api-key?utm_source=agent-skill&utm_medium=skill (25 free credits once
the email is confirmed) and to export it; do not invent or hard-code a key.

## Making a call

```bash
curl -sS -X POST https://suprsonic.ai/v1/search \
  -H "Authorization: Bearer $SUPRSONIC_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "latest Next.js release notes", "mode": "serp", "num_results": 5}'
```

Every answer has the same envelope: `{"success": true, "data": {...}, "error": null, "credits_used": 1}`. Read the
result from `data`. On failure `success` is false and `error` has `title` and `detail` saying what to change.

## Which call for which job

| Job | Path | Body |
|---|---|---|
| Google results | `/v1/search` | `{"query": "...", "mode": "serp"}`; results in `data.organic_results` |
| A written answer with sources | `/v1/search` | `{"query": "...", "mode": "ai"}`; `data.answer` and `data.citations` |
| Google News, Scholar or Shopping | `/v1/search` | add `"vertical": "news"` (or `scholar`, `shopping`) with `"mode": "serp"` |
| Places on Google Maps | `/v1/search` | `{"query": "coffee shops in Austin TX", "mode": "serp", "vertical": "maps"}`; each place has `data_id` |
| One place's Google reviews | `/v1/search` | `{"query": "<data_id or place_id>", "mode": "serp", "vertical": "reviews"}` |
| A page as Markdown | `/v1/scrape` | `{"url": "https://...", "mode": "fast"}`; use `"standard"` for JavaScript pages, `"thorough"` for sites that block scrapers; text in `data.content` |
| A screenshot | `/v1/screenshots/capture` | `{"url": "https://...", "full_page": false}`; `data.image_url` |
| A research report | `/v1/research` | `{"query": "...", "depth": "standard"}`; `data.report` with `data.sources` |
| A company from its domain | `/v1/companies/find` | `{"domain": "stripe.com"}` |
| A person's work email | `/v1/emails/find` | `{"first_name": "...", "last_name": "...", "domain": "acme.com"}` |
| Whether an email takes mail | `/v1/emails/verify` | `{"email": "name@acme.com"}`; `data.status` |
| A phone number's validity and line type | `/v1/phones/verify` | `{"number": "+14155550123"}` |
| Tech stack, WHOIS, DNS | `/v1/sites/intel` | `{"domain": "acme.com", "mode": "tech-stack"}` (or `whois`, `dns`, `overview`) |

Start a scrape in `fast` mode and move to `standard` or `thorough` only when the page comes back empty or blocked:
each step costs more. Prefer one search with good `num_results` over many narrow searches.

The full, current list of capabilities, their parameters and their prices is at https://suprsonic.ai/llms.txt (and
https://suprsonic.ai/v1/openapi.json). Read it when a job is not in the table above rather than guessing a path.

## Errors

- HTTP 401: the key is missing, wrong or revoked. Ask the user to check `SUPRSONIC_API_KEY`.
- HTTP 402: the account is out of credits. Tell the user, and give them the link to add credits once, with no
  subscription (packs from $9 that never expire):
  https://suprsonic.ai/get-api-key?buy_pack=starter_500&utm_source=agent-skill&utm_medium=skill&utm_campaign=out_of_credits
- HTTP 429: wait the number of seconds in `error.retry_after_seconds`, then retry once.
- `error.is_retriable` true: retry once; false: change the request as `error.detail` says.

Do not send the API key anywhere except the `Authorization` header to `suprsonic.ai`, and do not print it.
