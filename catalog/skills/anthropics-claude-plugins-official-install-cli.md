# install-cli

> Write the claude-security command to ~/.local/bin, to run a scan by name from your shell.

| | |
|---|---|
| **ID** | `anthropics/claude-plugins-official:install-cli` |
| **Pack** | Claude / Skills / Plugin Tooling |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) |
| **License** | Apache-2.0 |
| **Size** | 8 lines in SKILL.md, 1 file(s) |

## When to use it

- The description above is the trigger. It does not spell out extra conditions.

## What it says up front

> Run `python3 "${CLAUDE_PLUGIN_ROOT}/scripts/cli.py" --install` as one Bash command. Show its output as printed. Do nothing else. If Claude Code does not allow the call, say so, and that nothing was installed.

## What it bundles

- Just the SKILL.md (instructions only, no scripts).

## Permissions and risk notes

- Declares no pre-approved tools; Claude asks as usual.

## Related skills

- [affaan-m/ECC:skill-stocktake](affaan-m-ecc-skill-stocktake.md) - Use when auditing Claude skills and commands for quality. Supports Quick Scan (changed skills only) and Full S
- [affaan-m/ECC:security-scan](affaan-m-ecc-security-scan.md) - Scan your Claude Code configuration (.claude/ directory) for security vulnerabilities, misconfigurations, and 
- [anthropic-skills:setup-claude](anthropic-skills-setup-claude.md) - Guided setup — install role-matched plugins, connect your tools, try a skill.

## Invoke / install

- Invoke: `/anthropics/claude-plugins-official:install-cli`
- Install: `python skills/skill-vetter/scripts/install.py anthropics/claude-plugins-official --path plugins/claude-security/skills/install-cli --commit 0fbfda5a91f4adc311daca25acc99132f40f0b6e --expect-tree e53ac22d5ce663fea1a8b68606d6aa17b5a89fd035343cec8cb76217640a9104 --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
