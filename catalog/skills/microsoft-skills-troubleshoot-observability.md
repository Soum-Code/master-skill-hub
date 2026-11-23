# troubleshoot-observability

> Coordinate Azure observability troubleshooting for application or agent health, runtime failures, operational latency, telemetry, monitoring, alerts, evidence-backed fixes and recovery. Use for an end-to-end observability investigation or explicit instrumentation, collection or alerting guidance. Not general resource/app/agent creation, model deployment, RBAC, cost or coding. Conceptual questions need no journey; explicit specialist requests stay direct. Actions require applicable approval.

| | |
|---|---|
| **ID** | `microsoft/skills:troubleshoot-observability` |
| **Pack** | MLOps / DevOps / Cloud |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [microsoft/skills](https://github.com/microsoft/skills) |
| **License** | MIT |
| **Size** | 90 lines in SKILL.md, 24 file(s) |

## When to use it

- Use for an end-to-end observability investigation or explicit instrumentation, collection or alerting guidance.

## What it says up front

> Copilot chooses the next useful step; available tools execute approved operations. This is instruction-guided routing, not a diagnostics engine or permission sandbox.

## How it is structured

The skill's own section headings, in order:

- Current-request intent gate
- Standalone availability gate
- Select one path
- Boundaries and presentation

## What it bundles

- scripts: `references/investigation/scripts/query_prometheus.py`
- reference docs: `references/acquire-capability.md`, `references/canonical-dependencies.md`, `references/coverage.md`, `references/handoff.md`, `references/intent.md`, `references/investigation/README.md`, `references/investigation/SOURCE-NOTICE.md`, `references/investigation/references/confidence-assessment.md` ...
- 2 other file(s)

## Permissions and risk notes

- Declares no pre-approved tools; Claude asks as usual.
- Ships executable scripts. Review them before trusting the skill outside its trusted source.

## Related skills

- [microsoft/skills:assess-observability-health](microsoft-skills-assess-observability-health.md) - Assess operational Azure application/resource or Foundry-agent health from supplied evidence or authorized tel
- [microsoft/skills:connect-observability](microsoft-skills-connect-observability.md) - Find or connect an Azure application's or Foundry agent's telemetry for an explicit observability, monitoring,
- [microsoft/skills:verify-observability-fix](microsoft-skills-verify-observability-fix.md) - Verify operational incident recovery for Azure web/API or Foundry agents after an actual approved change, usin
- [microsoft/skills:azure-advisor](microsoft-skills-azure-advisor.md) - Use Azure Advisor. WHEN: "show recommendations", "top Advisor actions", "prioritize recommendations", "service

## Invoke / install

- Invoke: `/microsoft/skills:troubleshoot-observability`
- Install: `python skills/skill-vetter/scripts/install.py microsoft/skills --path .github/plugins/azure-observability/skills/troubleshoot-observability --commit 47eb3888eb42aef074fcb617931bf6e5934e45d9 --expect-tree 4bbccfc802bef35ebbb7a837660980d9a68b2cb8ed6b5676d8bd1d60ae422400 --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
