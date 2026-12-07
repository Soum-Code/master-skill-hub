# gemini-live-api-dev

> Use this skill when building real-time, bidirectional streaming applications with the Gemini Live API, or migrating legacy Live models (2.0/2.5/3.1/3.8) to Gemini 4 Live and Gemini 4 Live Translate. Covers WebSocket-based audio/video/text streaming, Proactive Video, mid-session context updates, 2,000+ preset voices, voice activity detection (VAD), background reasoning, asynchronous function calling, session management, ephemeral tokens, live transcription, and live translation. SDKs covered - google-genai (Python), @google/genai (JavaScript/TypeScript).

| | |
|---|---|
| **ID** | `google-gemini/gemini-skills:gemini-live-api-dev` |
| **Pack** | Software Development |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) |
| **License** | Apache-2.0 |
| **Size** | 481 lines in SKILL.md, 2 file(s) |

## When to use it

- Use this skill when building real-time, bidirectional streaming applications with the Gemini Live API, or migrating legacy Live models (2.0/2.5/3.1/3.8) to Gemini 4 Live and Gemini 4 Live Translate.

## What it says up front

> The Live API enables **low-latency, real-time voice and video interactions** with Gemini over WebSockets. It processes continuous streams of audio, video, or text to deliver immediate, human-like spoken responses and background reasoning.

## How it is structured

The skill's own section headings, in order:

- Overview
- Models
  - Current Models (Use These)
- SDKs
- Partner Integrations
- Audio Formats
- Quick Start
  - Authentication
  - Connecting to the Live API
  - Sending Text
  - Sending Audio
  - Sending Video
  - Receiving Audio and Text
- Background Reasoning
- Gemini 4 Live Capabilities
  - Voices (`gemini-4-live`)
  - Proactive Video
  - Mid-Session Instruction & Tool Updates
  - Implicit Session Prefix Caching
- Live Translation (Gemini 4 Live Translate)
  - Model
  - Voices & Instructions
  - Configuration (`TranslationConfig`)
- Live Streaming Transcription (Gemini Live Transcribe)
  - Model
  - Modes
  - Python
  - JavaScript
  - Raw WebSockets
- Limitations

## What it bundles

- reference docs: `references/migration.md`

## Permissions and risk notes

- Declares no pre-approved tools; Claude asks as usual.

## Related skills

- [google-gemini/gemini-skills:genie-4-live-world](google-gemini-gemini-skills-genie-4-live-world.md) - Use this skill when building real-time interactive world generation and simulation apps with Genie 4 (models/g
- [google-gemini/gemini-skills:gemini-api-dev](google-gemini-gemini-skills-gemini-api-dev.md) - Use this skill when writing code that calls the Gemini API for text generation, multi-turn chat, multimodal un
- [microsoft/skills:azure-ai-voicelive-dotnet](microsoft-skills-azure-ai-voicelive-dotnet.md) - Azure AI Voice Live SDK for .NET. Build real-time voice AI applications with bidirectional WebSocket communica
- [microsoft/skills:podcast-generation](microsoft-skills-podcast-generation.md) - Generate AI-powered podcast-style audio narratives using Azure OpenAI's GPT Realtime Mini model via WebSocket.

## Invoke / install

- Invoke: `/google-gemini/gemini-skills:gemini-live-api-dev`
- Install: `python skills/skill-vetter/scripts/install.py google-gemini/gemini-skills --path skills/gemini-live-api-dev --commit 4f9ba8fd7796074d3818b8f4bd16891687e89c09 --expect-tree 9e40c2b7d04ab6e8ce7ef020838f2e1d895c7d0c202a52e350eb21939c9b820d --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
