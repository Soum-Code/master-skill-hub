# claude-security

> Claude Security: scan the codebase (the whole repository or a scoped part of it), scan changes (this branch's or a pull request's diff, or one commit), triage existing findings (another scanner's SARIF file or an earlier report, checked against the code), or suggest patches (findings turned into targeted patch files, each analyzed by a panel of agents, that you apply when you choose). Use when the user asks to scan, audit or check code with Claude Security, to scan their changes with Claude Security, to triage, validate or prioritize a SARIF file's or an earlier report's findings with the Claude Security plugin, or to fix or patch the findings of a report that this plugin wrote.

| | |
|---|---|
| **ID** | `anthropics/claude-plugins-official:claude-security` |
| **Pack** | Operations & Business (also: Security & Privacy, AI / ML Engineering, Claude / Skills / Plugin Tooling) |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) |
| **License** | Apache-2.0 |
| **Size** | 66 lines in SKILL.md, 10 file(s) |

## When to use it

- Use when the user asks to scan, audit or check code with Claude Security, to scan their changes with Claude Security, to triage, validate or prioritize a SARIF file's or an earlier report's findings with the Claude Security plugin, or to fix or patch the findi.

## What it says up front

> This is the front desk. Its whole purpose is to work out which job the user wants and drive it, following that job's recipe.

## How it is structured

The skill's own section headings, in order:

- The front-desk menu
- A threat model
- Environment and Paths (substituted at invocation, use verbatim)
- What to say about safety, if asked
- Scheduling tools
- Existing Findings

## What it bundles

- 9 other file(s)

## Permissions and risk notes

- Pre-approved tools: `Read`, `Glob`, `Grep`, `AskUserQuestion`

## Related skills

- [anthropics/claude-plugins-official:claude-md-improver](anthropics-claude-plugins-official-claude-md-improver.md) - Audit and improve CLAUDE.md files in repositories. Use when user asks to check, audit, update, improve, or fix
- [anthropics/claude-plugins-official:threat-model](anthropics-claude-plugins-official-threat-model.md) - Claude Security plugin: create or update a repository's threat model, or check the findings of a report that t
- [anthropics/claude-plugins-official:attack-surface-analysis](anthropics-claude-plugins-official-attack-surface-analysis.md) - Attack surface analysis: a long audit in three stages (default attack surface reduction, early reachability au
- [affaan-m/ECC:issue-review](affaan-m-ecc-issue-review.md) - Review a GitHub issue the way /code-review reviews a PR. Fetches the issue with the gh CLI, checks the report 

## Invoke / install

- Invoke: `/anthropics/claude-plugins-official:claude-security`
- Install: `python skills/skill-vetter/scripts/install.py anthropics/claude-plugins-official --path plugins/claude-security/skills/claude-security --commit 0fbfda5a91f4adc311daca25acc99132f40f0b6e --expect-tree f176832321ba69bf954b16b25475518fd5db80f22302ffbc64085ebcae2f3734 --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
