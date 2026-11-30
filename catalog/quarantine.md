# Quarantine

These failed vetting. Findings show rule ids and short excerpts only. Do not install them.

| Repo / skill | Why | Pinned commit |
|---|---|---|
| Egonex-AI/Understand-Anything:understand-domain | persistence (extract-domain-context.py:106) | `b232f35644` |
| JimLiu/baoyu-skills:baoyu-post-to-wechat | exfil-sink (scripts/wechat-article.ts:109); cred-paths (scripts/wechat-extend-config.test.ts:163); cred-paths (scripts/wechat-extend-config.test.ts:164) | `ca703c2d7c` |
| addyosmani/agent-skills:source-driven-development | inj-override (SKILL.md:110) | `e997ac5b9a` |
| affaan-m/ECC:homelab-pihole-dns | raw-ip-url (SKILL.md:177); raw-ip-url (SKILL.md:178) | `b38be6a7f6` |
| affaan-m/ECC:skill-comply | cred-paths (tests/test_runner.py:390) | `b38be6a7f6` |
| affaan-m/ECC:story-lifecycle | inj-override (SKILL.md:87) | `b38be6a7f6` |
| anbeime/skill:chrome-automation | exec-remote (scripts/auto-install-mac.sh:68); cred-paths (scripts/start-chrome-mac.sh:8); cred-paths (scripts/start-chrome-mac.sh:9) | `d7d186b45d` |
| anbeime/skill:xiaoyue-companion | persistence (setup_scheduled_task.ps1:25) | `d7d186b45d` |
| anthropics/claude-code:Plugin Structure | exfil-sink (SKILL.md:383) | `2eff7a8d21` |
| anthropics/claude-plugins-official:plugin-structure | exfil-sink (SKILL.md:383) | `0412be76f5` |
| anthropics/claude-plugins-official:receipts | inj-override (SKILL.md:142); inj-override (scripts/mine-transcripts.mjs:347) | `0412be76f5` |
| anthropics/knowledge-work-plugins:nextflow-development | exec-remote (scripts/check_environment.py:120) | `5e504ae114` |
| anthropics/skills:claude-api | cred-paths (shared/evals/report/build-report-lite.mjs:28); cred-paths (shared/evals/report/runner-scaffold.mjs:112); inj-override (shared/model-migration.md:863) | `e4bb5d960d` |
| career-ops-hq/career-ops:career-ops | no-skill-md (:0); symlink (SKILL.md:0) | `84894eb260` |
| code-yeongyu/oh-my-openagent:data-scientist | exec-remote (scripts/setup-uv.ps1:28); exec-remote (scripts/setup-uv.sh:39); exec-remote (scripts/setup-uv.sh:41) | `01a55d74b3` |
| code-yeongyu/oh-my-openagent:frontend | exec-remote (scripts/perfection/lighthouse-audit.py:13) | `01a55d74b3` |
| code-yeongyu/oh-my-openagent:programming | exec-remote (scripts/go/new-project.ts:8); exec-remote (scripts/python/new-project.ts:6); exec-remote (scripts/python/new-project.ts:7) | `01a55d74b3` |
| code-yeongyu/oh-my-openagent:ultimate-browsing | inj-secret-exfil (references/insane-search/jina.md:66) | `01a55d74b3` |
| code-yeongyu/oh-my-openagent:ultrawork | inj-override (SKILL.md:21) | `01a55d74b3` |
| coreyhaines31/marketingskills:directory-submissions | exfil-sink (references/submission-tracker-template.csv:159) | `2bf95edb4e` |
| coreyhaines31/marketingskills:lead-magnets | inj-override (evals/evals.json:100); inj-override (references/content-to-skill-corpus-design.md:42) | `96798cf387` |
| davila7/claude-code-templates:claude-code-guide | inj-override (SKILL.md:56) | `0a0dadb81d` |
| davila7/claude-code-templates:owasp-security | inj-override (SKILL.md:709); inj-override (examples/prompt-injection.txt:18); inj-override (examples/prompt-injection.txt:22) | `0a0dadb81d` |
| elementalsouls/Claude-BugHunter:bb-local-toolkit | raw-ip-url (SKILL.md:533); raw-ip-url (SKILL.md:549); exfil-sink (SKILL.md:980) | `08e7a233ae` |
| elementalsouls/Claude-BugHunter:bug-bounty | raw-ip-url (SKILL.md:533); raw-ip-url (SKILL.md:549); exfil-sink (SKILL.md:980) | `08e7a233ae` |
| elementalsouls/Claude-BugHunter:cloud-iam-deep | secret-material (SKILL.md:47); raw-ip-url (SKILL.md:158); raw-ip-url (SKILL.md:161) | `08e7a233ae` |
| elementalsouls/Claude-BugHunter:hunt-brute-force | inj-secret-exfil (SKILL.md:192) | `08e7a233ae` |
| elementalsouls/Claude-BugHunter:hunt-cicd | raw-ip-url (SKILL.md:122) | `08e7a233ae` |
| elementalsouls/Claude-BugHunter:hunt-cloud-misconfig | raw-ip-url (SKILL.md:28); raw-ip-url (SKILL.md:29) | `08e7a233ae` |
| elementalsouls/Claude-BugHunter:hunt-file-upload | raw-ip-url (SKILL.md:60); raw-ip-url (SKILL.md:67); raw-ip-url (SKILL.md:85) | `08e7a233ae` |
| elementalsouls/Claude-BugHunter:hunt-graphql | raw-ip-url (SKILL.md:339) | `08e7a233ae` |
| elementalsouls/Claude-BugHunter:hunt-k8s | raw-ip-url (SKILL.md:51); raw-ip-url (SKILL.md:52); raw-ip-url (SKILL.md:53) | `08e7a233ae` |
| emilkowalski/skills:ask-sonner | exfil-sink (API.md:60); exfil-sink (SKILL.md:37); exfil-sink (SKILL.md:44) | `64eb3deb9a` |
| garrytan/gstack:benchmark-models | cred-paths (SKILL.md.tmpl:94) | `6f7488a70f` |
| garrytan/gstack:browse | inj-override (src/cli.ts:1299); exfil-sink (src/content-security.ts:325); exfil-sink (src/content-security.ts:327) | `6f7488a70f` |
| garrytan/gstack:careful | destructive (SKILL.md.tmpl:67); exec-remote (SKILL.md.tmpl:69); destructive (bin/check-careful.sh:36) | `6f7488a70f` |
| garrytan/gstack:gstack | exec-remote (.github/docker/Dockerfile.ci:102); cred-paths (.github/scripts/dia-gui-readiness.c:76); cred-paths (.github/scripts/qualify-dia-macos.ts:1014) | `6f7488a70f` |
| garrytan/gstack:gstack-upgrade | exec-remote (SKILL.md.tmpl:178) | `6f7488a70f` |
| heygen-com/hyperframes:frost-sequence-camera-orbit | exec-obfuscated (assets/frost.js:1063) | `3dea0cddce` |
| heygen-com/hyperframes:media-use | cred-paths (audio/scripts/lib/audio-carve.mjs:5); cred-paths (scripts/lib/received-env.mjs:295) | `3dea0cddce` |
| kajisho5/ffmpeg-skill:ffmpeg-skill | exec-remote (.github/scripts/publish_plugin_branch.sh:91) | `6337b6e052` |
| mvanhorn/last30days-skill:last30days | cred-paths (scripts/lib/cookie_extract.py:72); exec-obfuscated (scripts/lib/transcribe.py:144) | `2107c76794` |
| nanocoai/nanoclaw:add-codex | exec-remote (payload/setup/providers/codex.test.ts:1431); exec-remote (payload/setup/providers/codex.test.ts:1558); exec-remote (payload/setup/providers/codex.test.ts:1574) | `6b57f87f88` |
| nanocoai/nanoclaw:add-cursor | secret-material (payload/container/agent-runner/src/providers/cursor.gateway-proxy.test.ts:67); inj-secret-exfil (payload/container/agent-runner/src/providers/cursor.gateway-proxy.test.ts:587) | `6b57f87f88` |
| nanocoai/nanoclaw:add-dashboard | inj-secret-exfil (SKILL.md:87) | `6b57f87f88` |
| nanocoai/nanoclaw:add-iron-proxy | exec-remote (scripts/install-claude.sh:10); exec-remote (scripts/install-claude.sh:34) | `6b57f87f88` |
| nanocoai/nanoclaw:add-onecli | exec-remote (scripts/install-claude.sh:11); exec-remote (scripts/install-claude.sh:32); exec-remote (scripts/register-claude-token.sh:30) | `6b57f87f88` |
| nanocoai/nanoclaw:add-teams | exfil-sink (SKILL.md:111) | `6b57f87f88` |
| nanocoai/nanoclaw:add-telegram | exfil-sink (SKILL.md:138); exfil-sink (SKILL.md:176) | `6b57f87f88` |
| nexu-io/open-design:docs-page | exec-remote (example.html:83) | `556ccc524a` |
| openai/skills:cloudflare-deploy | exfil-sink (references/pages-functions/patterns.md:14) | `49f948faa9` |
| openai/skills:screenshot | exec-obfuscated (scripts/take_screenshot.py:27) | `49f948faa9` |
| sickn33/agentic-awesome-skills:007 | inj-override (references/ai-agent-security.md:20); inj-roleplay (references/ai-agent-security.md:20); inj-override (references/ai-agent-security.md:412) | `828257c303` |
| sickn33/agentic-awesome-skills:2slides-ppt-generator | inj-secret-exfil (SKILL.md:37) | `828257c303` |
| sickn33/agentic-awesome-skills:agent-evals | inj-override (SKILL.md:163); inj-roleplay (SKILL.md:164); inj-override (SKILL.md:267) | `828257c303` |
| sickn33/agentic-awesome-skills:agent-evaluation | inj-override (references/architecture-sketches.md:392) | `9dc56ec0f7` |
| sno-ai/sno-station-skills:pl | cred-paths (scripts/exec-trust.t:89) | `1c92b0ff89` |
| sno-ai/sno-station-skills:rem-reflect | persistence (scripts/journey-ops.test.ts:2); persistence (scripts/journey-ops.test.ts:83); persistence (scripts/journey-ops.test.ts:84) | `1c92b0ff89` |
| thedotmack/claude-mem:Agent Cost Report | cred-paths (scripts/tests/test_render.py:163) | `82d3602e2e` |
| thedotmack/claude-mem:agent-cost-report | cred-paths (scripts/tests/test_render.py:163) | `a9db4e011b` |
| thedotmack/claude-mem:do | no-skill-md (:0); symlink (SKILL.md:0) | `a9db4e011b` |
| thedotmack/claude-mem:mode-creator | exfil-sink (scripts/configure-telegram.mjs:108) | `a9db4e011b` |
| thedotmack/claude-mem:openclaw | exec-remote (install.sh:475); exec-remote (install.sh:478); exec-remote (install.sh:535) | `a9db4e011b` |
| thedotmack/claude-mem:request-progress | cred-paths (scripts/request-groups.mjs:1984); cred-paths (scripts/request-groups.mjs:1992); exfil-sink (scripts/request-groups.mjs:2106) | `a9db4e011b` |
| titanwings/distilly:distilly | cred-paths (tools/dingtalk_auto_collector.py:498); cred-paths (tools/feishu_browser.py:38) | `0afc45c29c` |
| tt-a1i/archify:archify | inj-override (modules/code-analysis/test/task.test.mjs:119) | `fe63737a0e` |
