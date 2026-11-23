# assess-observability-health

> Assess operational Azure application/resource or Foundry-agent health from supplied evidence or authorized telemetry: failed requests, runtime/tool errors and application latency. Return ranked findings and gaps read-only. Not resource creation, general coding fixes or deployment readiness. Direct health requests do not require the coordinator; conceptual health/monitoring questions need no journey.

| | |
|---|---|
| **ID** | `microsoft/skills:assess-observability-health` |
| **Pack** | MLOps / DevOps / Cloud (also: Productivity & Automation) |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [microsoft/skills](https://github.com/microsoft/skills) |
| **License** | MIT |
| **Size** | 256 lines in SKILL.md, 13 file(s) |

## When to use it

- The description above is the trigger. It does not spell out extra conditions.

## What it says up front

> Run one bounded, read-only assessment, classify and rank findings, then preserve the developer's choice for investigation. This integrates contributed health guidance with public telemetry routing, not dual engines or a specialist wrapper. It does not continuously monitor, create alerts or install i

## How it is structured

The skill's own section headings, in order:

- Standalone availability gate
- Current-request intent gate
- Entry, permissions and evidence
- 1. Resolve the requested scope once
- 2. Run one bounded health pass
- 3. Classify and rank once
- 4. Return the chat-first assessment
- 5. Optional visuals and verified links
- 6. Preserve developer choice and hand off

## What it bundles

- scripts: `scripts/build_appinsights_trace_link.py`, `scripts/render_inline_health_visual.py`
- reference docs: `references/SOURCE-NOTICE.md`, `references/application-health.md`, `references/evidence.md`, `references/foundry-agent-health.md`, `references/foundry-agent.md`, `references/health-contract.md`, `references/inline-health-visual.md`, `references/query-guidance.md` ...

## Permissions and risk notes

- Declares no pre-approved tools; Claude asks as usual.
- Ships executable scripts. Review them before trusting the skill outside its trusted source.

## Related skills

- [microsoft/skills:troubleshoot-observability](microsoft-skills-troubleshoot-observability.md) - Coordinate Azure observability troubleshooting for application or agent health, runtime failures, operational 
- [microsoft/skills:connect-observability](microsoft-skills-connect-observability.md) - Find or connect an Azure application's or Foundry agent's telemetry for an explicit observability, monitoring,
- [microsoft/skills:verify-observability-fix](microsoft-skills-verify-observability-fix.md) - Verify operational incident recovery for Azure web/API or Foundry agents after an actual approved change, usin
- [affaan-m/ECC:agent-security-hardening](affaan-m-ecc-agent-security-hardening.md) - Security hardening guidance for AI agent frameworks that process untrusted content, invoke tools, write worksp

## Invoke / install

- Invoke: `/microsoft/skills:assess-observability-health`
- Install: `python skills/skill-vetter/scripts/install.py microsoft/skills --path .github/plugins/azure-observability/skills/assess-observability-health --commit 47eb3888eb42aef074fcb617931bf6e5934e45d9 --expect-tree ec76ca5fcc8325eda66c9ac80ea19c278bb4f085621c9e109b8e4d9bce0a3d79 --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
