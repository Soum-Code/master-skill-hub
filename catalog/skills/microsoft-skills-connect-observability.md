# connect-observability

> Find or connect an Azure application's or Foundry agent's telemetry for an explicit observability, monitoring, alerting, health or operational diagnosis request. Confirm source scope and task-specific telemetry access; not generic app connection, resource creation or deployment readiness. Instrumentation/collection design can precede deployment; answer conceptual questions directly. No automatic provisioning or changes.

| | |
|---|---|
| **ID** | `microsoft/skills:connect-observability` |
| **Pack** | MLOps / DevOps / Cloud |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [microsoft/skills](https://github.com/microsoft/skills) |
| **License** | MIT |
| **Size** | 285 lines in SKILL.md, 25 file(s) |

## When to use it

- The description above is the trigger. It does not spell out extra conditions.

## What it says up front

> This is an experimental, instruction-guided onboarding workflow. Copilot reuses available tools or guides an approved setup when they are missing. The host performs supported installation/configuration and skill loading; Azure enforces access. Do not invent discovery APIs or deterministic sibling-sk

## How it is structured

The skill's own section headings, in order:

- Standalone availability gate
- Current-request intent gate
- 1. Establish intent and available operations
- 2. Resolve and confirm application scope
- 3. Prove task-specific telemetry readiness
- 4. Return scope, readiness, and next step
- 5. Retain only with consent and hand off
- Local helper

## What it bundles

- scripts: `references/shared/investigation/scripts/query_prometheus.py`, `scripts/onboarding.py`
- reference docs: `references/cli-setup.md`, `references/contract.md`, `references/routing.md`, `references/shared/acquire-capability.md`, `references/shared/canonical-dependencies.md`, `references/shared/handoff.md`, `references/shared/investigation/README.md`, `references/shared/investigation/SOURCE-NOTICE.md` ...
- 2 other file(s)

## Permissions and risk notes

- Declares no pre-approved tools; Claude asks as usual.
- Ships executable scripts. Review them before trusting the skill outside its trusted source.

## Related skills

- [microsoft/skills:troubleshoot-observability](microsoft-skills-troubleshoot-observability.md) - Coordinate Azure observability troubleshooting for application or agent health, runtime failures, operational 
- [microsoft/skills:assess-observability-health](microsoft-skills-assess-observability-health.md) - Assess operational Azure application/resource or Foundry-agent health from supplied evidence or authorized tel
- [microsoft/skills:verify-observability-fix](microsoft-skills-verify-observability-fix.md) - Verify operational incident recovery for Azure web/API or Foundry agents after an actual approved change, usin
- [anthropic-skills:morning](anthropic-skills-morning.md) - Render the user's morning brief as a styled HTML artifact, or set it up as a recurring weekday task. Use only 

## Invoke / install

- Invoke: `/microsoft/skills:connect-observability`
- Install: `python skills/skill-vetter/scripts/install.py microsoft/skills --path .github/plugins/azure-observability/skills/connect-observability --commit 47eb3888eb42aef074fcb617931bf6e5934e45d9 --expect-tree daa9379ed9e3b1c4281b66dd7bf585e8f06c631c012d3cde3caed41fc374d0d6 --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
