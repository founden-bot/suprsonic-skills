---
name: google-maps-leads
description: Extract structured Google Maps business leads (phone, website, address, rating, hours, coordinates, place_id/data_id) and paginate Google place reviews via Suprsonic API or keyless x402 ($0.01/call).
---

# Google Maps Leads & Reviews Skill (Suprsonic)

Use this skill when the user asks to find local businesses, scrape Google Maps listings, export leads to CSV/JSON, or pull Google customer reviews.

## Endpoints
- **Maps places (20 places/page, 2 credits, $6/1k balance):** `POST https://suprsonic.ai/v1/search` with `{"query":"coffee shops","mode":"serp","vertical":"maps","country":"us","location":"Austin, Texas, United States"}`
- **Paginate Maps:** pass `"page": 2` with the `"ll"` coordinate returned by page 1.
- **Place reviews (20 reviews/page, 1 credit, $3/1k balance):** `POST https://suprsonic.ai/v1/search` with `{"query":"<data_id or place_id>","mode":"serp","vertical":"reviews","sort_by":"newest"}` (paginate via `page_token`).
- **Keyless x402 / Stripe MPP ($0.01/call):** `POST https://suprsonic.ai/api/pay/google-maps` and `POST https://suprsonic.ai/api/pay/google-maps-reviews`.
- **Browser UI (CSV/JSON export):** https://suprsonic.ai/google-maps-scraper
- **Free 25 credits (no card):** https://suprsonic.ai/get-api-key
