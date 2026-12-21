# poppy

> Join a browser that agent-browser controls to a Personal Agent Protocol Session with the experimental `agent-browser poppy join` command. Use when a site publishes `/.well-known/poppy.json` with `web.browser_session_endpoint` and you have an authorizer command for the user's Personal Agent, or when `poppy join` returns an error.

| | |
|---|---|
| **ID** | `vercel-labs/agent-browser:poppy` |
| **Pack** | Browser & Web Automation (also: Productivity & Automation) |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) |
| **License** | Apache-2.0 |
| **Size** | 61 lines in SKILL.md, 1 file(s) |

## When to use it

- Use when a site publishes `/.well-known/poppy.json` with `web.browser_session_endpoint` and you have an authorizer command for the user's Personal Agent, or when `poppy join` returns an error.

## What it says up front

> `agent-browser poppy join` is experimental. Its flags, output, and error codes can change between releases.

## How it is structured

The skill's own section headings, in order:

- Join
- Errors
- Safety

## What it bundles

- Just the SKILL.md (instructions only, no scripts).

## Permissions and risk notes

- Pre-approved tools: `Bash(agent-browser:*)`, `Bash(npx`, `agent-browser:*)`

## Related skills

- [agent-browser](agent-browser.md) - Fast browser automation CLI for AI agents (vercel-labs/agent-browser). Use when the user asks to interact with
- [vercel-labs/agent-browser:electron](vercel-labs-agent-browser-electron.md) - Automate Electron desktop apps (VS Code, Slack, Discord, Figma, Notion, Spotify, etc.) using agent-browser via
- [vercel-labs/agent-browser:webmcp-gen](vercel-labs-agent-browser-webmcp-gen.md) - Build and validate experimental WebMCP tools for an existing web page. Use when an agent needs to expose a sit
- [vercel-labs/agent-browser:vercel-sandbox](vercel-labs-agent-browser-vercel-sandbox.md) - Run agent-browser + Chrome inside Vercel Sandbox microVMs for browser automation from any Vercel-deployed app.

## Invoke / install

- Invoke: `/vercel-labs/agent-browser:poppy`
- Install: `python skills/skill-vetter/scripts/install.py vercel-labs/agent-browser --path skill-data/poppy --commit 04a1760c08d130cb8d2da1073d1f9cb5a7b6503d --expect-tree 41cbc8262896f562c7cc3445a9b78d649d7f6df614adb9e5704025d9ecdfcf20 --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
