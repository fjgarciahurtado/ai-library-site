---
title: "i-have-adhd: action-first output skill for coding agents"
url: https://github.com/ayghri/i-have-adhd
archived:
type: repo
author: ayghri
date_published: 2026-12-10
date_added: 2026-12-22
tags: [skills, plugins, coding-agents, prompting]
topics: [tooling/skills]
---

## Summary

A single MIT-licensed agent skill that changes how a coding agent writes its answers:
next action first, numbered steps, one clear next step, no preamble or sign-off. It is
packaged as a Claude Code plugin and for many other agents. `date_published` is the last
commit seen (2026-12-10); the repo has no tagged releases.

## Key points

- **Install (Claude Code):** the README's route is to paste a prompt asking the agent to
  install it from the repo following its `AGENTS.md`. The plugin form is
  `claude plugin marketplace add ayghri/i-have-adhd` then
  `claude plugin install i-have-adhd@i-have-adhd` (the README shows these with a fork's
  user name; INSTALL.md was not read).
- **Other agents:** manifests for Codex, Cursor, OpenCode, Devin, Gemini CLI, Qwen,
  Kimi, and GitHub Copilot are in the repo.
- **What it does:** 10 rules, such as lead with the next action, number multi-step
  tasks, cap lists at 5 items, and drop preamble. Includes hooks and evals.
- **Good for:** shorter, scannable agent replies when you mainly want the next command
  or step; useful as a user-level style skill rather than per project.
- **Signals:** 347 commits, many merged external PRs, CI and tests. The star count
  (about 67K, about 17 stars per fork, 2026-12-22) is high for such a narrow skill, so
  judge it by trying it rather than by stars.

## Why it matters

Shows output style handled as a portable skill instead of per-tool system-prompt
tweaks, so the same reply format follows you across agents.
