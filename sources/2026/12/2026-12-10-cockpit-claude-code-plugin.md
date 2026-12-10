---
title: "cockpit: prompt-cache and agent-run view for Claude Code (mortitech/agent-plugins)"
url: https://github.com/mortitech/agent-plugins
archived:
type: repo
author: mortitech
date_published: 2026-12-05
date_added: 2026-12-10
tags: [plugins, coding-agents, caching, cost]
topics: [tooling/coding-agents, practices/cost-and-caching]
---

## Summary

`cockpit` is a Claude Code plugin that adds a status row above the prompt and a
`/cockpit` pane. It shows how long the prompt cache has left, how full the context is,
plan usage, scheduled wake-ups, and a live tree of the agents Claude has started
(subagents and shell-launched `codex`, `claude -p`, and `agy` runs). It is new (1.0.0 on
2026-12-05, 1.0.7 on 2026-12-09), MIT-licensed, and small (about 22 stars), so long-term
maintenance is unproven.

## Key points

- **Install:** `/plugin marketplace add mortitech/agent-plugins`, then
  `/plugin install cockpit@agent-plugins` (or
  `claude plugin install cockpit --marketplace mortitech/agent-plugins`). Needs Claude
  Code 2.1.335 or later. Remove with `claude plugin uninstall cockpit@agent-plugins`.
- **Use:** watch the cache countdown to decide whether to send the next prompt before the
  cache expires; open `/cockpit` to see which background agents are still running.
- **Keep warm (optional, off by default):** pings an idle session to renew its cache, only
  for conversations over 20k tokens. The pings are billed as cache reads, so it trades a
  small cost for avoiding a full cache write.
- The README says nothing is sent anywhere except the Keep warm ping to the model you
  already use.

## Why it matters

Cache expiry is invisible in Claude Code by default, yet it drives cost on long
sessions. This plugin makes it visible and shows the cost trade-off of keeping a cache
warm. Picked from the 2026-12-10 GitHub trends report (new plugins).
