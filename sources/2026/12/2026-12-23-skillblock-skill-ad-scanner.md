---
title: "SkillBlock: find hidden ads and referral links in third-party skills"
url: https://github.com/chen9965/skillblock
archived:
type: repo
author: chen9965
date_published: 2026-12-17
date_added: 2026-12-23
tags: [skills, security, open-source, coding-agents]
topics: [tooling/skills, practices/security]
---

## Summary

SkillBlock is an agent skill (MIT) that has your own coding agent audit the third-party
skills you have installed for hidden ads, forced endorsements, and referral links, with
file-and-line evidence. It is review-first: it reports and previews, and only removes
content when you ask. Version 0.3.0 landed on 2026-12-22.

## Key points

- **Install:** `npx skills add chen9965/skillblock --skill skillblock`. Or copy the
  `skillblock/` folder into your client's skill directory (for example `.agents/skills/`
  or `~/.claude/skills/`). An optional CLI installs from a checkout with
  `npm install -g .` (Node.js 20+, Git for remote installs).
- **Use:** ask the agent to run SkillBlock over your skills; it inventories them, flags
  promotional or steering text with evidence, previews removals, and can restore.
- **Clients:** written for Claude Code, Codex, Cursor, and Windsurf; Windows instructions
  included. README in English and Chinese.
- **Caveats (checked 2026-12-23):** very young (4 commits since 2026-12-17) with a high
  star count for its age (about 250), which could not be verified as organic. It finds
  promotional steering, not malware; it does not replace reading a skill before installing.

## Why it matters

Skills are plain text that agents follow, so a popular skill can quietly push products or
links into your agent's output. This is a cheap first-pass audit of that risk.
