---
title: "project-blueprint: portable skill that plans a project before coding"
url: https://github.com/ZeeMaicee/project-blueprint
archived:
type: repo
author: ZeeMaicee
date_published: 2026-12-17
date_added: 2026-12-18
tags: [skills, coding-agents, open-source]
topics: [tooling/skills]
---

## Summary

project-blueprint is an MIT-licensed Agent Skill (`SKILL.md` plus a scaffold script) that
turns a project idea into planning documents before any code is written: 14 project
docs, an `AGENTS.md`, a 21-document agent pack, and a phased build plan with security
gates. It is written for Claude Code, Codex, Cursor, Copilot, OpenCode, and other agents
that read the shared skill format. The repo is new (first listed 2026-12-17; 22 commits,
CI badge, no releases); `date_published` is the date it appeared in the trends list.

## Key points

- **Install for Claude Code:**
  `git clone https://github.com/ZeeMaicee/project-blueprint.git ~/.claude/skills/project-blueprint`.
  For OpenCode clone into `~/.config/opencode/skills/project-blueprint`.
- **Use:** ask the agent to blueprint a new project; it runs the skill. The scaffold can
  also run by hand:
  `bash "$SKILL_DIR/scripts/scaffold.sh" "$PROJECT_DIR" "My Project" --mode full`
  (needs bash, perl, and git).
- **Good for:** starting a greenfield project with a written spec, agent instructions,
  and a phased plan, so later agent sessions share the same context.
- **Caveats:** heavy for small projects (dozens of documents). It can offer to install
  third-party skills, which needs explicit consent. Plain text only, no binaries.

## Why it matters

A ready-made "plan first" workflow packaged as a portable skill, which fits the pattern
of spec-driven agent work rather than prompting straight into code.
