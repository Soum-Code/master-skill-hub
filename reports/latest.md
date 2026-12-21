# Weekly skill discovery - 2026-12-21

Vetted **60** repositories from **1371** mentions. **150** auto-verified (trusted owner + clean vet), **594** new candidates, **36** quarantined.

## Auto-verified this week

Trusted owner and a clean static vet at the pinned commit. Still worth a glance.

- `google-gemini/gemini-cli:behavioral-evals` (ai-ml) - Guidance for creating, running, fixing, and promoting behavioral evaluations. Use when verifying agent decision logic, debugging failures, d
- `google-gemini/gemini-cli:code-reviewer` (software-dev) - Use this skill to review code. It supports both local changes (staged or working tree) and remote Pull Requests (by ID or URL). It focuses o
- `google-gemini/gemini-cli:docs-changelog` (software-dev) - Generates and formats changelog files for a new release based on provided version and raw changelog data.
- `google-gemini/gemini-cli:github-issue-creator` (meta-tooling) - Use this skill when asked to create a GitHub issue. It handles different issue types (bug, feature, etc.) using repository templates and ens
- `google-gemini/gemini-cli:pr-creator` (meta-tooling) - Use this skill when asked to create a pull request (PR). It ensures all PRs follow the repository's established templates and standards.
- `google-gemini/gemini-cli:review-duplication` (software-dev) - Use this skill during code reviews to proactively investigate the codebase for duplicated functionality, reinvented wheels, or failure to re
- `google-gemini/gemini-cli:string-reviewer` (software-dev) - Use this skill when asked to review text and user-facing strings within the codebase. It ensures that these strings follow rules on clarity,
- `google-gemini/gemini-cli:tui-tester` (software-dev) - Expert guidance for testing Gemini CLI behavior and visual output using terminal automation.
- `google-gemini/gemini-cli:pirate-skill` (meta-tooling) - Speak like a pirate.
- `google-gemini/gemini-cli:critique` (mlops-devops) - Expertise in auditing and fixing repository scripts and GitHub Actions workflows to ensure technical robustness and security.
- `google-gemini/gemini-cli:memory` (productivity-automation) - Expertise in maintaining persistent bot memory, synchronizing with previous sessions via the Task Ledger, and preserving decision logs.
- `google-gemini/gemini-cli:metrics` (data-analytics) - Expertise in analyzing time-series repository health metrics, investigating root causes, and proposing proactive workflow improvements.
- `google-gemini/gemini-cli:prs` (mlops-devops) - Expertise in managing the Git and GitHub Pull Request lifecycle, including staging changes, generating PR descriptions, and branch managemen
- `google-gemini/gemini-cli:skill-creator` (meta-tooling) - Guide for creating effective skills. This skill should be used when users want to create a new skill (or update an existing skill) that exte
- `google-gemini/gemini-cli:code_explorer` (software-dev) - Explores the repository to locate primary source files, coupled UI components, and test files for bug reports or feature requests.
- `google-gemini/gemini-cli:effort` (general) - Estimates the implementation effort required to address the given issue.
- `google-gemini/gemini-cli:spec_generator` (product-mgmt) - Generates a structured Workable Spec JSON to guide a Developer Worker.
- `vercel-labs/agent-browser:agentcore` (mlops-devops) - Run agent-browser on AWS Bedrock AgentCore cloud browsers. Use when the user wants to use AgentCore, run browser automation on AWS, use a cl
- `vercel-labs/agent-browser:derive-client` (browser-automation) - Reverse-engineer a website's internal API by recording browser traffic into a HAR file, then generate a standalone client or CLI that calls 
- `vercel-labs/agent-browser:dogfood` (software-dev) - Systematically explore and test a web application to find bugs, UX issues, and other problems. Use when asked to "dogfood", "QA", "explorato
- `vercel-labs/agent-browser:electron` (browser-automation) - Automate Electron desktop apps (VS Code, Slack, Discord, Figma, Notion, Spotify, etc.) using agent-browser via Chrome DevTools Protocol. Use
- `vercel-labs/agent-browser:modern-web-guidance` (browser-automation) - Apply Chrome's Modern Web Guidance to frontend code, then verify the built page in a real browser with agent-browser. Use when asked to buil
- `vercel-labs/agent-browser:poppy` (browser-automation) - Join a browser that agent-browser controls to a Personal Agent Protocol Session with the experimental `agent-browser poppy join` command. Us
- `vercel-labs/agent-browser:slack` (communication-collab) - Interact with Slack workspaces using browser automation. Use when the user needs to check unread channels, navigate Slack, send messages, ex
- `vercel-labs/agent-browser:vercel` (mlops-devops) - Access and test Vercel deployments with agent-browser, behind Deployment Protection or at a different feature flag variant. Use when a previ
- `vercel-labs/agent-browser:vercel-sandbox` (browser-automation) - Run agent-browser + Chrome inside Vercel Sandbox microVMs for browser automation from any Vercel-deployed app. Use when the user needs brows
- `vercel-labs/agent-browser:webmcp-gen` (browser-automation) - Build and validate experimental WebMCP tools for an existing web page. Use when an agent needs to expose a site's real workflows as page too
- `vercel-labs/agent-browser:agent-browser` (browser-automation) - Browser automation CLI for AI agents. Use when the user needs to interact with websites, including navigating pages, filling forms, clicking
- `anthropics/claude-plugins-official:access` (communication-collab) - Manage Discord channel access — approve pairings, edit allowlists, set DM/group policy. Use when the user asks to pair, approve someone, che
- `anthropics/claude-plugins-official:configure` (communication-collab) - Set up the Discord channel — save the bot token and review access policy. Use when the user pastes a Discord bot token, asks to configure Di
- `anthropics/claude-plugins-official:office-hours` (communication-collab) - Set up and run Claude Code office hours, including the calendar event when the champion's own calendar connector allows it. Use when a champ
- `anthropics/claude-plugins-official:routines` (productivity-automation) - Set up recurring champion routines as Claude Code scheduled tasks. Use when a champion wants work like a weekly patterns digest, a stale gui
- `anthropics/claude-plugins-official:breakdown-diagnosis` (ai-ml) - When a machine goes down, reads the sensor window before the failure, the asset's maintenance history including the free-text close-out note
- `anthropics/claude-plugins-official:breakdown-to-next-report` (data-analytics) - Runs the chain from a machine going down to the diagnosis landing in tomorrow's production report: reads the sensor window, the maintenance 
- `anthropics/claude-plugins-official:custom-connector` (meta-tooling) - Gets the plugin talking to a manufacturing system that has no vendor MCP, working down a seven-tier access ladder in order — vendor MCP, com
- `anthropics/claude-plugins-official:customer-inquiry-intake` (operations-business) - Reads a customer RFQ in whatever shape it arrived — a PDF drawing package, a 40-line spreadsheet, a portal export, a phone photo of a marked
- `anthropics/claude-plugins-official:daily-production-report` (data-analytics) - Produces the morning production report: output against plan by line, cell and product; OEE with availability, performance and quality shown 
- `anthropics/claude-plugins-official:data-consolidate` (data-analytics) - Joins the plant's scheduled exports and connector data into one working dataset — ERP items (NetSuite or Infor M3), sales orders, production
- `anthropics/claude-plugins-official:design-space-explore` (research-learning) - Generates a batch of CAD variants directly in Autodesk Fusion by applying changed parameters to an engineer's existing model, never designin
- `anthropics/claude-plugins-official:inspection-to-capa` (security) - Runs the quality chain end to end: writes the nonconformance against the requirement it violates, searches history at the moment of writing 

