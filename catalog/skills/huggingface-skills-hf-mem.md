# hf-mem

> Estimate the GPU memory needed to run a Hugging Face model (weights, KV cache and inference overhead) and whether it fits on given GPUs, without downloading it. Use when asked how much VRAM a model needs, whether it fits on a GPU, the longest context that fits, or which GGUF quantization to pick.

| | |
|---|---|
| **ID** | `huggingface/skills:hf-mem` |
| **Pack** | AI / ML Engineering (also: Productivity & Automation) |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [huggingface/skills](https://github.com/huggingface/skills) |
| **License** | mit |
| **Size** | 32 lines in SKILL.md, 1 file(s) |

## When to use it

- Use when asked how much VRAM a model needs, whether it fits on a GPU, the longest context that fits, or which GGUF quantization to pick.

## What it says up front

> `` is a Hub ID (`org/name`, `org/name@revision`), a Hub URL, a local path, or `org/name-GGUF:Q4_K_M` for one GGUF quantization.

## What it bundles

- Just the SKILL.md (instructions only, no scripts).

## Permissions and risk notes

- Declares no pre-approved tools; Claude asks as usual.

## Related skills

- [huggingface/skills:huggingface-community-evals](huggingface-skills-huggingface-community-evals.md) - Run evaluations for Hugging Face Hub models using inspect-ai and lighteval on local hardware. Use for backend 
- [huggingface/skills:huggingface-spaces](huggingface-skills-huggingface-spaces.md) - Build, deploy, and maintain applications on Hugging Face Spaces — Gradio / Docker / Static SDKs, ZeroGPU and d
- [huggingface/skills:hf-jobs](huggingface-skills-hf-jobs.md) - Run batch Python (uv scripts) or Docker workloads on Hugging Face Jobs cloud CPUs and GPUs with the hf_jobs to

## Invoke / install

- Invoke: `/huggingface/skills:hf-mem`
- Install: `python skills/skill-vetter/scripts/install.py huggingface/skills --path skills/hf-mem --commit a36995947892afcd42e27f168c9d9962f54ff273 --expect-tree d68b21de2727a32e81b41b46d16f8c5c04194d2ea5625ed2851d2a58833414fd --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
