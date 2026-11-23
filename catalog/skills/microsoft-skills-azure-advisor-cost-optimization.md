# azure-advisor-cost-optimization

> Analyze Azure Advisor Cost/IdleResources findings and prevalidate deletion safety, including Service Groups. WHEN: "find unused Azure resources", "what resources am I paying for but no longer using", "idle-resource savings", "historical idle-resource savings", "are these idle resources safe to delete". Generic Cost, other subcategories, and cross-category requests use azure-advisor.

| | |
|---|---|
| **ID** | `microsoft/skills:azure-advisor-cost-optimization` |
| **Pack** | MLOps / DevOps / Cloud (also: Operations & Business) |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [microsoft/skills](https://github.com/microsoft/skills) |
| **License** | MIT |
| **Size** | 56 lines in SKILL.md, 11 file(s) |

## When to use it

- The description above is the trigger. It does not spell out extra conditions.

## What it says up front

> Use existing Advisor tools only with `category=Cost` and `sub-category=IdleResources`. Never substitute billing, inventory or runtime KQL. Preserve selected scope, type and tenant; pass supplied identities unchanged.

## How it is structured

The skill's own section headings, in order:

- Shared rules
- Workflow
- Quick reference
- Response guidance

## What it bundles

- reference docs: `references/README.md`, `references/examples.md`, `references/lifecycle.md`, `references/output-and-savings.md`, `references/scope-resolution.md`, `references/selection-and-handoff.md`, `references/state-updates.md`, `references/table-format.md` ...

## Permissions and risk notes

- Declares no pre-approved tools; Claude asks as usual.

## Related skills

- [microsoft/skills:azure-advisor](microsoft-skills-azure-advisor.md) - Use Azure Advisor. WHEN: "show recommendations", "top Advisor actions", "prioritize recommendations", "service
- [microsoft/skills:azure-advisor-actionability](microsoft-skills-azure-advisor-actionability.md) - Get remediation instructions for selected Azure Advisor recommendations. WHEN: fix a selected recommendation, 
- [microsoft/skills:cost-optimization](microsoft-skills-cost-optimization.md) - Optimize existing Azure resources and analyze Reservations or Savings Plans. WHEN: "optimize Azure costs", "re
- [microsoft/skills:connect-observability](microsoft-skills-connect-observability.md) - Find or connect an Azure application's or Foundry agent's telemetry for an explicit observability, monitoring,

## Invoke / install

- Invoke: `/microsoft/skills:azure-advisor-cost-optimization`
- Install: `python skills/skill-vetter/scripts/install.py microsoft/skills --path .github/plugins/azure-advisor/skills/azure-advisor-cost-optimization --commit 47eb3888eb42aef074fcb617931bf6e5934e45d9 --expect-tree ed086e8aeb0d8c6e5382d3bed89b296c9a2ceda43f53e68d0cdf42e4e1d398c0 --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