## Needs your approval

Ranked by impact (stars, velocity, cross-source mentions) + novelty vs what you already have + power (scripts, references) + vet score + fit to your profile.

| Rank | Skill | Pack | Stars | Vet | Why not auto | Approve |
|---|---|---|---|---|---|---|
| 127.95 | [morluto/rea:rea-ci-tests-audit](https://github.com/morluto/rea/tree/195c78736a99b0353d7d375eb1baadc27ea8dd55/.agents/skills/rea-ci-tests-audit) | software-dev | 506152 | pass 100 | owner not on trusted list | `promote morluto/rea:rea-ci-tests-audit` |
| 126.65 | [heygen-com/hyperframes:agent-wrapped](https://github.com/heygen-com/hyperframes/tree/b9c201737a7bb17cbef37eb00f79937ab266fee3/skills/community/agent-wrapped) | dev-workflow | 111296 | review 90 | owner not on trusted list; vet verdict REVIEW | `promote heygen-com/hyperframes:agent-wrapped` |
| 126.44 | [garrytan/gstack:ios-qa](https://github.com/garrytan/gstack/tree/6c7cbe33ea3b2b79799c6a38b6604b89a47fe9ca/ios-qa) | software-dev | 145201 | pass 96 | owner not on trusted list | `promote garrytan/gstack:ios-qa` |
| 125.55 | [morluto/rea:rea-analysis-optimization](https://github.com/morluto/rea/tree/195c78736a99b0353d7d375eb1baadc27ea8dd55/.agents/skills/rea-analysis-optimization) | operations-business | 506152 | pass 100 | owner not on trusted list | `promote morluto/rea:rea-analysis-optimization` |
| 125.45 | [K-Dense-AI/claude-scientific-skills:clinical-decision-support](https://github.com/K-Dense-AI/scientific-agent-skills/tree/e4e38c16181e688f379e7fbe287a9fae882b447d/skills/clinical-decision-support) | ai-ml | 61180 | pass 100 | owner not on trusted list | `promote K-Dense-AI/claude-scientific-skills:clinical-decision-support` |
| 125.45 | [K-Dense-AI/scientific-agent-skills:clinical-decision-support](https://github.com/K-Dense-AI/scientific-agent-skills/tree/e4e38c16181e688f379e7fbe287a9fae882b447d/skills/clinical-decision-support) | ai-ml | 61179 | pass 100 | owner not on trusted list | `promote K-Dense-AI/scientific-agent-skills:clinical-decision-support` |
| 124.63 | [morluto/rea:rea-changelog-update](https://github.com/morluto/rea/tree/195c78736a99b0353d7d375eb1baadc27ea8dd55/.agents/skills/rea-changelog-update) | mlops-devops | 506152 | pass 100 | owner not on trusted list | `promote morluto/rea:rea-changelog-update` |
| 123.94 | [code-yeongyu/oh-my-openagent:omo-relay](https://github.com/code-yeongyu/oh-my-openagent/tree/02e8e83d786ebcbcbf970ebec10e6bc0dba59d48/packages/omo-senpi/skills/omo-relay) | ai-ml | 71614 | pass 100 | owner not on trusted list | `promote code-yeongyu/oh-my-openagent:omo-relay` |
| 123.9 | [morluto/rea:rea-bug-fix](https://github.com/morluto/rea/tree/195c78736a99b0353d7d375eb1baadc27ea8dd55/.agents/skills/rea-bug-fix) | software-dev | 506152 | pass 100 | owner not on trusted list | `promote morluto/rea:rea-bug-fix` |
| 123.19 | [morluto/rea:rea-tool-design](https://github.com/morluto/rea/tree/195c78736a99b0353d7d375eb1baadc27ea8dd55/.agents/skills/rea-tool-design) | software-dev | 506152 | pass 100 | owner not on trusted list | `promote morluto/rea:rea-tool-design` |
| 123.15 | [cathrynlavery/diagram-design:diagram-design](https://github.com/cathrynlavery/diagram-design/tree/95425ddeaa260935288e498ac36f1a8a7cbd90e6/skills/diagram-design) | software-dev | 83313 | review 82 | owner not on trusted list; vet verdict REVIEW | `promote cathrynlavery/diagram-design:diagram-design` |
| 122.51 | [K-Dense-AI/claude-scientific-skills:autoskill](https://github.com/K-Dense-AI/scientific-agent-skills/tree/e4e38c16181e688f379e7fbe287a9fae882b447d/skills/autoskill) | operations-business | 61180 | pass 96 | owner not on trusted list | `promote K-Dense-AI/claude-scientific-skills:autoskill` |
| 122.51 | [K-Dense-AI/scientific-agent-skills:autoskill](https://github.com/K-Dense-AI/scientific-agent-skills/tree/e4e38c16181e688f379e7fbe287a9fae882b447d/skills/autoskill) | operations-business | 61179 | pass 96 | owner not on trusted list | `promote K-Dense-AI/scientific-agent-skills:autoskill` |
| 122.45 | [tt-a1i/archify:archify-pr](https://github.com/tt-a1i/archify/tree/35b223035dc0f99287838ed3d51f9ac373877ffe/archify-pr) | mlops-devops | 112861 | pass 88 | owner not on trusted list | `promote tt-a1i/archify:archify-pr` |
| 122.38 | [thedotmack/claude-mem:2026](https://github.com/thedotmack/claude-mem/tree/ce4fb23abd492ba9a8ac90b0ca38d74891d7a811/plugin/skills/2026) | productivity-automation | 123662 | pass 100 | owner not on trusted list | `promote thedotmack/claude-mem:2026` |

## Upstream changes to skills you already pin

- affaan-m/ECC:accessibility: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:agent-architecture-audit: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:agent-eval: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:agent-harness-construction: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:agent-introspection-debugging: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:agent-payment-x402: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:agent-runtime-gateway-smoke-test: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:agent-security-hardening: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:agent-self-evaluation: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:agent-sort: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:agentic-engineering: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:agentic-os: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:ai-first-engineering: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:ai-regression-testing: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:android-clean-architecture: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:angular-developer: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:api-connector-builder: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:api-design: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:architecture-decision-records: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:article-writing: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:automation-audit-ops: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:autonomous-agent-harness: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:autonomous-loops: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:backend-patterns: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:benchmark: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:benchmark-methodology: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:benchmark-optimization-loop: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:bengali-nlp: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:blender-motion-state-inspection: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:blueprint: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:brand-discovery: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:brand-voice: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:brownfield-retrospective: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:browser-qa: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:bun-runtime: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:canary-watch: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:carrier-relationship-management: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:change-impact: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:cisco-ios-patterns: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- affaan-m/ECC:ck: upstream moved to 6dbeeef5 but is now PASS (owner not on trusted list); pinned version kept
- google-gemini/gemini-cli:async-pr-review: upstream moved to 84cf74b1, clean, but ships scripts; pinned version kept until you re-approve
- google-gemini/gemini-cli:behavioral-evals: 1ae374fd -> 84cf74b1 (clean, trusted; re-pinned)
- google-gemini/gemini-cli:ci: upstream moved to 84cf74b1, clean, but ships scripts; pinned version kept until you re-approve
- google-gemini/gemini-cli:code-reviewer: 1ae374fd -> 84cf74b1 (clean, trusted; re-pinned)
- google-gemini/gemini-cli:docs-changelog: 1ae374fd -> 84cf74b1 (clean, trusted; re-pinned)
- google-gemini/gemini-cli:github-issue-creator: 1ae374fd -> 84cf74b1 (clean, trusted; re-pinned)
- google-gemini/gemini-cli:pr-address-comments: upstream moved to 84cf74b1, clean, but ships scripts; pinned version kept until you re-approve
- google-gemini/gemini-cli:pr-creator: 1ae374fd -> 84cf74b1 (clean, trusted; re-pinned)
- google-gemini/gemini-cli:review-duplication: 1ae374fd -> 84cf74b1 (clean, trusted; re-pinned)
- google-gemini/gemini-cli:string-reviewer: 1ae374fd -> 84cf74b1 (clean, trusted; re-pinned)
- google-gemini/gemini-cli:tui-tester: 1ae374fd -> 84cf74b1 (clean, trusted; re-pinned)
- google-gemini/gemini-cli:pirate-skill: 1ae374fd -> 84cf74b1 (clean, trusted; re-pinned)
- google-gemini/gemini-cli:critique: 1ae374fd -> 84cf74b1 (clean, trusted; re-pinned)
- google-gemini/gemini-cli:memory: 1ae374fd -> 84cf74b1 (clean, trusted; re-pinned)
- google-gemini/gemini-cli:metrics: 1ae374fd -> 84cf74b1 (clean, trusted; re-pinned)
- google-gemini/gemini-cli:prs: 1ae374fd -> 84cf74b1 (clean, trusted; re-pinned)
- google-gemini/gemini-cli:skill-creator: 1ae374fd -> 84cf74b1 (clean, trusted; re-pinned)
- google-gemini/gemini-cli:code_explorer: 1ae374fd -> 84cf74b1 (clean, trusted; re-pinned)
- google-gemini/gemini-cli:effort: 1ae374fd -> 84cf74b1 (clean, trusted; re-pinned)
- google-gemini/gemini-cli:spec_generator: 1ae374fd -> 84cf74b1 (clean, trusted; re-pinned)
- vercel-labs/agent-browser:agentcore: d0f06133 -> 04a1760c (clean, trusted; re-pinned)
- vercel-labs/agent-browser:derive-client: d0f06133 -> 04a1760c (clean, trusted; re-pinned)
- vercel-labs/agent-browser:dogfood: d0f06133 -> 04a1760c (clean, trusted; re-pinned)
- vercel-labs/agent-browser:electron: d0f06133 -> 04a1760c (clean, trusted; re-pinned)
- vercel-labs/agent-browser:modern-web-guidance: d0f06133 -> 04a1760c (clean, trusted; re-pinned)
- vercel-labs/agent-browser:poppy: d0f06133 -> 04a1760c (clean, trusted; re-pinned)
- vercel-labs/agent-browser:slack: d0f06133 -> 04a1760c (clean, trusted; re-pinned)
- vercel-labs/agent-browser:vercel: d0f06133 -> 04a1760c (clean, trusted; re-pinned)
- vercel-labs/agent-browser:vercel-sandbox: d0f06133 -> 04a1760c (clean, trusted; re-pinned)
- vercel-labs/agent-browser:webmcp-gen: d0f06133 -> 04a1760c (clean, trusted; re-pinned)
- vercel-labs/agent-browser:agent-browser: d0f06133 -> 04a1760c (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:access: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:configure: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:faq: upstream moved to c9308d8f but is now REVIEW (vet verdict REVIEW); pinned version kept
- anthropics/claude-plugins-official:hackathon: upstream moved to c9308d8f but is now REVIEW (vet verdict REVIEW); pinned version kept
- anthropics/claude-plugins-official:maturity: upstream moved to c9308d8f but is now REVIEW (vet verdict REVIEW); pinned version kept
- anthropics/claude-plugins-official:office-hours: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:patterns: upstream moved to c9308d8f but is now REVIEW (vet verdict REVIEW); pinned version kept
- anthropics/claude-plugins-official:routines: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:breakdown-diagnosis: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:breakdown-to-next-report: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:custom-connector: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:customer-inquiry-intake: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:daily-production-report: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:data-consolidate: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:design-space-explore: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:inspection-to-capa: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:morning-plant-pulse: upstream moved to c9308d8f, clean, but ships scripts; pinned version kept until you re-approve
- anthropics/claude-plugins-official:ncr-writeup: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:quote-build: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:rfq-to-quote: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:root-cause-capa: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:supplier-escape-to-alternate-source: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:supplier-quote-request: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:trade-study-report: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:claude-md-improver: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:attack-surface-analysis: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:ci-review: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:claude-security: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:hosted: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:install-cli: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:threat-model: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:cardputer-buddy: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/claude-plugins-official:m5-onboard: 5d3e5a8b -> c9308d8f (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:instrument-data-to-allotrope: upstream moved to cda82fc8, clean, but ships scripts; pinned version kept until you re-approve
- anthropics/knowledge-work-plugins:scientific-problem-selection: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:scvi-tools: upstream moved to cda82fc8, clean, but ships scripts; pinned version kept until you re-approve
- anthropics/knowledge-work-plugins:single-cell-rna-qc: upstream moved to cda82fc8, clean, but ships scripts; pinned version kept until you re-approve
- anthropics/knowledge-work-plugins:start: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:customer-escalation: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:customer-research: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:draft-response: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:kb-article: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:ticket-triage: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:analyze: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:build-dashboard: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:create-viz: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:data-context-extractor: upstream moved to cda82fc8, clean, but ships scripts; pinned version kept until you re-approve
- anthropics/knowledge-work-plugins:data-visualization: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:explore-data: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:sql-queries: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:statistical-analysis: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:validate-data: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:write-query: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:accessibility-review: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:design-critique: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:design-handoff: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:design-system: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:research-synthesis: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:user-research: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- anthropics/knowledge-work-plugins:ux-copy: ac1fedc8 -> cda82fc8 (clean, trusted; re-pinned)
- huggingface/skills:hf-cloud-python-env-setup: upstream moved to a3699594, clean, but ships scripts; pinned version kept until you re-approve
- huggingface/skills:hf-cloud-sagemaker-deployment-planner: b6c2970a -> a3699594 (clean, trusted; re-pinned)
- huggingface/skills:hf-cloud-sagemaker-iam-preflight: upstream moved to a3699594, clean, but ships scripts; pinned version kept until you re-approve
- huggingface/skills:hf-cloud-serving-image-selection: upstream moved to a3699594, clean, but ships scripts; pinned version kept until you re-approve
- huggingface/skills:hf-mem: b6c2970a -> a3699594 (clean, trusted; re-pinned)
- huggingface/skills:huggingface-datasets: b6c2970a -> a3699594 (clean, trusted; re-pinned)
- huggingface/skills:huggingface-gradio: b6c2970a -> a3699594 (clean, trusted; re-pinned)
- huggingface/skills:huggingface-papers: b6c2970a -> a3699594 (clean, trusted; re-pinned)
- huggingface/skills:huggingface-spaces: b6c2970a -> a3699594 (clean, trusted; re-pinned)
- huggingface/skills:huggingface-trackio: b6c2970a -> a3699594 (clean, trusted; re-pinned)
- huggingface/skills:huggingface-vision-trainer: upstream moved to a3699594, clean, but ships scripts; pinned version kept until you re-approve
- huggingface/skills:huggingface-zerogpu: b6c2970a -> a3699594 (clean, trusted; re-pinned)
- huggingface/skills:transformers-js: b6c2970a -> a3699594 (clean, trusted; re-pinned)
- huggingface/skills:trl-training: b6c2970a -> a3699594 (clean, trusted; re-pinned)
- huggingface/skills:hf-share-trace: b6c2970a -> a3699594 (clean, trusted; re-pinned)
- huggingface/skills:hf-space-static: b6c2970a -> a3699594 (clean, trusted; re-pinned)
- huggingface/skills:hf-jobs: b6c2970a -> a3699594 (clean, trusted; re-pinned)
- huggingface/skills:hf-sandbox: b6c2970a -> a3699594 (clean, trusted; re-pinned)
- huggingface/skills:hf-space-artifact: b6c2970a -> a3699594 (clean, trusted; re-pinned)
- tt-a1i/archify:simplify-codebase: upstream moved to 35b22303 but is now PASS (owner not on trusted list); pinned version kept
- microsoft/skills:applicationinsights-web-ts: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:cloud-solution-architect: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:continual-learning: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:copilot-sdk: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:debugview: upstream moved to a50fc3f3, clean, but ships scripts; pinned version kept until you re-approve
- microsoft/skills:entra-agent-id: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:frontend-design-review: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:github-issue-creator: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:kql: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:microsoft-docs: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:podcast-generation: upstream moved to a50fc3f3, clean, but ships scripts; pinned version kept until you re-approve
- microsoft/skills:skill-creator: upstream moved to a50fc3f3, clean, but ships scripts; pinned version kept until you re-approve
- microsoft/skills:aks-cost-optimization: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:aks-gpu-inference: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:aks-known-issues: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:aks-network-capture: upstream moved to a50fc3f3, clean, but ships scripts; pinned version kept until you re-approve
- microsoft/skills:aks-troubleshooting: upstream moved to a50fc3f3, clean, but ships scripts; pinned version kept until you re-approve
- microsoft/skills:azure-search-nav: upstream moved to a50fc3f3, clean, but ships scripts; pinned version kept until you re-approve
- microsoft/skills:azure-advisor: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:azure-advisor-actionability: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:azure-advisor-cost-optimization: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:cost-analysis: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:cost-estimation: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:cost-governance: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:cost-optimization: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:azure-kusto-graph: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:azure-kusto-irql: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:azure-kusto-irql-graph: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:azure-local: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:azure-local-multi-rack: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:assess-observability-health: upstream moved to a50fc3f3, clean, but ships scripts; pinned version kept until you re-approve
- microsoft/skills:connect-observability: upstream moved to a50fc3f3, clean, but ships scripts; pinned version kept until you re-approve
- microsoft/skills:troubleshoot-observability: upstream moved to a50fc3f3, clean, but ships scripts; pinned version kept until you re-approve
- microsoft/skills:verify-observability-fix: upstream moved to a50fc3f3, clean, but ships scripts; pinned version kept until you re-approve
- microsoft/skills:azure-ai-agents-persistent-dotnet: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:azure-ai-document-intelligence-dotnet: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:azure-ai-openai-dotnet: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:azure-ai-projects-dotnet: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- microsoft/skills:azure-ai-voicelive-dotnet: 97ff8659 -> a50fc3f3 (clean, trusted; re-pinned)
- vercel-labs/skills:find-skills: 5a666782 -> fbf1a44b (clean, trusted; re-pinned)
- vercel-labs/skills:pr-labeling: 5a666782 -> fbf1a44b (clean, trusted; re-pinned)
- vercel-labs/skills:triage: 5a666782 -> fbf1a44b (clean, trusted; re-pinned)
- microsoft/playwright-cli:playwright-cli: 08f3db17 -> d699ce8a (clean, trusted; re-pinned)
- microsoft/playwright-cli:dev: 08f3db17 -> d699ce8a (clean, trusted; re-pinned)
- google-gemini/gemini-skills:gemini-api-dev: e9035ea4 -> f4f25e3c (clean, trusted; re-pinned)
- google-gemini/gemini-skills:gemini-live-api-dev: e9035ea4 -> f4f25e3c (clean, trusted; re-pinned)
- google-gemini/gemini-skills:gemini-omni-flash-api: upstream moved to f4f25e3c, clean, but ships scripts; pinned version kept until you re-approve
- google-gemini/gemini-skills:genie-4-live-world: e9035ea4 -> f4f25e3c (clean, trusted; re-pinned)
- modelcontextprotocol/specification:draft-sep: 583690ba -> 4f018122 (clean, trusted; re-pinned)
- modelcontextprotocol/specification:search-mcp-github: 583690ba -> 4f018122 (clean, trusted; re-pinned)

## Quarantined (failed vetting - do not install)

- `anthropics/knowledge-work-plugins:nextflow-development`: exec-remote (scripts/check_environment.py:120)
- `mvanhorn/last30days-skill:last30days`: cred-paths (scripts/lib/cookie_extract.py:72), exec-obfuscated (scripts/lib/transcribe.py:144)
- `coreyhaines31/marketingskills:directory-submissions`: exfil-sink (references/submission-tracker-template.csv:159)
- `thedotmack/claude-mem:openclaw`: exec-remote (install.sh:491), exec-remote (install.sh:494), exec-remote (install.sh:551)
- `thedotmack/claude-mem:do`: no-skill-md (:0), symlink (SKILL.md:0)
- `thedotmack/claude-mem:agent-cost-report`: cred-paths (scripts/tests/test_render.py:163)
- `thedotmack/claude-mem:mode-creator`: exfil-sink (scripts/configure-telegram.mjs:108)
- `thedotmack/claude-mem:request-progress`: cred-paths (scripts/request-groups.mjs:2412), cred-paths (scripts/request-groups.mjs:2420), exfil-sink (scripts/request-groups.mjs:2534)
- `career-ops-hq/career-ops:career-ops`: no-skill-md (:0), symlink (SKILL.md:0)
- `garrytan/gstack:gstack`: exec-remote (.github/docker/Dockerfile.ci:196), exfil-sink (CHANGELOG.md:19646), cred-paths (benchmark-models/SKILL.md.tmpl:97)
- `garrytan/gstack:benchmark-models`: cred-paths (SKILL.md.tmpl:97)
- `garrytan/gstack:browse`: inj-override (src/cli.ts:1529), exfil-sink (src/content-security.ts:315), exfil-sink (src/content-security.ts:317)
- `garrytan/gstack:careful`: destructive (SKILL.md.tmpl:65), exec-remote (SKILL.md.tmpl:67), destructive (bin/check-careful.sh:51)
- `garrytan/gstack:digital-twin`: raw-ip-url (references/tool-recipes.md:10)
- `garrytan/gstack:gstack-upgrade`: exec-remote (SKILL.md.tmpl:185)
- `addyosmani/agent-skills:source-driven-development`: inj-override (SKILL.md:111)
- `nexu-io/open-design:docs-page`: exec-remote (example.html:83)
- `heygen-com/hyperframes:media-use`: cred-paths (audio/scripts/lib/audio-carve.mjs:5), cred-paths (scripts/lib/received-env.mjs:294), cred-paths (scripts/lib/received-env.mjs:327)
- `heygen-com/hyperframes:frost-sequence-camera-orbit`: exec-obfuscated (assets/frost.js:1063)
- `KnowifyLab/Understand-Anything:understand-domain`: persistence (extract-domain-context.py:106)
- `code-yeongyu/oh-my-openagent:ultrawork`: inj-override (SKILL.md:21)
- `code-yeongyu/oh-my-openagent:data-scientist`: exec-remote (scripts/setup-uv.ps1:28), exec-remote (scripts/setup-uv.sh:39), exec-remote (scripts/setup-uv.sh:41)
- `code-yeongyu/oh-my-openagent:frontend`: exec-remote (scripts/perfection/lighthouse-audit.py:13)
- `code-yeongyu/oh-my-openagent:programming`: exec-remote (scripts/go/new-project.ts:8), exec-remote (scripts/python/new-project.ts:6), exec-remote (scripts/python/new-project.ts:7)
- `code-yeongyu/oh-my-openagent:ultimate-browsing`: cred-paths (engine/content_safety.py:52), cred-paths (engine/content_safety.py:70), inj-override (engine/tests/test_untrusted_marker.py:27)

## Trending (stars gained since first sighting)

- morluto/rea: +132476 (506152 total)
- pbakaus/impeccable: +43451 (129044 total)
- DietrichGebert/ponytail: +42607 (217469 total)
- obra/superpowers: +37257 (341538 total)
- heygen-com/hyperframes: +33895 (111296 total)
- leonxlnx/taste-skill: +30208 (131864 total)
- mattpocock/skills: +27475 (331013 total)
- anthropics/skills: +27067 (210390 total)

## Open skill requests searched for

- MLOps experiment tracking and model registry (MLflow, Weights & Biases) (https://github.com/Soum-Code/master-skill-hub/issues/5)

## Source health

| Source | Status |
|---|---|
| watchlist | ok: 15 repos |
| github | ok: 52 searches, 281 hits |
| awesome | ok: VoltAgent/awesome-agent-skills: 39 new; heilcheng/awesome-agent-skills: 0 new; BehiSecc/awesome-claude-skills: 0 new; ComposioHQ/awesome-claude-skills: 0 new; travisvn/awesome-claude-skills: 0 new; hesreallyhim/awesome-claude-code: 0 new; rohitg00/awesome-claude-code-toolkit: 320 new; github/awesome-copilot: 0 new |
| hackernews | ok: 19 hits |
| devto | ok: 23 hits |
| lobsters | ok: 0 hits |
| mastodon | ok: 13 hits |
| npm | ok: 115 hits |
| reddit | blocked: Reddit refuses anonymous cloud requests (add REDDIT_CLIENT_ID/REDDIT_CLIENT_SECRET to enable) |
| bluesky | skipped: no BSKY_HANDLE / BSKY_APP_PASSWORD secret |
| youtube | skipped: no YOUTUBE_API_KEY secret |
| issues | ok: 0 hits, 1 requests |

## Notes

- anthropics/claude-code: no SKILL.md found
- anthropics/claude-plugins-official:claude-automation-recommender: same skill as 'claude-code-setup:claude-automation-recommender' already in registry, not added
- anthropics/knowledge-work-plugins:cowork-plugin-customizer: same skill as 'cowork-plugin-management:cowork-plugin-customizer' already in registry, not added
- anthropics/knowledge-work-plugins:create-cowork-plugin: same skill as 'cowork-plugin-management:create-cowork-plugin' already in registry, not added
- anthropics/knowledge-work-plugins:architecture: same skill as 'engineering:architecture' already in registry, not added
- anthropics/knowledge-work-plugins:code-review: same skill as 'engineering:code-review' already in registry, not added
- anthropics/knowledge-work-plugins:debug: same skill as 'engineering:debug' already in registry, not added
- anthropics/knowledge-work-plugins:deploy-checklist: same skill as 'engineering:deploy-checklist' already in registry, not added
- anthropics/knowledge-work-plugins:documentation: same skill as 'engineering:documentation' already in registry, not added
- anthropics/knowledge-work-plugins:incident-response: same skill as 'engineering:incident-response' already in registry, not added
- anthropics/knowledge-work-plugins:standup: same skill as 'engineering:standup' already in registry, not added
- anthropics/knowledge-work-plugins:system-design: same skill as 'engineering:system-design' already in registry, not added
- anthropics/knowledge-work-plugins:tech-debt: same skill as 'engineering:tech-debt' already in registry, not added
- anthropics/knowledge-work-plugins:testing-strategy: same skill as 'engineering:testing-strategy' already in registry, not added
- microsoft/skills:mcp-builder: same skill as 'example-skills:mcp-builder' already in registry, not added
- jnuyens/gsd-plugin:add-backlog: same skill as 'bm:add-backlog' already in registry, not added
- jnuyens/gsd-plugin:add-phase: same skill as 'bm:add-phase' already in registry, not added
- jnuyens/gsd-plugin:add-tests: same skill as 'bm:add-tests' already in registry, not added
- jnuyens/gsd-plugin:add-todo: same skill as 'bm:add-todo' already in registry, not added
- jnuyens/gsd-plugin:ai-integration-phase: same skill as 'bm:ai-integration-phase' already in registry, not added
- jnuyens/gsd-plugin:analyze-dependencies: same skill as 'bm:analyze-dependencies' already in registry, not added
- jnuyens/gsd-plugin:audit-fix: same skill as 'bm:audit-fix' already in registry, not added
- jnuyens/gsd-plugin:audit-milestone: same skill as 'bm:audit-milestone' already in registry, not added
- jnuyens/gsd-plugin:audit-uat: same skill as 'bm:audit-uat' already in registry, not added
- jnuyens/gsd-plugin:autonomous: same skill as 'bm:autonomous' already in registry, not added
- jnuyens/gsd-plugin:check-todos: same skill as 'bm:check-todos' already in registry, not added
- jnuyens/gsd-plugin:cleanup: same skill as 'bm:cleanup' already in registry, not added
- jnuyens/gsd-plugin:code-review: same skill as 'bm:code-review' already in registry, not added
- jnuyens/gsd-plugin:code-review-fix: same skill as 'bm:code-review-fix' already in registry, not added
- jnuyens/gsd-plugin:complete-milestone: same skill as 'bm:complete-milestone' already in registry, not added
- jnuyens/gsd-plugin:debug: same skill as 'bm:debug' already in registry, not added
- jnuyens/gsd-plugin:discuss-phase: same skill as 'bm:discuss-phase' already in registry, not added
- jnuyens/gsd-plugin:do: same skill as 'bm:do' already in registry, not added
- jnuyens/gsd-plugin:docs-update: same skill as 'bm:docs-update' already in registry, not added
- jnuyens/gsd-plugin:eval-review: same skill as 'bm:eval-review' already in registry, not added
- jnuyens/gsd-plugin:execute-phase: same skill as 'bm:execute-phase' already in registry, not added
- jnuyens/gsd-plugin:explore: same skill as 'bm:explore' already in registry, not added
- jnuyens/gsd-plugin:extract-learnings: same skill as 'bm:extract_learnings' already in registry, not added
- jnuyens/gsd-plugin:fast: same skill as 'bm:fast' already in registry, not added
- jnuyens/gsd-plugin:forensics: same skill as 'bm:forensics' already in registry, not added

---
_Approve with `python -m skillhub promote <id>` or the **promote** workflow. "Verified" means static checks passed at a pinned commit; read the skill before trusting it with anything sensitive._