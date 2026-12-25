---
name: file-converter
description: Convert 17 file formats across 55+ pairs (PDF to Markdown/TXT/HTML/PNG, DOCX/HTML/Web/EPUB to PDF, XLSX/CSV to JSON/Markdown, HEIC/SVG to PNG/WebP) via Suprsonic API or keyless x402 ($0.02/call).
---

# Universal File Converter Skill (Suprsonic)

Use this skill when the user needs to convert PDFs to Markdown/images, Word or HTML files to PDF, spreadsheets (XLSX/CSV) to JSON/Markdown, or images between HEIC/PNG/JPG/WebP/SVG.

## Endpoints
- **REST API (2 credits/conversion, $0 on failures):** `POST https://suprsonic.ai/v1/files/convert` with `{"file_url":"https://example.com/report.pdf","source_format":"pdf","target_format":"md"}` and `Authorization: Bearer $SUPRSONIC_API_KEY`.
- **Keyless x402 / Stripe MPP ($0.02/call):** `POST https://suprsonic.ai/api/pay/file-convert`.
- **Browser UI:** https://suprsonic.ai/file-converter
- **Free 25 credits (no card):** https://suprsonic.ai/get-api-key
