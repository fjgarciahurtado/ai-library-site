---
title: "web-agent-testers: Claude Code plugin that turns persona test runs into Playwright tests"
url: https://github.com/pierridotite/web-agent-testers
archived:
type: repo
author: pierridotite and Antonin Rivron
date_published: 2026-12-11
date_added: 2026-12-15
tags: [plugins, coding-agents, computer-use, evals, open-source]
topics: [tooling/skills, tooling/coding-agents]
---

## Summary

A Claude Code plugin in which seven "persona" testers (desktop Chrome, Safari, and
Firefox, plus four phone devices) use your website in a real browser and report what
blocks them. Each path they take is saved and compiled into a Playwright test that
replays in CI without a model. v0.2.0 (2026-12-11) is the latest release; the repo was
active on 2026-12-14 (61 commits, two maintainers, MIT licence). Found through GitHub
trends.

## Key points

- **Install (inside Claude Code):**
  `/plugin marketplace add pierridotite/web-agent-testers`, then
  `/plugin install web-agent-testers@web-agent-testers`.
- **Run:** `/web-agent-testers:test-site http://localhost:3000`. The testers run as
  Claude in your session, so each exploratory run uses your Claude plan's tokens.
- **Replay without a model:** `npm install -D @playwright/test && npx playwright install`,
  then `BASE_URL=https://staging.example.com npx playwright test web-agent-testers/tests`.
- **CI:** a GitHub Action, `uses: pierridotite/web-agent-testers@v0.2.0`; the job needs
  `pull-requests: write` to post its comment.
- **Good for:** finding usability and cross-device problems on a site you are building,
  and keeping the paths as cheap deterministic regression tests.
- **Caveats:** pre-1.0 and about a week old; benchmark and replay figures are the
  authors' own. Claude Code only.

## Why it matters

It pairs exploratory agent testing (expensive, run occasionally) with generated
Playwright tests (cheap, run on every change), which is a practical pattern for using
browser agents in everyday web work.
