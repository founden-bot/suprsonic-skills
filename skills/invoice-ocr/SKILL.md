---
name: invoice-ocr
description: Parse invoice PDFs and receipt images into structured JSON/CSV (supplier, customer, invoice number, dates, currency, tax, totals, and line items) via Suprsonic API or keyless x402 ($0.03/call).
---

# Invoice & Receipt OCR Skill (Suprsonic)

Use this skill when the user needs structured accounting fields or line items extracted from an invoice PDF or receipt photo.

## Endpoints
- **REST API (3 credits/doc, $0 on failures):** `POST https://suprsonic.ai/v1/invoices/parse` with `{"document_url":"https://example.com/invoice.pdf"}` and `Authorization: Bearer $SUPRSONIC_API_KEY`.
- **Keyless x402 / Stripe MPP ($0.03/call):** `POST https://suprsonic.ai/api/pay/invoice-parse`.
- **Browser UI (Summary + Line Items CSV/JSON):** https://suprsonic.ai/invoice-parser
- **Free 25 credits (no card):** https://suprsonic.ai/get-api-key
