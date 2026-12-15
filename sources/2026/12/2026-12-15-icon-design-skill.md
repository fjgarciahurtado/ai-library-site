---
title: "Icon Design: one skill for icons in Claude Code, Codex, and Cursor"
url: https://github.com/Jaksenc/icon-design
archived:
type: repo
author: Jaksenc
date_published: 2026-12-09
date_added: 2026-12-15
tags: [skills, plugins, coding-agents, open-source]
topics: [tooling/skills]
---

## Summary

A single agent skill, also packaged as a plugin for Claude Code, Codex, and Cursor, for
icon work: matching an app's existing icon set (Lucide, Heroicons, Radix and others),
fixing off-centre icons, auditing SVG folders, and drawing new consistent sets. It ships
a dependency-free Python SVG checker and a light/dark preview gallery. v0.2.0
(2026-12-09) is the only release; MIT licence. Found through GitHub trends.

## Key points

- **Install (any agent with the skills CLI):** `npx skills add Jaksenc/icon-design -g`
  (drop `-g` for one project only).
- **Claude Code:** `claude plugin install icon-design --marketplace Jaksenc/icon-design`
  (2.1.292+), or in a session `/plugin install icon-design --marketplace Jaksenc/icon-design`.
- **Codex:** `codex plugin marketplace add Jaksenc/icon-design`, then
  `codex plugin add icon-design@icon-design`. **Cursor:** Settings → Plugins, paste the
  repo URL.
- **Good for:** keeping new icons consistent with an existing set and catching broken or
  misaligned SVGs before they ship.
- **Caveats:** one commit and one author so far, and 834 stars in six days against four
  watchers; the repo has tests, evals, and CI, but treat the star count with caution.

## Why it matters

A narrow, well-packaged skill that installs the same way across three agents, an example
of the cross-agent skill format working in practice.
