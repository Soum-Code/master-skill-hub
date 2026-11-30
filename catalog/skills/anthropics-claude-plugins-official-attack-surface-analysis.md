# attack-surface-analysis

> Attack surface analysis: a long audit in three stages (default attack surface reduction, early reachability audit, configuration interaction audit) that ends in reports and patch files, with every finding challenged by an independent agent. Use only when the user asks for such an analysis or audit: an attack surface analysis or reduction, an audit of what is reachable before login (pre-authentication) or 0-click, a protocol state machine audit, or a configuration interaction audit. Use it too when the user asks to apply a patch that such an analysis wrote. Do not use it to answer a question about the code, such as what an attacker can reach. It is not a vulnerability scan: to scan code or find vulnerabilities, use the claude-security:claude-security skill.

| | |
|---|---|
| **ID** | `anthropics/claude-plugins-official:attack-surface-analysis` |
| **Pack** | Data & Analytics (also: Research & Learning, Security & Privacy) |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) |
| **License** | Apache-2.0 |
| **Size** | 154 lines in SKILL.md, 5 file(s) |

## When to use it

- Use only when the user asks for such an analysis or audit: an attack surface analysis or reduction, an audit of what is reachable before login (pre-authentication) or 0-click, a protocol state machine audit, or a configuration interaction audit.
- Use it too when the user asks to apply a patch that such an analysis wrote.
- Do not use it to answer a question about the code, such as what an attacker ca.

## What it says up front

> This skill runs three analyses as one pipeline over a single pinned target:

## How it is structured

The skill's own section headings, in order:

- Who does what
- Rules that bind every stage
- Report and output layout
- The results
- The handoff
- Adversarial validation: the clean agent

## What it bundles

- 4 other file(s)

## Permissions and risk notes

- Pre-approved tools: `Read`, `AskUserQuestion`

## Related skills

- [anthropics/claude-plugins-official:claude-security](anthropics-claude-plugins-official-claude-security.md) - Claude Security: scan the codebase (the whole repository or a scoped part of it), scan changes (this branch's 
- [affaan-m/ECC:security-scan](affaan-m-ecc-security-scan.md) - Scan your Claude Code configuration (.claude/ directory) for security vulnerabilities, misconfigurations, and 
- [skill-hub:skill-vetter](skill-hub-skill-vetter.md) - Security-vet an Agent Skill, plugin folder or a GitHub repo of skills before installing or sharing it. Use whe
- [affaan-m/ECC:ecc-guide](affaan-m-ecc-ecc-guide.md) - Answer questions about ECC by reading the live repo surface — agents, skills, commands, hooks, rules, install 

## Invoke / install

- Invoke: `/anthropics/claude-plugins-official:attack-surface-analysis`
- Install: `python skills/skill-vetter/scripts/install.py anthropics/claude-plugins-official --path plugins/claude-security/skills/attack-surface-analysis --commit 0fbfda5a91f4adc311daca25acc99132f40f0b6e --expect-tree ae97643ecceeaf7a7dff88776a85de77e1602342e955622fed4b655e938f4331 --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
