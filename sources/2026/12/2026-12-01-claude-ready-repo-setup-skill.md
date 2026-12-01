---
title: "claude-ready: audit a repo and scaffold Claude Code config"
url: https://github.com/shifulegend/claude-ready
archived:
type: repo
author: shifulegend
date_published: 2026-11-29
date_added: 2026-12-01
tags: [skills, coding-agents, open-source, security]
topics: [tooling/skills, tooling/coding-agents]
---

## Summary

claude-ready is an MIT-licensed skill with a single command, `/claude-ready`. It audits
a repository read-only and asks a few questions. After you approve, it writes a lean
`CLAUDE.md`, path-scoped `.claude/rules/`, and a `.claude/settings.json` with
permissions and optional hooks. It is young (first commit 2026-11-28, about 116 stars on
2026-12-01) but plainly documented, with CI, a security policy, and an eval set.

## Key points

- **Install:**
  - `git clone https://github.com/shifulegend/claude-ready.git && cd claude-ready`.
  - Then run `bash scripts/install.sh --global`. Use `--repo /path/to/repo` instead to
    share it with a team, or `--symlink`; add `--dry-run` to preview.
  - Needs Claude Code 2.1 or later (2.1.286+ recommended), Git, and Bash; `jq` only for
    command hooks.
- **Use:** open `claude` in the target repo and run `/claude-ready`. Templates are
  included for Node/TypeScript and Python projects.
- **Safe defaults:**
  - It advises against wildcard rules such as `Bash(npx *)` or `Bash(sudo *)`.
  - It adds deny rules for `.env` files.
  - It writes nothing until you approve.
- **Be careful:** hooks run shell commands with your privileges, and the optional
  `/auto-mode-setup` step writes to the global `~/.claude/settings.json`. Read the
  generated settings before committing them.
- **Good for:** a one-time setup or clean-up of a repo's Claude Code configuration. It is
  not a skill you run every day.

## Why it matters

Hand-written `CLAUDE.md` files and permission lists tend to grow and drift. A guided,
reviewable setup step keeps them short and the permissions narrow.
