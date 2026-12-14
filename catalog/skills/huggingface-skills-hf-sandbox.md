# hf-sandbox

> Provision and drive stateful, interactive Linux cloud sandboxes (CPU or GPU) on Hugging Face infrastructure with hf_sandbox, hf_sandbox_exec and hf_sandbox_fs: iterative development, running and debugging scripts, exploring mounted Hub datasets and buckets, and multi-step experiments. Use when the user needs a remote shell, a scratch machine, a GPU to try code on, or step-by-step execution with state kept between commands.

| | |
|---|---|
| **ID** | `huggingface/skills:hf-sandbox` |
| **Pack** | Security & Privacy |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [huggingface/skills](https://github.com/huggingface/skills) |
| **License** | Apache-2.0 |
| **Size** | 93 lines in SKILL.md, 1 file(s) |

## When to use it

- Use when the user needs a remote shell, a scratch machine, a GPU to try code on, or step-by-step execution with state kept between commands.

## What it says up front

> A sandbox is a dedicated HF Job running a small control server: a Linux machine you drive command by command. Files and installed packages persist between calls until it ends. It bills the owner for every minute it is up. There is no local shell on the MCP host; everything runs inside the sandbox. T

## How it is structured

The skill's own section headings, in order:

- Lifecycle and cost
- Create
- Run commands
- Files
- Sandbox or Job?

## What it bundles

- Just the SKILL.md (instructions only, no scripts).

## Permissions and risk notes

- Declares no pre-approved tools; Claude asks as usual.

## Related skills

- [huggingface/skills:hf-jobs](huggingface-skills-hf-jobs.md) - Run batch Python (uv scripts) or Docker workloads on Hugging Face Jobs cloud CPUs and GPUs with the hf_jobs to
- [huggingface/skills:huggingface-spaces](huggingface-skills-huggingface-spaces.md) - Build, deploy, and maintain applications on Hugging Face Spaces — Gradio / Docker / Static SDKs, ZeroGPU and d
- [anthropics/claude-code:Command Development](anthropics-claude-code-command-development.md) - This skill should be used when the user asks to "create a slash command", "add a command", "write a custom com
- [anthropics/claude-plugins-official:command-development](anthropics-claude-plugins-official-command-development.md) - This skill should be used when the user asks to "create a slash command", "add a command", "write a custom com

## Invoke / install

- Invoke: `/huggingface/skills:hf-sandbox`
- Install: `python skills/skill-vetter/scripts/install.py huggingface/skills --path mcp-skills/review/legacy/hf-sandbox --commit b6c2970abe68217cdca8236c92c1cb82cbb1b0c7 --expect-tree 1f4ac0b65a2e146e13a6d1f3cdecbd8cd7a9a02160cfd2f93305898029c99786 --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
