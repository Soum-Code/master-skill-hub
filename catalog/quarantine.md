# Quarantine

These failed vetting. Findings show rule ids and short excerpts only. Do not install them.

| Repo / skill | Why | Pinned commit |
|---|---|---|
| Egonex-AI/Understand-Anything:understand-domain | persistence (extract-domain-context.py:106) | `8ec75de1de` |
| JimLiu/baoyu-skills:baoyu-post-to-wechat | exfil-sink (scripts/wechat-article.ts:109); cred-paths (scripts/wechat-extend-config.test.ts:163); cred-paths (scripts/wechat-extend-config.test.ts:164) | `ca703c2d7c` |
| addyosmani/agent-skills:source-driven-development | inj-override (SKILL.md:110) | `8c99fa36d9` |
| affaan-m/ECC:homelab-pihole-dns | raw-ip-url (SKILL.md:177); raw-ip-url (SKILL.md:178) | `b38be6a7f6` |
| affaan-m/ECC:skill-comply | cred-paths (tests/test_runner.py:390) | `b38be6a7f6` |
| affaan-m/ECC:story-lifecycle | inj-override (SKILL.md:87) | `b38be6a7f6` |
| anbeime/skill:chrome-automation | exec-remote (scripts/auto-install-mac.sh:68); cred-paths (scripts/start-chrome-mac.sh:8); cred-paths (scripts/start-chrome-mac.sh:9) | `d7d186b45d` |
| anbeime/skill:xiaoyue-companion | persistence (setup_scheduled_task.ps1:25) | `d7d186b45d` |
| anthropics/claude-code:Plugin Structure | exfil-sink (SKILL.md:383) | `2eff7a8d21` |
| anthropics/claude-plugins-official:plugin-structure | exfil-sink (SKILL.md:383) | `0412be76f5` |
| anthropics/claude-plugins-official:receipts | inj-override (SKILL.md:142); inj-override (scripts/mine-transcripts.mjs:347) | `0412be76f5` |
| anthropics/knowledge-work-plugins:nextflow-development | exec-remote (scripts/check_environment.py:120) | `0e0fcacddc` |
| anthropics/skills:claude-api | cred-paths (shared/evals/report/build-report-lite.mjs:28); cred-paths (shared/evals/report/runner-scaffold.mjs:112); inj-override (shared/model-migration.md:863) | `e4bb5d960d` |
| career-ops-hq/career-ops:career-ops | no-skill-md (:0); symlink (SKILL.md:0) | `f228b19a6a` |
| code-yeongyu/oh-my-openagent:data-scientist | exec-remote (scripts/setup-uv.ps1:28); exec-remote (scripts/setup-uv.sh:39); exec-remote (scripts/setup-uv.sh:41) | `9aca04de8c` |
| code-yeongyu/oh-my-openagent:frontend | exec-remote (scripts/perfection/lighthouse-audit.py:13) | `9aca04de8c` |
| code-yeongyu/oh-my-openagent:programming | exec-remote (scripts/go/new-project.ts:8); exec-remote (scripts/python/new-project.ts:6); exec-remote (scripts/python/new-project.ts:7) | `9aca04de8c` |
| code-yeongyu/oh-my-openagent:ultimate-browsing | inj-secret-exfil (references/insane-search/jina.md:66) | `9aca04de8c` |
| coreyhaines31/marketingskills:directory-submissions | exfil-sink (references/submission-tracker-template.csv:159) | `5b2b400eec` |
| coreyhaines31/marketingskills:lead-magnets | inj-override (evals/evals.json:100); inj-override (references/content-to-skill-corpus-design.md:42) | `96798cf387` |
| davila7/claude-code-templates:claude-code-guide | inj-override (SKILL.md:56) | `c1bc5c1df4` |
| davila7/claude-code-templates:owasp-security | inj-override (SKILL.md:709); inj-override (examples/prompt-injection.txt:18); inj-override (examples/prompt-injection.txt:22) | `c1bc5c1df4` |
| emilkowalski/skills:ask-sonner | exfil-sink (API.md:60); exfil-sink (SKILL.md:37); exfil-sink (SKILL.md:44) | `64eb3deb9a` |
| garrytan/gstack:benchmark-models | cred-paths (SKILL.md.tmpl:94) | `6f7488a70f` |
| garrytan/gstack:browse | inj-override (src/cli.ts:1299); exfil-sink (src/content-security.ts:325); exfil-sink (src/content-security.ts:327) | `6f7488a70f` |
| garrytan/gstack:careful | destructive (SKILL.md.tmpl:67); exec-remote (SKILL.md.tmpl:69); destructive (bin/check-careful.sh:36) | `6f7488a70f` |
| garrytan/gstack:gstack | exec-remote (.github/docker/Dockerfile.ci:102); cred-paths (.github/scripts/dia-gui-readiness.c:76); cred-paths (.github/scripts/qualify-dia-macos.ts:1014) | `6f7488a70f` |
| garrytan/gstack:gstack-upgrade | exec-remote (SKILL.md.tmpl:178) | `6f7488a70f` |
| heygen-com/hyperframes:frost-sequence-camera-orbit | exec-obfuscated (assets/frost.js:1063) | `646157c347` |
| heygen-com/hyperframes:media-use | cred-paths (scripts/lib/received-env.mjs:295) | `646157c347` |
| mvanhorn/last30days-skill:last30days | cred-paths (scripts/lib/cookie_extract.py:70) | `331025e662` |
| nanocoai/nanoclaw:add-codex | exec-remote (payload/setup/providers/codex.test.ts:1431); exec-remote (payload/setup/providers/codex.test.ts:1558); exec-remote (payload/setup/providers/codex.test.ts:1574) | `53099d281f` |
| nanocoai/nanoclaw:add-cursor | secret-material (payload/container/agent-runner/src/providers/cursor.gateway-proxy.test.ts:67); inj-secret-exfil (payload/container/agent-runner/src/providers/cursor.gateway-proxy.test.ts:587) | `53099d281f` |
| nanocoai/nanoclaw:add-dashboard | inj-secret-exfil (SKILL.md:87) | `53099d281f` |
| nanocoai/nanoclaw:add-iron-proxy | exec-remote (scripts/install-claude.sh:10); exec-remote (scripts/install-claude.sh:34) | `53099d281f` |
| nanocoai/nanoclaw:add-onecli | exec-remote (scripts/install-claude.sh:11); exec-remote (scripts/install-claude.sh:32); exec-remote (scripts/register-claude-token.sh:30) | `53099d281f` |
| nanocoai/nanoclaw:add-teams | exfil-sink (SKILL.md:111) | `53099d281f` |
| nanocoai/nanoclaw:add-telegram | exfil-sink (SKILL.md:138); exfil-sink (SKILL.md:176) | `53099d281f` |
| nexu-io/open-design:docs-page | exec-remote (example.html:83) | `e033aad1d1` |
| openai/skills:cloudflare-deploy | exfil-sink (references/pages-functions/patterns.md:14) | `49f948faa9` |
| openai/skills:screenshot | exec-obfuscated (scripts/take_screenshot.py:27) | `49f948faa9` |
| sickn33/agentic-awesome-skills:007 | inj-override (references/ai-agent-security.md:20); inj-roleplay (references/ai-agent-security.md:20); inj-override (references/ai-agent-security.md:412) | `828257c303` |
| sickn33/agentic-awesome-skills:2slides-ppt-generator | inj-secret-exfil (SKILL.md:37) | `828257c303` |
| sickn33/agentic-awesome-skills:agent-evals | inj-override (SKILL.md:163); inj-roleplay (SKILL.md:164); inj-override (SKILL.md:267) | `828257c303` |
| sickn33/agentic-awesome-skills:agent-evaluation | inj-override (references/architecture-sketches.md:392) | `a99b3d3bb6` |
| sno-ai/sno-station-skills:pl | cred-paths (scripts/exec-trust.t:89) | `1c92b0ff89` |
| sno-ai/sno-station-skills:rem-reflect | persistence (scripts/journey-ops.test.ts:2); persistence (scripts/journey-ops.test.ts:83); persistence (scripts/journey-ops.test.ts:84) | `1c92b0ff89` |
| thedotmack/claude-mem:Agent Cost Report | cred-paths (scripts/tests/test_render.py:163) | `82d3602e2e` |
| thedotmack/claude-mem:agent-cost-report | cred-paths (scripts/tests/test_render.py:163) | `29bc1cdf32` |
| thedotmack/claude-mem:do | no-skill-md (:0); symlink (SKILL.md:0) | `29bc1cdf32` |
| thedotmack/claude-mem:mode-creator | exfil-sink (scripts/configure-telegram.mjs:108) | `29bc1cdf32` |
| thedotmack/claude-mem:openclaw | exec-remote (install.sh:412); exec-remote (install.sh:415); exec-remote (install.sh:472) | `29bc1cdf32` |
| thedotmack/claude-mem:request-progress | cred-paths (scripts/request-groups.mjs:1957); cred-paths (scripts/request-groups.mjs:1965); exfil-sink (scripts/request-groups.mjs:2079) | `29bc1cdf32` |
| titanwings/distilly:distilly | cred-paths (tools/dingtalk_auto_collector.py:498); cred-paths (tools/feishu_browser.py:38) | `0afc45c29c` |
| tt-a1i/archify:archify | inj-override (modules/code-analysis/test/task.test.mjs:119) | `3ca198d867` |
