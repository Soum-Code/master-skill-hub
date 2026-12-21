# gemini-live-api-dev

> Use this skill when building real-time, bidirectional audio/video streaming applications with Gemini Live 1 (gemini-live-1), Gemini Live Duplex 1 (gemini-live-duplex-1), and the Live Interactions API (WebRTC and WebSocket on v1beta), or BidiGenerateContent WebSocket apps with gemini-live-1, gemini-4-live (Free tier / history seeding), gemini-4-live-translate, and gemini-transcribe-live-1, or migrating legacy Live models (2.0/2.5/3.1/3.5/3.8). Covers interaction-scoped ephemeral auth tokens, WebRTC media tracks and DataChannel events, 2,000+ preset voices (default Fola), Tier 3 voice replication, thinking_level casing, VAD, async tools, reconnection, Duplex behavior tuning, pricing, rate limits, live translation, and live transcription. SDKs covered - google-genai (Python >= 3.7.0), @google/genai (TypeScript/JavaScript >= 3.7.0).

| | |
|---|---|
| **ID** | `google-gemini/gemini-skills:gemini-live-api-dev` |
| **Pack** | Software Development |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) |
| **License** | Apache-2.0 |
| **Size** | 453 lines in SKILL.md, 2 file(s) |

## When to use it

- Use this skill when building real-time, bidirectional audio/video streaming applications with Gemini Live 1 (gemini-live-1), Gemini Live Duplex 1 (gemini-live-duplex-1), and the Live Interactions API (WebRTC and WebSocket on v1beta), or BidiGenerateContent Web.

## What it says up front

> Build real-time, low-latency voice and video applications over two `v1beta` streaming surfaces:

## How it is structured

The skill's own section headings, in order:

- Overview
- Models & Routing
- SDKs & `v1beta` Pinning
- Live Interactions API (`v1beta` — Recommended)
  - Quick Start: Python (`google-genai >= 3.7.0`)
  - Quick Start: TypeScript / JavaScript (`@google/genai >= 3.7.0`)
  - REST & WebSocket Endpoints (`https://generativelanguage.googleapis.com/v1beta`)
  - Configuration Schema (`generation_config` & `tools`)
  - Wire Events Reference
  - Critical Client Rules for Gemini Live Duplex 1 (`gemini-live-duplex-1`)
  - Tuning Duplex Behavior (Backchannel & Interruption Knobs)
- Pricing & Rate Limits (Paid Tier)
- `BidiGenerateContent` WebSocket API (`v1beta`)
  - Partner Integrations (`BidiGenerateContent`)
  - Audio Formats (`BidiGenerateContent`)
  - Quick Start (`BidiGenerateContent` with `gemini-live-1`)
  - `BidiGenerateContent` Turn Signals, Tool Cancellation, Proactivity & Timeouts
- Live Translation (`gemini-4-live-translate`)
- Live Streaming Transcription (`gemini-transcribe-live-1`)
- Invalid / Deprecated Fields & Current Limitations
- Best Practices
- Upgrading & Migration
- Documentation Lookup
  - When MCP is Installed (Preferred)
  - When MCP is NOT Installed (Fallback)
- Supported Languages

## What it bundles

- reference docs: `references/migration.md`

## Permissions and risk notes

- Declares no pre-approved tools; Claude asks as usual.

## Related skills

- [google-gemini/gemini-skills:genie-4-live-world](google-gemini-gemini-skills-genie-4-live-world.md) - Use this skill when building real-time interactive world generation and simulation apps with Genie 4 (models/g
- [google-gemini/gemini-skills:gemini-api-dev](google-gemini-gemini-skills-gemini-api-dev.md) - Use this skill when writing code that calls the Gemini API for text generation, multi-turn chat, multimodal un
- [microsoft/skills:azure-ai-voicelive-dotnet](microsoft-skills-azure-ai-voicelive-dotnet.md) - Azure AI Voice Live SDK for .NET. Build real-time voice AI applications with bidirectional WebSocket communica
- [affaan-m/ECC:videodb](affaan-m-ecc-videodb.md) - Ingest, index, search, edit, and monitor video and audio with the VideoDB Python SDK — upload from files, URLs

## Invoke / install

- Invoke: `/google-gemini/gemini-skills:gemini-live-api-dev`
- Install: `python skills/skill-vetter/scripts/install.py google-gemini/gemini-skills --path skills/gemini-live-api-dev --commit f4f25e3c8b55af599231b0a00f97dfd56d031cb2 --expect-tree 0cc60cc5cbd6ec152931e3b3781e92d492203ddeedd6fddcf7969df0f153a67e --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
