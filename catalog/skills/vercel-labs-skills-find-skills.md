# find-skills

> Helps users discover and install agent skills. Use when the user asks to find or install a skill, or asks whether one exists for a task. Skip ordinary how-to questions that need no new capability.

| | |
|---|---|
| **ID** | `vercel-labs/skills:find-skills` |
| **Pack** | Claude / Skills / Plugin Tooling |
| **Kind** | skill |
| **Status** | verified (vetted at pinned commit) |
| **Origin** | [vercel-labs/skills](https://github.com/vercel-labs/skills) |
| **License** | MIT |
| **Size** | 143 lines in SKILL.md, 1 file(s) |

## When to use it

- Use when the user asks to find or install a skill, or asks whether one exists for a task.

## What it says up front

> This skill helps you discover and install skills from the open agent skills ecosystem.

## How it is structured

The skill's own section headings, in order:

- When to Use This Skill
- What is the Skills CLI?
- How to Help Users Find Skills
  - Step 1: Understand What They Need
  - Step 2: Check the Leaderboard First
  - Step 3: Search for Skills
  - Step 4: Verify Quality Before Recommending
  - Step 5: Present Options to the User
  - Step 6: Offer to Install
- Common Skill Categories
- Tips for Effective Searches
- When No Skills Are Found

## What it bundles

- Just the SKILL.md (instructions only, no scripts).

## Permissions and risk notes

- Declares no pre-approved tools; Claude asks as usual.

## Related skills

- [affaan-m/ECC:ecc-guide](affaan-m-ecc-ecc-guide.md) - Answer questions about ECC by reading the live repo surface — agents, skills, commands, hooks, rules, install 
- [affaan-m/ECC:skill-scout](affaan-m-ecc-skill-scout.md) - Search existing local, marketplace, GitHub, and web skill sources before creating a new skill. Use when the us
- [google-gemini/gemini-cli:skill-creator](google-gemini-gemini-cli-skill-creator.md) - Guide for creating effective skills. This skill should be used when users want to create a new skill (or updat
- [bm:quick](bm-quick.md) - Execute a quick task with GSD guarantees (atomic commits, state tracking) but skip optional agents

## Invoke / install

- Invoke: `/vercel-labs/skills:find-skills`
- Install: `python skills/skill-vetter/scripts/install.py vercel-labs/skills --path skills/find-skills --commit fbf1a44bbc4ba991ba6efdba08580f82dbbb8c75 --expect-tree 15eea0029a8b963aa7f5522deb59e4f395fc24a9e3b7cab03ce8ee1691fdf300 --apply`

---
_Generated from the skill's own metadata by [master-skill-hub](https://github.com/Soum-Code/master-skill-hub). Nothing here is hand-written opinion._
