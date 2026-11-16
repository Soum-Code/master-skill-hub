# gemini-api-dev

> Use this skill when writing code that calls the Gemini API for text generation, multi-turn chat, multimodal understanding, image generation, video generation, speech generation (TTS), voice design, voice replication, streaming responses, background research tasks, function calling, structured output, calibrated decisions (yes/no, choice, rubric scoring), or migrating from the old generateContent API. Covers SDK usage and best practices for Gemini models and agents in Python and TypeScript.

| | |
|---|---|
| **ID** | `google-gemini/gemini-skills:gemini-api-dev` |
| **Pack** | Software Development |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) |
| **License** | Apache-2.0 |
| **Size** | 505 lines in SKILL.md, 2 file(s) |

## When to use it

- Use this skill when writing code that calls the Gemini API for text generation, multi-turn chat, multimodal understanding, image generation, video generation, speech generation (TTS), voice design, voice replication, streaming responses, background research ta.

## What it says up front

> The SDK provides convenience properties on the `Interaction` response object to simplify common access patterns:

## How it is structured

The skill's own section headings, in order:

- Critical Rules (Always Apply)
  - Current Models (Use These)
  - Current Agents
  - Current SDKs
- Important Additional Notes
- Quick Start
  - Python
  - JavaScript/TypeScript
- Response Helpers
- Stateful Conversation
  - Python
  - JavaScript/TypeScript
- Deep Research Agent
  - Python
  - JavaScript/TypeScript
- Managed Agents
  - Antigravity Agent
  - Custom Agents
- Streaming
  - Python
  - JavaScript/TypeScript
- Decisions API
  - Python
  - JavaScript/TypeScript
- Documentation Pages
- Data Model
  - Step Types
  - Content types (inside `content` array on `model_output` and `user_input` steps)
  - Streaming Event Types
  - Delta Types

## What it bundles

- reference docs: `references/migration.md`

## Permissions and risk notes

- Declares no pre-approved tools; Claude asks as usual.

## Related skills

- [google-gemini/gemini-skills:gemini-live-api-dev](google-gemini-gemini-skills-gemini-live-api-dev.md) - Use this skill when building real-time, bidirectional streaming applications with the Gemini Live API, or migr
- [microsoft/skills:podcast-generation](microsoft-skills-podcast-generation.md) - Generate AI-powered podcast-style audio narratives using Azure OpenAI's GPT Realtime Mini model via WebSocket.
- [google-gemini/gemini-skills:gemini-omni-flash-api](google-gemini-gemini-skills-gemini-omni-flash-api.md) - Use this skill for generative video editing, text-to-video, image- and video-referenced video generation, firs
- [claude-api](claude-api.md) - Reference for the Claude API and Anthropic SDKs - model ids, pricing, streaming, tool use, MCP, agents, prompt

## Invoke / install

- Invoke: `/google-gemini/gemini-skills:gemini-api-dev`
- Install: `python skills/skill-vetter/scripts/install.py google-gemini/gemini-skills --path skills/gemini-api-dev --commit 87fb0173d36fea4f87de4c3fbd0678cf929c0588 --expect-tree 378d31454158b72459126e970ff58e07aa2915663321635b78986fc52864ce45 --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
