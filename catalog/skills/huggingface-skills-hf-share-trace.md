# hf-share-trace

> Share or publish agent session traces to Hugging Face Hub (natively renders Claude Code, Codex, Pi, OpenClaw, Factory Droid, Hermes, Harbor ATIF, OpenRouter Broadcast, and STS-Format JSONL). Use only when the user asks to share, upload, or export a session or agent trace to Hugging Face.

| | |
|---|---|
| **ID** | `huggingface/skills:hf-share-trace` |
| **Pack** | Productivity & Automation (also: AI / ML Engineering) |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [huggingface/skills](https://github.com/huggingface/skills) |
| **License** | Apache-2.0 |
| **Size** | 37 lines in SKILL.md, 1 file(s) |

## When to use it

- Use only when the user asks to share, upload, or export a session or agent trace to Hugging Face.

## What it says up front

> Check authentication with `hf_whoami` first. If signed out, or if `create_repo` / `hf_fs_write` are unavailable, tell the user to create a free account at https://hf.co/join (if needed) and reconnect with Hugging Face sign-in (`?login`) granting repository write/contribute permissions (`contribute-r

## How it is structured

The skill's own section headings, in order:

- 1. Locate a Native Trace or Build `STS-Format`
- 2. Upload & Return the Viewer URL

## What it bundles

- Just the SKILL.md (instructions only, no scripts).

## Permissions and risk notes

- Declares no pre-approved tools; Claude asks as usual.

## Related skills

- [affaan-m/ECC:token-card](affaan-m-ecc-token-card.md) - Render a token-usage stat card from local Claude Code, Codex, Gemini CLI, and OpenCode session logs and commit
- [huggingface/skills:hf-space-static](huggingface-skills-hf-space-static.md) - Publish or update a static HTML/CSS/JS website, report, or browser artifact on Hugging Face Spaces. Use only w
- [affaan-m/ECC:autonomous-agent-harness](affaan-m-ecc-autonomous-agent-harness.md) - Transform Claude Code into a fully autonomous agent system with persistent memory, scheduled operations, compu
- [anthropics/claude-plugins-official:example-skill](anthropics-claude-plugins-official-example-skill.md) - This skill should be used when the user asks to "demonstrate skills", "show skill format", "create a skill tem

## Invoke / install

- Invoke: `/huggingface/skills:hf-share-trace`
- Install: `python skills/skill-vetter/scripts/install.py huggingface/skills --path mcp-skills/legacy/hf-share-trace --commit b6c2970abe68217cdca8236c92c1cb82cbb1b0c7 --expect-tree 142083445569fdda665fb355491d0f88baf67512e50b3e6613823168039284ab --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
