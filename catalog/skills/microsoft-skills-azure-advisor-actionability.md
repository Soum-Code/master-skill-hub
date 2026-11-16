# azure-advisor-actionability

> Get remediation instructions for selected Azure Advisor recommendations. WHEN: fix a selected recommendation, generate remediation commands. DO NOT USE FOR: unused-resource discovery, savings or deletion prevalidation (use azure-advisor-cost-optimization).

| | |
|---|---|
| **ID** | `microsoft/skills:azure-advisor-actionability` |
| **Pack** | MLOps / DevOps / Cloud |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [microsoft/skills](https://github.com/microsoft/skills) |
| **License** | MIT |
| **Size** | 31 lines in SKILL.md, 1 file(s) |

## When to use it

- DO NOT USE FOR: unused-resource discovery, savings or deletion prevalidation (use azure-advisor-cost-optimization).

## What it says up front

> Present remediation for the customer to run; never execute without explicit confirmation. Require the `recommendationTypeId` GUID and complete affected `resourceId`; reuse known values, ask for missing values, never guess.

## How it is structured

The skill's own section headings, in order:

- Quick reference
- Workflow
- Final response

## What it bundles

- Just the SKILL.md (instructions only, no scripts).

## Permissions and risk notes

- Declares no pre-approved tools; Claude asks as usual.

## Related skills

- [microsoft/skills:azure-advisor](microsoft-skills-azure-advisor.md) - Use Azure Advisor. WHEN: "show recommendations", "top Advisor actions", "prioritize recommendations", "service
- [microsoft/skills:azure-advisor-cost-optimization](microsoft-skills-azure-advisor-cost-optimization.md) - Analyze Azure Advisor Cost/IdleResources findings and prevalidate deletion safety, including Service Groups. W
- [microsoft/skills:cost-optimization](microsoft-skills-cost-optimization.md) - Optimize existing Azure resources and analyze Reservations or Savings Plans. WHEN: "optimize Azure costs", "re

## Invoke / install

- Invoke: `/microsoft/skills:azure-advisor-actionability`
- Install: `python skills/skill-vetter/scripts/install.py microsoft/skills --path .github/plugins/azure-advisor/skills/azure-advisor-actionability --commit f03ec5392f7a0f3aca12af47477e92f1edf7b44c --expect-tree 464e2abc7e5dc7b5633cc55f43df593655df74a36f6edb83e492424f6ceacd57 --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
