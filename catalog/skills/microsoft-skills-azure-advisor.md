# azure-advisor

> Use Azure Advisor. WHEN: "show recommendations", "top Advisor actions", "prioritize recommendations", "service retirements", "update status". Unused-resource discovery and Cost/IdleResources requests use azure-advisor-cost-optimization; generic Cost and cross-category requests stay here. DO NOT USE FOR: fixes (use azure-advisor-actionability).

| | |
|---|---|
| **ID** | `microsoft/skills:azure-advisor` |
| **Pack** | MLOps / DevOps / Cloud |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [microsoft/skills](https://github.com/microsoft/skills) |
| **License** | MIT |
| **Size** | 53 lines in SKILL.md, 2 file(s) |

## When to use it

- DO NOT USE FOR: fixes (use azure-advisor-actionability).

## What it says up front

> Prefer Advisor MCP tools over Resource Graph or generic ARM calls. Reuse supplied scope and identifiers; ask only for missing input.

## How it is structured

The skill's own section headings, in order:

- Quick reference
- Workflow
- Safety

## What it bundles

- reference docs: `references/workflow.md`

## Permissions and risk notes

- Declares no pre-approved tools; Claude asks as usual.

## Related skills

- [microsoft/skills:azure-advisor-actionability](microsoft-skills-azure-advisor-actionability.md) - Get remediation instructions for selected Azure Advisor recommendations. WHEN: fix a selected recommendation, 
- [microsoft/skills:azure-advisor-cost-optimization](microsoft-skills-azure-advisor-cost-optimization.md) - Analyze Azure Advisor Cost/IdleResources findings and prevalidate deletion safety, including Service Groups. W
- [microsoft/skills:troubleshoot-observability](microsoft-skills-troubleshoot-observability.md) - Coordinate Azure observability troubleshooting for application or agent health, runtime failures, operational 
- [microsoft/skills:cost-optimization](microsoft-skills-cost-optimization.md) - Optimize existing Azure resources and analyze Reservations or Savings Plans. WHEN: "optimize Azure costs", "re

## Invoke / install

- Invoke: `/microsoft/skills:azure-advisor`
- Install: `python skills/skill-vetter/scripts/install.py microsoft/skills --path .github/plugins/azure-advisor/skills/azure-advisor --commit 47eb3888eb42aef074fcb617931bf6e5934e45d9 --expect-tree d9d6ad98fe5e06677c6b5b38ec1e0f5be60c961d3b71ef57c935d234e3715519 --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
