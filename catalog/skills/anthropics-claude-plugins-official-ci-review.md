# ci-review

> The scan that the plugin's GitHub Action runs.

| | |
|---|---|
| **ID** | `anthropics/claude-plugins-official:ci-review` |
| **Pack** | MLOps / DevOps / Cloud |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) |
| **License** | Apache-2.0 |
| **Size** | 36 lines in SKILL.md, 1 file(s) |

## When to use it

- The description above is the trigger. It does not spell out extra conditions.

## What it says up front

> This door runs unattended in the GitHub Action's job: it scans a pull request's changes or, on any other event (a schedule, a manual run), the checked-out branch, and leaves the report for the job's later steps. Ask no questions at any point. Invoking this skill is the user's "Yes" to the scan's fix

## How it is structured

The skill's own section headings, in order:

- Environment and Paths (substituted at invocation, use verbatim)

## What it bundles

- Just the SKILL.md (instructions only, no scripts).

## Permissions and risk notes

- Pre-approved tools: `Read`, `Glob`, `Grep`

## Related skills

- [google-gemini/gemini-cli:critique](google-gemini-gemini-cli-critique.md) - Expertise in auditing and fixing repository scripts and GitHub Actions workflows to ensure technical robustnes
- [google-gemini/gemini-cli:ci](google-gemini-gemini-cli-ci.md) - A specialized skill for Gemini CLI that provides high-performance, fail-fast monitoring of GitHub Actions work
- [bm:inbox](bm-inbox.md) - Triage and review all open GitHub issues and PRs against project templates and contribution guidelines
- [product-management:metrics-review](product-management-metrics-review.md) - Review and analyze product metrics with trend analysis and actionable insights. Use when running a weekly, mon

## Invoke / install

- Invoke: `/anthropics/claude-plugins-official:ci-review`
- Install: `python skills/skill-vetter/scripts/install.py anthropics/claude-plugins-official --path plugins/claude-security/skills/ci-review --commit 0fbfda5a91f4adc311daca25acc99132f40f0b6e --expect-tree 0a76a463f0e7904fd8a8ebb95ebbfe09201adb681dd45b40f61a432b12696d8d --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
