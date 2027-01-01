---
title: "elemental-agent-skills: principles, goals, and empirical-research skills"
url: https://github.com/frankchu91/elemental-agent-skills
archived:
type: repo
author: frankchu91
date_published: 2026-12-30
date_added: 2027-01-01
tags: [skills, plugins, coding-agents, open-source]
topics: [tooling/skills]
---

## Summary

elemental-agent-skills (MIT) is three small skills meant to run as a loop on a project.
`design-principles` writes a `PRINCIPLES.md`, `project-goals` writes a `GOALS.md` with a
metric, baseline, target, and guardrail, and `empirical-research` runs an experiment and
records a verdict note in `docs/research/`. The idea is that an agent decides against
written principles and measured goals instead of its own taste. The date above is the
latest commit; the repo is about four days old.

## Key points

- **Install in Claude Code:** `/plugin marketplace add frankchu91/elemental-agent-skills`,
  then `/plugin install elemental@elemental-agent-skills`. The skills appear as
  `/elemental:design-principles`, `/elemental:project-goals`, and
  `/elemental:empirical-research`.
- **Without plugins (Claude Code, Codex, or `~/.agents`):** clone the repo and run
  `bash scripts/install.sh claude` (or `codex`, or `agents`). Add
  `--project /path/to/project` to install into one project. The script only copies files,
  but it deletes existing skill folders with the same three names first.
- **Optional checker:** `tools/elemental.py` (standard library only) has `check`, `init`,
  `research new`, and `audit` commands to validate the three kinds of files.
- **Good for:** long-running projects where an agent keeps re-deciding the same trade-offs,
  or where you want "did this change actually help?" answered with a recorded experiment
  rather than a claim.
- **Caveats (2027-01-01):** about 300 stars, 47 commits, one outside PR. The README's
  evaluation (195 runs, 2026-12-30) was run by the author, and the README itself says to
  read it only as a direction. No telemetry or network calls seen in the installer.

## Why it matters

Most skills teach an agent how to do a task. This set instead gives the agent durable
project files (principles, goals, evidence) to check its decisions against, which is a
lightweight version of the "write the spec down" practice many teams use with agents.
