---
title: "Paperclip: open-source orchestration for teams of AI agents"
url: https://github.com/paperclipai/paperclip
archived:
type: repo
author: Paperclip Labs
date_published: 2026-12-30
date_added: 2026-12-30
tags: [multi-agent, coding-agents, open-source, agents]
topics: [agents/agent-patterns, tooling/coding-agents]
---

## Summary

Paperclip is an MIT-licensed Node.js server with a React UI that manages a group of AI
agents the way a company manages staff. It has an org chart, task assignment, budgets,
approval rules, and periodic heartbeats. It does not replace coding agents. Instead it
directs existing ones, including Claude Code, Codex, Cursor, Gemini CLI, and OpenClaw. The
date above is the date the README was read. The project has been active for most of 2026.

## Key points

- **Install:** `npx paperclipai@latest onboard --yes` (needs Node.js 24.11+). From
  source, run `pnpm install && pnpm dev` (pnpm 9.15+). The UI and API run at
  `http://localhost:3100` with an embedded PostgreSQL database.
- **Using your subscriptions:** to drive Claude Code or Codex with a local subscription
  sign-in, the host needs Python 3 and that provider's CLI installed.
- **Good for:** running several long-lived agents on recurring work (triage, reviews,
  maintenance) with a spending cap and a human approval step, rather than babysitting
  separate terminal sessions.
- **Activity (2026-12-30):** about 11,400 commits, 4,300 issues, and 2,400 PRs. It is
  listed among the most popular plugin repos in the GitHub trends log (125k stars). The
  star count looks high next to the other activity figures, so it may be inflated, but
  the commit history shows real development. There are no GitHub releases. Install
  goes through npm.

## Why it matters

As people run more than one coding agent at once, the hard part becomes coordination:
who works on what, at what cost, and with whose sign-off. Paperclip is the most widely
used open-source attempt to put that management layer above existing agents rather than
inside one of them.
