---
title: "gstack: Claude Code skills for review, QA, and shipping"
url: https://github.com/garrytan/gstack
archived:
type: repo
author: Garry Tan (garrytan)
date_published: 2026-12-01
date_added: 2026-12-01
tags: [skills, coding-agents, open-source, security]
topics: [tooling/skills, tooling/coding-agents]
---

## Summary

gstack is an MIT-licensed collection of Claude Code skills that act like a small
engineering team. It covers planning, diff review, browser QA, a guard against
destructive commands, and PRs that carry their own check results. It is very actively
developed: v1.106.0.0 shipped on 2026-12-01, there are about 1,600 commits, and the repo
had about 143k stars on 2026-12-01. The README is partly promotional and contains a
hiring pitch.

## Key points

- **Install:** `git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git
  ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup`. It needs Git and
  Bun 1.4.2 or later (plus Node.js on Windows). Check the install with
  `~/.claude/skills/gstack/bin/gstack-doctor`.
- **Start with four commands:** `/office-hours` questions your framing and writes a
  design doc, `/review` checks the diff for production bugs, `/qa` reproduces and fixes
  bugs in a real browser, and `/gstack-ship` opens a PR with its check results.
- **Other commands:** `/autoplan` plus CEO, engineering, and design plan reviews,
  `/careful` and `/guard` (destructive-command warnings), `/land-and-deploy`, `/retro`,
  and design, browser, and iOS skills.
- **Be careful:**
  - Setup registers hooks.
  - `/land-and-deploy` merges PRs.
  - In headless runs, `/careful` only warns; just its hard blocks still stop the agent.
  - "Outside reviews" send your code to Codex or Claude Code under your login, and
    update checks are on by default. Telemetry is off unless you opt in. See
    `docs/privacy.md` to turn things off.
  - Some skills handle browser cookies.
  - The README asks you to tell agents to use gstack's `/browse` instead of other
    browser tools. Decide that per project.
- **Good for:** a repeatable review-QA-ship loop on solo or small-team projects. Pick the
  few skills you need rather than adopting the whole set. Many overlap with built-in
  Claude Code features such as `/code-review`.
- Facts are from the README and commit history as of 2026-12-01; the project's own
  benchmark claims were not checked.

## Why it matters

It is one of the most-starred skill packs and shows a pattern: a whole development
workflow, from design to deploy, packaged as slash commands and hooks.
