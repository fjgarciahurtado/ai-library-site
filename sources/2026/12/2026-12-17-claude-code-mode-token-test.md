---
title: "Claude Code's Code Mode: does it actually save tokens?"
url: https://www.mindstudio.ai/blog/claude-code-mode-token-savings-test/
archived:
type: article
author: MindStudio (Luis Chavez-Mattos)
date_published: 2026-11-25
date_added: 2026-12-17
tags: [anthropic, coding-agents, cost, tokens]
topics: [tooling/coding-agents, practices/cost-and-caching]
---

## Summary

MindStudio ran Claude Code with and without the experimental Code Mode on four
everyday tasks (five runs in total) and measured token use, cost, time, and accuracy.
Code Mode cut raw input tokens by about 35% on average, but only about 17% once cached
tokens are priced at their lower rate, and it was often slower. Anthropic publishes no
figures of its own, so this and similar blog tests are the only evidence so far.

## Key points

- **Enable:** Claude Code v2.1.323 or later, terminal only (not the desktop app or VS
  Code). Set `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` in the shell or in the `env` block
  of `~/.claude/settings.json`. Press Ctrl+O to see the scripts it generates.
- **Tasks:** ranking customers across 40 order files (run twice), checking 30 documents
  for broken links, updating a phone number and price across 25 pages, and a single-file
  question.
- **Tokens:** baseline overhead per message fell from about 60,000 to about 38,000
  tokens. Most of the saving comes from the smaller tool list, not from task work.
- **Speed:** slower in three of five runs. The link check took about 3 minutes instead of
  27 seconds (over 100 separate shell commands on Windows). Every run gave the correct
  answer.
- **Other measurements:** a Wavect write-up (16 Nov, updated 30 Nov 2026) cites one paired
  run on v2.1.323 with Opus 5.5: 37.0% fewer input tokens (150,364 vs 94,659), the same
  number of requests, but 37 s vs 15 s. Individual reports elsewhere range up to 71% on
  long, tool-heavy builds.
- **Caveats:** small samples, single runs, an unstated Claude Code version, and later
  releases (for example v2.1.328, which shortened tool descriptions) may have changed
  the baseline.

## Why it matters

It gives the first measured figures for a feature whose docs give none. The saving is
real but modest once caching is priced in, and Code Mode can be slower.
