---
title: "lease-please: let coding agents take turns on shared resources"
url: https://github.com/andykog/lease-please
archived:
type: repo
author: andykog
date_published: 2026-12-31
date_added: 2026-12-31
tags: [multi-agent, coding-agents, plugins, open-source]
topics: [tooling/coding-agents, agents/agent-patterns]
---

## Summary

lease-please (MIT) helps several coding agents share one machine. Before an agent uses a
resource such as `port:3000` or a dev server, it takes a named lease. Other agents wait
until the lease is released, and a lease expires when its agent stops. The README calls
it "an agreement, not a lock": it is a polite convention between agents, not enforced
isolation. The date above is the day the README was read; the repo is about a week old.

## Key points

- **Install in Claude Code:** `claude plugin marketplace add andykog/lease-please`, then
  `claude plugin install lease-please@andykog`. No configuration is needed.
- **Other agents:** Codex (`codex plugin marketplace add andykog/lease-please`, then
  `codex plugin add lease-please@andykog`, and trust its hooks when asked), Pi
  (`pi install npm:lease-please`), and OpenCode 2 (`opencode plugin add lease-please`).
- **Your own processes:** `npm install -g lease-please`, then for example
  `lease-please --yield --port 3000 npm run dev`. With `--yield`, your dev server gives
  the port up to an agent that asks for it, so lease-please can stop running processes.
- **Good for:** running two or more agents (or worktrees) in parallel on one laptop
  without port clashes, duplicate dev servers, or two agents running the same database
  migration at once.
- **Caveats (2026-12-31):** 35 stars, 42 commits, no releases. It installs agent hooks
  and a global npm package that run with your privileges. The README says it is local
  only, for one user on one machine; the source was not reviewed here.

## Why it matters

Parallel agents usually get isolated files through git worktrees, but they still share
ports, databases, and other machine-wide resources. lease-please is a small, concrete fix
for that gap, using hooks rather than prompts.
