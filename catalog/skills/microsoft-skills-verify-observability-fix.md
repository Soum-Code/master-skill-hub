# verify-observability-fix

> Verify operational incident recovery for Azure web/API or Foundry agents after an actual approved change, using supplied original/post-change evidence and agreed symptom/guardrail thresholds. Not generic code-fix validation, deployment readiness or resource creation. Conceptual questions need no journey. Never deploy, diagnose, run evaluations or infer causation.

| | |
|---|---|
| **ID** | `microsoft/skills:verify-observability-fix` |
| **Pack** | MLOps / DevOps / Cloud |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [microsoft/skills](https://github.com/microsoft/skills) |
| **License** | MIT |
| **Size** | 215 lines in SKILL.md, 23 file(s) |

## When to use it

- The description above is the trigger. It does not spell out extra conditions.

## What it says up front

> Experimental, narrow recovery-verification specialist. Instructions guide host behavior; they are **not host enforcement**. Host approvals, restricted tools, and least privilege remain necessary. Skill discovery is not guaranteed routing or deterministic sibling-skill invocation.

## How it is structured

The skill's own section headings, in order:

- Standalone availability gate
- Current-request intent gate
- Entry from an investigation or change
- 1. Retain scope and agree the gate
- 2. Accept evidence, do not produce it
- 3. Compare, with or without Python
- 4. Report narrowly
- 5. Offer optional monitoring after the verdict

## What it bundles

- scripts: `references/shared/investigation/scripts/query_prometheus.py`, `scripts/recovery.py`
- reference docs: `references/contract.md`, `references/fixture-p95.json`, `references/fixture.json`, `references/shared/acquire-capability.md`, `references/shared/canonical-dependencies.md`, `references/shared/handoff.md`, `references/shared/investigation/README.md`, `references/shared/investigation/SOURCE-NOTICE.md` ...

## Permissions and risk notes

- Declares no pre-approved tools; Claude asks as usual.
- Ships executable scripts. Review them before trusting the skill outside its trusted source.

## Related skills

- [microsoft/skills:assess-observability-health](microsoft-skills-assess-observability-health.md) - Assess operational Azure application/resource or Foundry-agent health from supplied evidence or authorized tel
- [microsoft/skills:connect-observability](microsoft-skills-connect-observability.md) - Find or connect an Azure application's or Foundry agent's telemetry for an explicit observability, monitoring,
- [microsoft/skills:troubleshoot-observability](microsoft-skills-troubleshoot-observability.md) - Coordinate Azure observability troubleshooting for application or agent health, runtime failures, operational 
- [affaan-m/ECC:change-impact](affaan-m-ecc-change-impact.md) - Perform evidence-backed impact analysis before changing code, data, interfaces, or governance documents, then 

## Invoke / install

- Invoke: `/microsoft/skills:verify-observability-fix`
- Install: `python skills/skill-vetter/scripts/install.py microsoft/skills --path .github/plugins/azure-observability/skills/verify-observability-fix --commit 47eb3888eb42aef074fcb617931bf6e5934e45d9 --expect-tree e0b89cb2e7ae085ecf952cc5aa48e702efba89c62c5f7e8a1997e655b86b9b23 --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
