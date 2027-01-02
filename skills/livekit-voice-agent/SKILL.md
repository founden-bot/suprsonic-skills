---
name: livekit-voice-agent
description: "Wire Suprsonic TTS, speaker-diarized transcription, YouTube/TikTok/Instagram video download and captions, live Google search, and Markdown scraping into LiveKit Agents on one API key. Use when building LiveKit voice or multimodal AI agents."
license: MIT
---

# LiveKit Agents + Suprsonic Voice, Video & Web Tools

Install the LiveKit Agents tool provider:

```bash
pip install "git+https://github.com/founden-bot/suprsonic-mcp-cookbook.git#subdirectory=packages/livekit-plugins-suprsonic"
export SUPRSONIC_API_KEY="omk_..."
```

Get 25 free credits (no card): https://suprsonic.ai/get-api-key?utm_source=skills_sh&utm_medium=livekit-voice-agent

## Usage

```python
from livekit.agents import Agent
from livekit_plugins_suprsonic import suprsonic_livekit_tools, SuprsonicVoiceClient, suprsonic_topup

tools = suprsonic_livekit_tools(only=["tts", "transcribe", "video_info", "search", "scrape"])
agent = Agent(instructions="Live voice research and media assistant.", tools=tools)

voice = SuprsonicVoiceClient()
audio = voice.speak("Your briefing is ready.", encoding="mp3")
```

## Refills & Hosted MCP

- Starter Pack ($9, 500 credits, valid 12 months): https://suprsonic.ai/get-api-key?buy_pack=starter_500&utm_source=skills_sh&utm_medium=livekit-voice-agent
- Programmatic top-up link: `suprsonic_topup("starter_500")`
- Hosted Voice MCP endpoint: `https://suprsonic.ai/v1/mcp/voice`
- Partner Referral Program (+500/+250 credits): https://suprsonic.ai/partners
