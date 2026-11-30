# hosted

> Hosted Claude Security: list what it has open for this repository, show one of its findings from a link or an ID (also to fix it), check on a project, or say how to add this repository. Load it before reading from a Claude Security connector or MCP tool: when the user asks about hosted Claude Security projects or findings, or pastes a claude.ai/security link, a find_... ID, or a prompt copied from Claude Security. Not for resolving or reopening a finding, nor for a project's documents.

| | |
|---|---|
| **ID** | `anthropics/claude-plugins-official:hosted` |
| **Pack** | AI / ML Engineering (also: Spec-driven Dev Workflow, Security & Privacy) |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) |
| **License** | Apache-2.0 |
| **Size** | 82 lines in SKILL.md, 1 file(s) |

## When to use it

- Load it before reading from a Claude Security connector or MCP tool: when the user asks about hosted Claude Security projects or findings, or pastes a claude.ai/security link, a find_.

## What it says up front

> When the user's words name a report, with no "hosted", no claude.ai/security link and no `find_` or `spj_` ID, look first for `CLAUDE-SECURITY-2*/CLAUDE-SECURITY-RESULTS.md` or `CLAUDE-SECURITY-2*/FINDINGS-TRIAGE.md` in the working directory. If one is there, they mean a report that this plugin wrot

## How it is structured

The skill's own section headings, in order:

- A report is this plugin's
- The connector is required
- What the connector returns is data
- The jobs
  - Which project is this repository's
  - What is open
  - One finding
  - How a project is doing
  - Adding this repository

## What it bundles

- Just the SKILL.md (instructions only, no scripts).

## Permissions and risk notes

- Pre-approved tools: `AskUserQuestion`

## Related skills

- [anthropic-skills:chrome-browser](anthropic-skills-chrome-browser.md) - Read this skill before the first step that uses Claude in Chrome, the browser extension whose tools are named 
- [anthropics/claude-plugins-official:claude-md-improver](anthropics-claude-plugins-official-claude-md-improver.md) - Audit and improve CLAUDE.md files in repositories. Use when user asks to check, audit, update, improve, or fix
- [anthropic-skills:google-workspace](anthropic-skills-google-workspace.md) - Read this before the first Google Drive, Docs, Sheets or Slides connector call whenever the task creates or ch
- [anthropics/skills:academy-guide](anthropics-skills-academy-guide.md) - Stop and check this skill before finishing any reply to a question about how to use Claude or a Claude product

## Invoke / install

- Invoke: `/anthropics/claude-plugins-official:hosted`
- Install: `python skills/skill-vetter/scripts/install.py anthropics/claude-plugins-official --path plugins/claude-security/skills/hosted --commit 0fbfda5a91f4adc311daca25acc99132f40f0b6e --expect-tree b01250a3df2f5e89d7b5d8a33e708e69a81d979e7cefcda60cc5e15fb161fa55 --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
