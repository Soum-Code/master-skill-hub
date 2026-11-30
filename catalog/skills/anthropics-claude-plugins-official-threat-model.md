# threat-model

> Claude Security plugin: create or update a repository's threat model, or check the findings of a report that this plugin wrote against how the system is deployed.

| | |
|---|---|
| **ID** | `anthropics/claude-plugins-official:threat-model` |
| **Pack** | Security & Privacy (also: AI / ML Engineering, Claude / Skills / Plugin Tooling) |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) |
| **License** | Apache-2.0 |
| **Size** | 205 lines in SKILL.md, 1 file(s) |

## When to use it

- The description above is the trigger. It does not spell out extra conditions.

## What it says up front

> A later scan relies on what you write: say only what a source or the owner's answer shows, and where they leave a doubt that the steps below do not settle, take the reading in which the system is less safe.

## What it bundles

- Just the SKILL.md (instructions only, no scripts).

## Permissions and risk notes

- Pre-approved tools: `AskUserQuestion`

## Related skills

- [anthropics/claude-plugins-official:claude-security](anthropics-claude-plugins-official-claude-security.md) - Claude Security: scan the codebase (the whole repository or a scoped part of it), scan changes (this branch's 
- [anthropics/claude-plugins-official:claude-md-improver](anthropics-claude-plugins-official-claude-md-improver.md) - Audit and improve CLAUDE.md files in repositories. Use when user asks to check, audit, update, improve, or fix
- [bm:version](bm-version.md) - Print the installed GSD plugin version and check online for updates
- [affaan-m/ECC:security-bounty-hunter](affaan-m-ecc-security-bounty-hunter.md) - Hunt for exploitable, bounty-worthy security issues in repositories. Focuses on remotely reachable vulnerabili

## Invoke / install

- Invoke: `/anthropics/claude-plugins-official:threat-model`
- Install: `python skills/skill-vetter/scripts/install.py anthropics/claude-plugins-official --path plugins/claude-security/skills/threat-model --commit 0fbfda5a91f4adc311daca25acc99132f40f0b6e --expect-tree 9567ebc652fd014d337f58b1af6322077a5ea671e3803dbfb8c430d0edc9e80a --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
