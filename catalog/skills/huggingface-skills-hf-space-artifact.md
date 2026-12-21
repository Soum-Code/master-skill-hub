# hf-space-artifact

> Create and publish a Hugging Face Space as a live, shareable artifact: dashboards, charts, interactive reports, games, browser-ML demos (static HTML/JS, Transformers.js) or Python/GPU apps (Gradio, optionally ZeroGPU). Use when the user wants to build, deploy, host or share an app, demo, visualization or web page on Hugging Face, using create_repo and hf_fs_write.

| | |
|---|---|
| **ID** | `huggingface/skills:hf-space-artifact` |
| **Pack** | Web, Frontend & UI Design (also: Data & Analytics) |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [huggingface/skills](https://github.com/huggingface/skills) |
| **License** | Apache-2.0 |
| **Size** | 122 lines in SKILL.md, 1 file(s) |

## When to use it

- Use when the user wants to build, deploy, host or share an app, demo, visualization or web page on Hugging Face, using create_repo and hf_fs_write.

## What it says up front

> A Space is a Hub repo that Hugging Face builds and serves at `https://huggingface.co/spaces/OWNER/NAME`. You create it with `create_repo`, write its files with `hf_fs_write`, and check it with `hub_repo_details`. The MCP connection is already authenticated: never ask the user for a token and never s

## How it is structured

The skill's own section headings, in order:

- 1. Pick the owner and check the plan
- 2. Choose the SDK
- 3. Create the Space
- 4. Write the files
- 5. Verify it runs
- Updating an existing Space

## What it bundles

- Just the SKILL.md (instructions only, no scripts).

## Permissions and risk notes

- Declares no pre-approved tools; Claude asks as usual.

## Related skills

- [huggingface/skills:hf-space-static](huggingface-skills-hf-space-static.md) - Publish or update a static HTML/CSS/JS website, report, or browser artifact on Hugging Face Spaces. Use only w
- [huggingface/skills:huggingface-spaces](huggingface-skills-huggingface-spaces.md) - Build, deploy, and maintain applications on Hugging Face Spaces — Gradio / Docker / Static SDKs, ZeroGPU and d
- [huggingface/skills:huggingface-lora-space-builder](huggingface-skills-huggingface-lora-space-builder.md) - Build and publish a Gradio demo on Hugging Face Spaces for a user-provided LoRA. Use when someone asks to crea
- [anthropics/knowledge-work-plugins:build-dashboard](anthropics-knowledge-work-plugins-build-dashboard.md) - Build an interactive HTML dashboard with charts, filters, and tables. Use when creating an executive overview 

## Invoke / install

- Invoke: `/huggingface/skills:hf-space-artifact`
- Install: `python skills/skill-vetter/scripts/install.py huggingface/skills --path mcp-skills/review/legacy/hf-space-artifact --commit a36995947892afcd42e27f168c9d9962f54ff273 --expect-tree d390c3f3a39a6c50383f0dc7b1b17d65afba804130cf05e04ded4d1d8ce0008b --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
