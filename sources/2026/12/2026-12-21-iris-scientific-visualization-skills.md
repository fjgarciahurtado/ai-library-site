---
title: "Iris: scientific visualization skills for Claude Code and Codex"
url: https://github.com/JLSteenwyk/iris
archived:
type: repo
author: Jacob L. Steenwyk (JLSteenwyk)
date_published: 2026-12-18
date_added: 2026-12-21
tags: [skills, plugins, coding-agents, open-source]
topics: [tooling/skills]
---

## Summary

Iris is an MIT-licensed set of 17 agent skills that turn data into publication-quality
scientific figures with Claude Code or Codex. A main `iris` skill plots data, and
specialist skills handle colour-blind-safe palettes, multi-panel composition, graphical
abstracts, journal formatting, and figure review. It is the renamed successor of the
author's "Scientific Visualization Skills" (`sciviz`) plugin.

## Key points

- **Install (Claude Code plugin):** `/plugin marketplace add JLSteenwyk/iris`, then
  `/plugin install iris@iris`. The main skill is `/iris:iris`; specialists are
  commands such as `/iris:review-figure`.
- **Install (any agent, including Codex):** `npx skills@latest add JLSteenwyk/iris`
  and pick the agent and skills interactively; add `--skill iris` for only the main
  skill. In Codex the main skill is `$iris`.
- **Python helpers** need Python 3.12+:
  `python -m pip install -r skills/iris/requirements.txt`, then for example
  `python skills/iris/scripts/figures.py time --journal nature --width-mm 89 --out first-proof`.
- **Skills:** iris, colorblind-friendly, illustrate-science, integrate-evidence,
  show-individuals, compose-figure, prototype-figure, figure-series,
  graphical-abstract, infographic, review-figure, improve-figure, verify-evidence,
  stress-test-figure, journal-ready, learn-figure-style, ask-viz.
- **Good for:** charts for reports and papers that need correct sizing, readable
  palettes, and a critical review pass (`review-figure`, `stress-test-figure`) rather
  than default matplotlib output.
- **Maturity (2026-12-21):** about 200 stars and 14 commits in a few days, a single
  author, no tagged releases. Active (last commit 2026-12-20), but early-stage.
  Upgrading from v1: replace the `sciviz` plugin and `scientific-plotting` skill with
  `iris`.

## Why it matters

A well-scoped example of a domain skill pack: one entry skill plus focused specialists,
shipped both as a plugin and through the cross-agent `skills` CLI.
