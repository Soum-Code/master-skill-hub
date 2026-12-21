# genie-4-live-world

> Use this skill when building real-time interactive world generation and simulation apps with Genie 4 (models/genie-4) over the Live Interactions API (interactions.connect via WebRTC or WebSocket), or migrating early-access raw WebRTC/WebSocket world-model prototypes to the google-genai and @google/genai SDKs. Covers ephemeral auth tokens (interactions.auth_tokens / interactions.authTokens), world_setup initialization from text and/or reference images, keyboard and action controls (user_action), mid-session prompt steering, continuous 16:9 24 fps video + 48 kHz stereo audio streaming, and session lifecycle (complete vs detach). Don't use for clip-based video generation (use gemini-omni-flash-api) or conversational voice Live API (use gemini-live-api-dev).

| | |
|---|---|
| **ID** | `google-gemini/gemini-skills:genie-4-live-world` |
| **Pack** | Creative & Media (also: Software Development, AI / ML Engineering, Claude / Skills / Plugin Tooling) |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) |
| **License** | Apache-2.0 |
| **Size** | 438 lines in SKILL.md, 1 file(s) |

## When to use it

- Use this skill when building real-time interactive world generation and simulation apps with Genie 4 (models/genie-4) over the Live Interactions API (interactions.connect via WebRTC or WebSocket), or migrating early-access raw WebRTC/WebSocket world-model prot.

## What it says up front

> `conn.receive()` streams continuously across generation steps until `interaction.completed`, `interaction.canceled`, or `conn.detach()` — **do not wrap `conn.receive()` in an outer `while True:` loop**.

## How it is structured

The skill's own section headings, in order:

- Overview
  - Model Specifications & Hard Constraints
- SDKs & Transports
- Ephemeral Auth Tokens (Browser Security)
- Quickstart: Browser WebRTC + Backend Token (`@google/genai`)
  - 1. Backend Endpoint (Node.js / TypeScript)
  - 2. Browser Client (WebRTC Media + DataChannel Controls)
- Quickstart: Python Async WebSocket (`google-genai`)
- JavaScript / TypeScript WebSocket Fallback
- Wire Protocol & Controls Reference
  - 1. `world_setup` (Mandatory First Client Event)
  - 2. `user_action` (Real-Time Controls)
  - 3. Mid-Session `input` Steering & Dialogue
  - 4. Connection Lifecycle & Errors
- Migrating Early-Access Prototypes to `models/genie-4`
- Documentation Lookup
  - When MCP is Installed (Preferred)
  - When MCP is NOT Installed (Fallback)

## What it bundles

- Just the SKILL.md (instructions only, no scripts).

## Permissions and risk notes

- Declares no pre-approved tools; Claude asks as usual.

## Related skills

- [google-gemini/gemini-skills:gemini-live-api-dev](google-gemini-gemini-skills-gemini-live-api-dev.md) - Use this skill when building real-time, bidirectional audio/video streaming applications with Gemini Live 1 (g
- [google-gemini/gemini-skills:gemini-omni-flash-api](google-gemini-gemini-skills-gemini-omni-flash-api.md) - Use this skill for generative video editing, text-to-video, image- and video-referenced video generation, firs
- [google-gemini/gemini-skills:gemini-api-dev](google-gemini-gemini-skills-gemini-api-dev.md) - Use this skill when writing code that calls the Gemini API for text generation, multi-turn chat, multimodal un
- [microsoft/skills:podcast-generation](microsoft-skills-podcast-generation.md) - Generate AI-powered podcast-style audio narratives using Azure OpenAI's GPT Realtime Mini model via WebSocket.

## Invoke / install

- Invoke: `/google-gemini/gemini-skills:genie-4-live-world`
- Install: `python skills/skill-vetter/scripts/install.py google-gemini/gemini-skills --path skills/genie-4-live-world --commit f4f25e3c8b55af599231b0a00f97dfd56d031cb2 --expect-tree 74ed75d1058637b5ea4b35059fde4c3500806d4be4b90af193e0f9bfaad255d9 --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
