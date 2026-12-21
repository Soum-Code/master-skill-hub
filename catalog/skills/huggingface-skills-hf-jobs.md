# hf-jobs

> Run batch Python (uv scripts) or Docker workloads on Hugging Face Jobs cloud CPUs and GPUs with the hf_jobs tool: dataset processing and analysis, evaluation, fine-tuning and training, batch inference, synthetic data generation and scheduled recurring jobs. Use when work needs real compute, GPUs, installed libraries or more time than a chat turn, or must run unattended.

| | |
|---|---|
| **ID** | `huggingface/skills:hf-jobs` |
| **Pack** | Careers, Jobs & Hiring (also: MLOps / DevOps / Cloud, Operations & Business) |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [huggingface/skills](https://github.com/huggingface/skills) |
| **License** | Apache-2.0 |
| **Size** | 104 lines in SKILL.md, 1 file(s) |

## When to use it

- Use when work needs real compute, GPUs, installed libraries or more time than a chat turn, or must run unattended.

## What it says up front

> A Job runs a container on Hugging Face infrastructure and bills the owner while it runs. There is no local shell or Python: the whole workload is the `script` (or `command`) you submit. The MCP connection is already authenticated: never ask the user for a token or suggest `hf auth login`. Call `hf_j

## How it is structured

The skill's own section headings, in order:

- The rules that lose work or money
- Submit a uv script
- Hardware
- Data in and out: volumes
- Monitor
- Recurring work

## What it bundles

- Just the SKILL.md (instructions only, no scripts).

## Permissions and risk notes

- Declares no pre-approved tools; Claude asks as usual.

## Related skills

- [huggingface/skills:hf-mcp](huggingface-skills-hf-mcp.md) - Use Hugging Face Hub via MCP server tools. Search models, datasets, Spaces, papers. Get repo details, fetch do
- [huggingface/skills:hf-sandbox](huggingface-skills-hf-sandbox.md) - Provision and drive stateful, interactive Linux cloud sandboxes (CPU or GPU) on Hugging Face infrastructure wi
- [huggingface/skills:huggingface-spaces](huggingface-skills-huggingface-spaces.md) - Build, deploy, and maintain applications on Hugging Face Spaces — Gradio / Docker / Static SDKs, ZeroGPU and d
- [huggingface/skills:huggingface-vision-trainer](huggingface-skills-huggingface-vision-trainer.md) - Trains and fine-tunes vision models for object detection (D-FINE, RT-DETR v2, DETR, YOLOS), image classificati

## Invoke / install

- Invoke: `/huggingface/skills:hf-jobs`
- Install: `python skills/skill-vetter/scripts/install.py huggingface/skills --path mcp-skills/review/legacy/hf-jobs --commit a36995947892afcd42e27f168c9d9962f54ff273 --expect-tree 6bf6f3c03e552b8fd597a256b30070b6b969dc6498e573949639a8f40f35bc92 --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
