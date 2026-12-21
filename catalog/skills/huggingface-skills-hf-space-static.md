# hf-space-static

> Publish or update a static HTML/CSS/JS website, report, or browser artifact on Hugging Face Spaces. Use only when the user asks to host, deploy, or update a static page or client-side web artifact on a Hugging Face Space.

| | |
|---|---|
| **ID** | `huggingface/skills:hf-space-static` |
| **Pack** | Web, Frontend & UI Design |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [huggingface/skills](https://github.com/huggingface/skills) |
| **License** | Apache-2.0 |
| **Size** | 21 lines in SKILL.md, 1 file(s) |

## When to use it

- Use only when the user asks to host, deploy, or update a static page or client-side web artifact on a Hugging Face Space.

## What it says up front

> Check authentication with `hf_whoami` first. If signed out, or if `create_repo` / `hf_fs_write` are unavailable, tell the user to create a free account at https://hf.co/join (if needed) and reconnect with Hugging Face sign-in (`?login`) granting repository write/contribute permissions (`contribute-r

## How it is structured

The skill's own section headings, in order:

- Publish & Verify

## What it bundles

- Just the SKILL.md (instructions only, no scripts).

## Permissions and risk notes

- Declares no pre-approved tools; Claude asks as usual.

## Related skills

- [huggingface/skills:hf-space-artifact](huggingface-skills-hf-space-artifact.md) - Create and publish a Hugging Face Space as a live, shareable artifact: dashboards, charts, interactive reports
- [openai/skills:netlify-deploy](openai-skills-netlify-deploy.md) - Deploy web projects to Netlify using the Netlify CLI (`npx netlify`). Use when the user asks to deploy, host, 
- [huggingface/skills:huggingface-spaces](huggingface-skills-huggingface-spaces.md) - Build, deploy, and maintain applications on Hugging Face Spaces — Gradio / Docker / Static SDKs, ZeroGPU and d
- [huggingface/skills:hf-share-trace](huggingface-skills-hf-share-trace.md) - Share or publish agent session traces to Hugging Face Hub (natively renders Claude Code, Codex, Pi, OpenClaw, 

## Invoke / install

- Invoke: `/huggingface/skills:hf-space-static`
- Install: `python skills/skill-vetter/scripts/install.py huggingface/skills --path mcp-skills/legacy/hf-space-static --commit a36995947892afcd42e27f168c9d9962f54ff273 --expect-tree 15a43e4ccee673126360f67e2195c0a76983175acd2f9c13192b754a1052b6af --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
