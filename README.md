# Suprsonic agent skills


> **1-Click Editor MCP & Auto-Top-Up:** Connect Suprsonic's hosted OAuth MCP server (`https://suprsonic.ai/v1/mcp/connect`) in [Cursor](https://suprsonic.ai/mcp?client=cursor) or [VS Code](https://suprsonic.ai/mcp?client=vscode) on one pay-on-success balance (25 free credits, $0 on failed calls, optional single-checkout Auto-Top-Up on [suprsonic.ai/plans](https://suprsonic.ai/plans)).

Official [Agent Skills](https://agentskills.io) for [Suprsonic](https://suprsonic.ai/integrations?utm_source=github&utm_medium=skills&utm_campaign=readme), so Claude Code, Codex and other skill-aware agents know when and how to call the Suprsonic API.

## Try a public URL without a key

Give a coding assistant a documentation page and check a specific passage against the source. This example writes the Python documentation to a Markdown file. Look for `pairwise`, then replace the URL with a public page you use.

```sh
npx pi-web-to-markdown 'https://docs.python.org/3/library/itertools.html' > itertools.md
```

The [free preview](skills/url-to-markdown/SKILL.md) needs no credentials. It reads static HTML and flags incomplete output. [Install just this tool in Claude Code, Gemini CLI, Pi or Perplexity](https://github.com/founden-bot/pi-web-to-markdown) or [run a list of URLs in your browser](https://suprsonic.ai/batch?workflow=web-scrape&utm_source=agent-skill&utm_medium=readme).

## Pick videos to save with OpenClaw

Ask OpenClaw to list the first five videos in your public playlist, compare lengths and quote the two shortest as MP4s.
The listing costs one credit. You see the download price before you approve it. A free example in the
[OpenClaw skill](clawhub/suprsonic-video/SKILL.md) shows how two YouTube links can point to the same file.

Install directly from [ClawHub](https://clawhub.ai/suprsonic/skills/suprsonic-video):

```sh
clawhub install suprsonic/suprsonic-video
```

Or from this repository:

```sh
git clone --depth 1 https://github.com/founden-bot/suprsonic-skills.git
openclaw skills install ./suprsonic-skills/clawhub/suprsonic-video
```

[Get a key](https://suprsonic.ai/get-api-key?starter=video_download&utm_source=github&utm_medium=readme&utm_campaign=suprsonic_video)
and [connect the three video tools](clawhub/suprsonic-video/SKILL.md#connect-once).
The skill runs through Suprsonic's hosted MCP server. Only use videos you have permission to save.

## Available skills

| Skill | What it does |
|---|---|
| [`video-downloader`](skills/video-downloader/SKILL.md) | Downloads a video or its sound from YouTube, Shorts, TikTok, Instagram, Facebook, X or Vimeo: one link, a list, a playlist or a channel, as MP4, MP3 or M4A. Free on your own computer. On a server or in a sandbox YouTube refuses, one sign-in link brings the refused videos too ([where it works](https://suprsonic.ai/articles/yt-dlp-sign-in-to-confirm-youre-not-a-bot-server?utm_source=github&utm_medium=skills)). |
| [`async-video-download`](skills/async-video-download/SKILL.md) | Add MP4 or M4A downloads to a Node.js worker. Start a job, save its ID, then pick it up in a later request. Pause on low credit and resume after a refill. |
| [`watch-video`](skills/watch-video/SKILL.md) | Watches a YouTube, TikTok, Instagram, X or Facebook video from its link: time-stamped pictures and a time-stamped transcript, with no yt-dlp or ffmpeg to install ([how it works](https://suprsonic.ai/compare/watch-video-skill-without-yt-dlp-ffmpeg?utm_source=github&utm_medium=skills&utm_campaign=watch-video)) |
| [`video-transcript`](skills/video-transcript/SKILL.md) | Turns a YouTube, TikTok, Instagram, X or Facebook video, or an audio file, into its transcript with speakers and times, or an SRT or VTT file, from its link. No captions needed, and no yt-dlp or ffmpeg ([why captions libraries fail on servers](https://suprsonic.ai/compare/youtube-transcripts-blocked-on-cloud-servers?utm_source=github&utm_medium=skills&utm_campaign=video-transcript)) |
| [`video-ad-breakdown`](skills/video-ad-breakdown/SKILL.md) | Reverse-engineers a TikTok, Instagram Reels, YouTube or Facebook video ad into its hook, script, transcript, pacing, visual beats and scene-by-scene storyboard ([live tool](https://suprsonic.ai/ad-breakdown?utm_source=github&utm_medium=skills&utm_campaign=video-ad-breakdown)) |
| [`video-clip`](skills/video-clip/SKILL.md) | Cuts frame-accurate H.264 MP4 or MP3/M4A clips (`start_seconds` to `end_seconds`, up to 180 s) from YouTube, TikTok, Instagram, X or Facebook URLs without installing yt-dlp or ffmpeg ([online clipper](https://suprsonic.ai/video-clipper?utm_source=github&utm_medium=skills&utm_campaign=video-clip)) |
| [`video-subtitle`](skills/video-subtitle/SKILL.md) | Generates speaker-aware `.srt` and `.vtt` subtitle files from YouTube, TikTok, Instagram Reels, Facebook, X, or direct MP4/MP3/WAV URLs, even without captions ([online generator](https://suprsonic.ai/subtitle-generator?utm_source=github&utm_medium=skills&utm_campaign=video-subtitle)) |
| [`suprsonic-web-data`](skills/suprsonic-web-data/SKILL.md) | Google results (web, News, Scholar, Shopping, Maps places and reviews), web pages as Markdown (including JavaScript-rendered and bot-protected pages), screenshots, research reports, company firmographics, work email finding and verification, phone validation, tech stack and WHOIS |
| [`google-maps-leads`](skills/google-maps-leads/SKILL.md) | Extracts 20 structured Google Maps business listings per page (phone, website, address, rating, hours, coordinates, `place_id`/`data_id`) and paginates Google reviews ([live tool](https://suprsonic.ai/google-maps-scraper?utm_source=github&utm_medium=skills&utm_campaign=google-maps-leads)) |
| [`invoice-ocr`](skills/invoice-ocr/SKILL.md) | Parses invoice PDFs and receipt images into typed vendor, dates, currency, tax, totals, and line items with CSV/JSON export ([live tool](https://suprsonic.ai/invoice-parser?utm_source=github&utm_medium=skills&utm_campaign=invoice-ocr)) |
| [`background-removal`](skills/background-removal/SKILL.md) | Removes backgrounds from product photos and portraits at full resolution (up to 25 MP) into transparent PNG, WebP, or white-background JPG ([live tool](https://suprsonic.ai/background-remover?utm_source=github&utm_medium=skills&utm_campaign=background-removal)) |
| [`file-converter`](skills/file-converter/SKILL.md) | Converts 17 formats across 55+ pairs (PDF to Markdown/TXT/HTML/PNG, DOCX/HTML/Web/EPUB to PDF, XLSX/CSV to JSON, HEIC/SVG to PNG/WebP) ([live tool](https://suprsonic.ai/file-converter?utm_source=github&utm_medium=skills&utm_campaign=file-converter)) |
| [`json-extractor`](skills/json-extractor/SKILL.md) | Scrapes any public webpage URL or raw text directly into typed JSON matching a plain-English prompt or JSON Schema ([live tool](https://suprsonic.ai/json-extractor?utm_source=github&utm_medium=skills&utm_campaign=json-extractor)) |
| [`deep-research`](skills/deep-research/SKILL.md) | Autonomous multi-step web, news, and academic search, scraping, entity enrichment, and cited Markdown/JSON synthesis ([live tool](https://suprsonic.ai/deep-research?utm_source=github&utm_medium=skills&utm_campaign=deep-research)) |
| [`text-to-speech`](skills/text-to-speech/SKILL.md) | Natural MP3 & raw PCM speech synthesis across 105+ voices and 7 languages with Deepgram Aura-2 + ElevenLabs failover ([live tool](https://suprsonic.ai/text-to-speech?utm_source=github&utm_medium=skills&utm_campaign=text-to-speech)) |
| [`ai-image-generator`](skills/ai-image-generator/SKILL.md) | Generates grounded 512px to 4K imagery and reference-guided visuals returning base64 JSON ([live tool](https://suprsonic.ai/ai-image-generator?utm_source=github&utm_medium=skills&utm_campaign=ai-image-generator)) |
| [`sound-effects`](skills/sound-effects/SKILL.md) | Synthesizes custom sound effects, foley, UI chimes, and ambient loops (0.5s to 22s) as MP3 or PCM ([live tool](https://suprsonic.ai/sound-effects-generator?utm_source=github&utm_medium=skills&utm_campaign=sound-effects)) |
| [`domain-checker`](skills/domain-checker/SKILL.md) | Checks live bulk domain availability & registration prices for up to 50 domains, searches 50+ TLDs, or generates verified brandable domain ideas ([live tool](https://suprsonic.ai/domain-checker?utm_source=github&utm_medium=skills&utm_campaign=domain-checker)) |

## Install

```bash
npx skills add founden-bot/suprsonic-skills                             # full collection
npx skills add founden-bot/suprsonic-skills --skill video-downloader    # download videos from a link
npx skills add founden-bot/suprsonic-skills --skill async-video-download  # Node.js job queues
npx skills add founden-bot/suprsonic-skills --skill video-ad-breakdown  # video ad creative breakdowns
npx skills add founden-bot/suprsonic-skills --skill video-clip          # frame-accurate video clipping
npx skills add founden-bot/suprsonic-skills --skill video-subtitle      # SRT & WebVTT subtitle generation
npx skills add founden-bot/suprsonic-skills --skill video-transcript    # only transcripts and subtitles
npx skills add founden-bot/suprsonic-skills --skill watch-video         # only watching a video
```

In Claude Code, install the collection with one command.

```text
/plugin install suprsonic-web-data --marketplace founden-bot/suprsonic-skills
```

For authenticated calls, set `SUPRSONIC_API_KEY` (create one with 25 free credits at [suprsonic.ai/get-api-key](https://suprsonic.ai/get-api-key?utm_source=github&utm_medium=skills&utm_campaign=readme)). Calls are charged only when they succeed; credits are bought once, with no subscription, and are valid for 12 months: [$9 for 500](https://suprsonic.ai/get-api-key?buy_pack=starter_500&utm_source=github&utm_medium=skills&utm_campaign=readme), [$25 for 2,000](https://suprsonic.ai/get-api-key?buy_pack=builder_2000&utm_source=github&utm_medium=skills&utm_campaign=readme).

The web-data skill reads the current list of capabilities and prices from https://suprsonic.ai/llms.txt, so it stays right as the API grows. Contact: support@suprsonic.ai.

## Usage terms

Suprsonic API calls and outputs may be used inside your own products, apps, agents, and client workflows. Reselling raw API access is not permitted.

## Keyless Pay-Per-Call for Autonomous Agents (x402 & Stripe MPP)

Prefer zero signup and zero API keys for autonomous agents? All 28 core Suprsonic capabilities (video download & clipping, video watch, video ad creative breakdown, Google Search & Maps, JS web scrape, screenshots, B2B email/company enrichment, PDF/invoice extraction, TTS, transcription, images, background removal, and code execution) also accept instant per-call USDC payments at `$0.01-$0.18/call` over **x402 v2 (Base USDC, Coinbase CDP Bazaar)** and **Stripe MPP (Tempo USDC.e)** with settle-after-call protection (failed upstream calls are never settled):

```bash
npx mppx https://suprsonic.ai/api/pay/search -X POST -H "Content-Type: application/json" \
  -d '{"query": "latest AI agent frameworks", "mode": "serp"}'
```

Docs & machine discovery: [suprsonic.ai/pay-per-call](https://suprsonic.ai/pay-per-call) | [OpenAPI](https://suprsonic.ai/openapi.json) | [.well-known/x402](https://suprsonic.ai/.well-known/x402) | [llms.txt](https://suprsonic.ai/llms.txt)

Video & media pay-per-call routes live alongside search/scrape: `POST https://suprsonic.ai/api/pay/ad-breakdown` ($0.18), `POST https://suprsonic.ai/api/pay/video-watch` ($0.12), `POST https://suprsonic.ai/api/pay/video-download` ($0.08, optional `start_seconds`/`end_seconds` clipping), `POST https://suprsonic.ai/api/pay/subtitle` ($0.04), and `POST https://suprsonic.ai/api/pay/stt` ($0.03) via x402 (Base USDC) or Stripe MPP (Tempo USDC.e).

### Official Integrations & Agent Protocols
- **Official n8n Verified Community Node** (approved for n8n Cloud and self-hosted): search **Suprsonic** (`n8n-nodes-suprsonic`) in n8n or download ready-to-import workflow JSON blueprints at [suprsonic.ai/integrations/n8n](https://suprsonic.ai/integrations/n8n).
- **Official Make.com App** (approved and live across all Make zones): search **Suprsonic** in Make's scenario builder ([setup guide](https://suprsonic.ai/integrations/make)).
- **Remote MCP Server**: `https://suprsonic.ai/v1/mcp` (OAuth 2.1 / API key; Official MCP Registry: `ai.suprsonic/mcp`).
- **Keyless x402 / MPP MCP Server**: `POST https://suprsonic.ai/api/pay/mcp` (no signup or API key; `initialize` & `tools/list` free, unpaid `tools/call` returns HTTP 402 Base USDC / Tempo USDC.e).
- **A2A v0.3 Agent Endpoint**: `https://suprsonic.ai/a2a` (`/.well-known/agent-card.json`, verified on A2A Registry & Agentry).
- **28 Keyless HTTP 402 Endpoints**: `$0.01-$0.18/call` via x402 (Base USDC) and Stripe MPP ([catalog](https://suprsonic.ai/pay-per-call) | [x402 v2 Bazaar](https://suprsonic.ai/discovery/resources)).

## Independent 2026 API Benchmarks (Live Production Telemetry)

First-hand latency, completion rate, and cost-per-1,000 comparisons of Suprsonic alongside specialist APIs (updated December 2026):

- [Best Video Download APIs in 2026: YouTube, TikTok, X](https://suprsonic.ai/articles/best-video-download-apis-2026) ([API page](https://suprsonic.ai/apis/video-download))
- [How to Download YouTube, TikTok, Instagram, and Facebook Videos with an API (2026 Guide)](https://suprsonic.ai/articles/how-to-download-youtube-tiktok-facebook-videos-api-2026)
- [How to Scrape JavaScript & Anti-Bot Websites to Markdown (2026 Guide)](https://suprsonic.ai/articles/how-to-scrape-javascript-websites-to-markdown-api-2026)
- [How to Verify Emails in Real Time & Bulk with a Pay-As-You-Go API (2026 Guide)](https://suprsonic.ai/articles/how-to-verify-emails-with-pay-as-you-go-api-2026)
- [How to Search Google SERPs, News & Maps Places with a Pay-As-You-Go API (2026 Guide)](https://suprsonic.ai/articles/how-to-search-google-serps-and-maps-with-api-2026)
- [Best Pay-As-You-Go Email Verification APIs (2026)](https://suprsonic.ai/articles/best-pay-as-you-go-email-verification-apis-2026) (99.0% completion across 24,402 calls, $6/1K prepaid, [API page](https://suprsonic.ai/apis/email-verify))
- [Top 10 Screenshot APIs for AI Agents (2026)](https://suprsonic.ai/articles/top-10-screenshot-apis-for-ai-agents-2026) (96.8% completion, p50 4.9 s stealth failover, [API page](https://suprsonic.ai/apis/screenshot))
- [How to Screenshot Anti-Bot Protected Websites with an API (2026 Guide)](https://suprsonic.ai/articles/how-to-screenshot-anti-bot-protected-websites-api-2026)
- [Best Unified APIs for AI Agents in 2026 (One Key)](https://suprsonic.ai/articles/best-unified-apis-for-ai-agents-in-2026-one-key) (28 APIs + Hosted MCP + keyless x402)
- [Best Web Search APIs for AI Agents (2026)](https://suprsonic.ai/articles/best-web-search-apis-for-ai-agents-2026) ($3/1K Google SERP, 99.7% completion, [API page](https://suprsonic.ai/apis/search))
- [Top 10 Scraping APIs for AI Agents (2026)](https://suprsonic.ai/articles/top-10-scraping-apis-for-ai-agents-2026) ($1/1K Fast, $5/1K Standard JS, [API page](https://suprsonic.ai/apis/scrape))
| `people-enrichment` | Enrich LinkedIn URLs or name + company into structured career profiles (3 cr / $0.04 x402, $0 on misses) | [suprsonic.ai/people-enrichment](https://suprsonic.ai/people-enrichment) |
| `company-enrichment` | Enrich any company domain into structured firmographics (industry, headcount, revenue, HQ, founded year, LinkedIn) and live brand identity (3 cr, $10/1k balance, $0.03 x402, $0 misses). | [suprsonic.ai/company-enrichment](https://suprsonic.ai/company-enrichment) |
| `email-finder` | Find verified B2B work email addresses from a prospect's name and company domain via multi-provider waterfall (2 cr on verified hit, $0.02 x402, $0 on misses). | [suprsonic.ai/email-finder](https://suprsonic.ai/email-finder) |
| `email-verifier` | Verify email deliverability (MX, SPF, DMARC, disposable, role-account, catch-all, and live SMTP check) before sending outreach (1 cr, $6/1k balance, $0.01 x402). | [suprsonic.ai/email-verifier](https://suprsonic.ai/email-verifier) |
| `phone-validator` | Validate any international phone number into E.164 format, country, carrier, and line type (mobile/landline/VoIP) via REST or keyless x402 ($0.01). | [suprsonic.ai/phone-validator](https://suprsonic.ai/phone-validator) |
| `website-screenshot` | Capture full-page desktop or mobile PNG screenshots of any public URL with automatic Anchor Browser to Firecrawl failover (1 cr, $0.01 x402, $0 on failures). | [suprsonic.ai/website-screenshot](https://suprsonic.ai/website-screenshot) |
| `website-tech-stack` | Detect a website's CMS, frontend frameworks, analytics, payment stack, WHOIS, DNS, SPF/DMARC, and SSL metadata ($2/1k balance, 2 cr, $0.01 x402). | [suprsonic.ai/website-tech-stack](https://suprsonic.ai/website-tech-stack) |
| [`url-to-markdown`](skills/url-to-markdown/SKILL.md) | Preview one static page without a key, render JavaScript, or save a batch of docs. | [Try a URL](https://suprsonic.ai/url-to-markdown?utm_source=agent-skill&utm_medium=readme) |
| `audio-transcriber` | Transcribe any public YouTube, TikTok, Instagram, podcast, or direct MP3/WAV/M4A URL with speaker diarization and timestamps (3 cr per 10 min, $0.05 x402, $0 on failures). | [suprsonic.ai/audio-transcriber](https://suprsonic.ai/audio-transcriber) |

## Zero-Login Playground, Focused MCP Servers & Multi-Framework Starters

- **Try live without signing in:** [suprsonic.ai/playground](https://suprsonic.ai/playground?utm_source=github&utm_medium=suprsonic-skills)
- **Hosted Streamable HTTP MCP (all 29 tools):** `https://suprsonic.ai/v1/mcp` or focused endpoints `/v1/mcp/web`, `/v1/mcp/enrich`, `/v1/mcp/voice`, `/v1/mcp/video`, plus keyless x402 `/api/pay/mcp`
- **9-Framework Starter Cookbook (Vercel AI SDK, OpenAI Agents SDK, Google ADK, CrewAI, LangChain, PydanticAI, n8n):** [github.com/founden-bot/suprsonic-mcp-cookbook](https://github.com/founden-bot/suprsonic-mcp-cookbook)
- **Pricing ($0 on failed calls):** 25 free credits on email confirmation (no card) at [suprsonic.ai/get-api-key](https://suprsonic.ai/get-api-key?utm_source=github&utm_medium=suprsonic-skills), prepaid packs (valid for 12 months) from [$9 Starter Pack (500 credits)](https://suprsonic.ai/get-api-key?buy_pack=starter_500&utm_source=github&utm_medium=suprsonic-skills), Pro $29/mo (7-day / 300-credit free trial) at [suprsonic.ai/plans](https://suprsonic.ai/plans), or [$290 Pro Annual Pass (24,000 credits)](https://suprsonic.ai/get-api-key?buy_pack=annual_pro_290&utm_source=github&utm_medium=suprsonic-skills).

## Docker Hub Multi-Arch Suite, Interactive Playground & Self-Serve Packs

- **12 multi-arch (`linux/amd64` + `linux/arm64`) Docker Hub containers:** [`hub.docker.com/u/suprsonicai`](https://hub.docker.com/u/suprsonicai) (`mcp-server`, `yt-dlp-suprsonic`, `yt-dlp-api`, `youtube-dataset-downloader`, `youtube-transcript`, `video-ad-breakdown`, `video-clip`, `bulk-video-downloader`, `tiktok-downloader`, `instagram-reels-downloader`, `twitter-video-downloader`, and `facebook-video-downloader`)
- **Starter templates & `docker-compose.yml`:** [github.com/founden-bot/suprsonic-mcp-cookbook](https://github.com/founden-bot/suprsonic-mcp-cookbook) (`v0.5.0`)
- **Interactive API Playground (zero login):** [suprsonic.ai/playground](https://suprsonic.ai/playground?utm_source=github&utm_medium=readme)
- **Free API key (25 credits, no card) & prepaid Stripe packs ($0 on failed calls):** $9 Starter (500 cr), $29 Dev (2,500 cr), $99 Pro (9,000 cr), **$290 Pro Annual Pass (24,000 cr)** at [suprsonic.ai/plans](https://suprsonic.ai/plans?utm_source=github&utm_medium=readme)

## Q1 2027 Live Production Benchmark (Search, Scrape, Enrichment, Speech, Image)

Measured across 100,000+ live production calls (`2026-12-02` to `2027-01-01 UTC`, verifiable live via `curl -s https://suprsonic.ai/api/v1/reliability`; `5,257` failed calls in the last 7 days billed **`$0` / 0 credits**):

| Capability | Endpoint | 30-Day Success | p50 Latency | Credits / Call | Volume Balance Rate |
|---|---|---:|---:|---:|---|
| Google SERP Search | `POST /v1/search` (`serp`) | 99.9% | 1,236 ms | 1 | $3 / 1,000 calls |
| Web Scrape (Markdown) | `POST /v1/scrape` (`fast` / `standard`) | 86.5% / 85.2% | 1,975 ms / 2,047 ms | 1 / 2 | $1 / 1k or $5 / 1k |
| Company Enrichment | `POST /v1/companies/find` | 98.8% | 6,354 ms | 2 | $10 / 1,000 calls |
| Speech (TTS / STT) | `POST /v1/speech/synthesize` / `transcribe` | 97.4% / 96.9% | 3,179 ms / 606 ms | 2 | Credit packs / plans |
| AI Image Generation | `POST /v1/images/generate` | 100.0% | 8,004 ms | 1 to 5 | Credit packs / plans |

- **Copy-paste 5-API starter pipeline (Python & TypeScript):** [suprsonic-mcp-cookbook/starters/q1-2027-five-api-pipeline](https://github.com/founden-bot/suprsonic-mcp-cookbook/tree/main/starters/q1-2027-five-api-pipeline)
- **Zero-login live playground:** [suprsonic.ai/playground](https://suprsonic.ai/playground)
- **1-Click OAuth MCP Install:** [Install in Cursor](https://suprsonic.ai/mcp?client=cursor) | [Install in VS Code](https://suprsonic.ai/mcp?client=vscode) | [Claude Code & Codex](https://suprsonic.ai/mcp)
- **Funding & Auto-Top-Up:** 25 free credits on [suprsonic.ai/get-api-key](https://suprsonic.ai/get-api-key), prepaid Stripe packs from $9 (valid 12 months, optional Auto-Top-Up at 50 credits) on [suprsonic.ai/plans](https://suprsonic.ai/plans), or [Start 7-day Pro Trial ($0 today, 300 credits)](https://suprsonic.ai/app/subscription?plan=pro&sent_by=playground&screen_hint=signup). CLI refill: `npx suprsonic credits` / `suprsonic credits`.


## Developer & Creator Partner Program (Earn +500 Credits Per Paid Referral)

Building an n8n/Dify workflow template, open-source starter, MCP guide, or YouTube/TikTok developer tutorial with Suprsonic? Join the self-serve [Suprsonic Partner Program](https://suprsonic.ai/partners) (instant signup, zero manual review):

- **Your audience gets +250 bonus API credits** automatically on their first paid credit pack (starting at $9 for 500 + 250 = 750 credits) or first paid Pro subscription.
- **You earn +500 bonus API credits** automatically on every referred developer's first paid Stripe credit pack or Pro subscription (valid 12 months, no referral cap).
- Append `?sref=your-code` to any Suprsonic URL (`/mcp`, `/apis/video-download`, `/plans`, or `/`) with 90-day first-party attribution. Grab your instant link at [suprsonic.ai/partners](https://suprsonic.ai/partners).
