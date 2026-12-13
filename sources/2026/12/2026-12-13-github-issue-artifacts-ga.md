---
title: "Issue artifacts are now generally available"
url: https://blog.github.com/changelog/2026-12-10-issue-artifacts-ga/
archived:
type: release
author: GitHub
date_published: 2026-12-10
date_added: 2026-12-13
tags: [coding-agents, cli, agents]
topics: [tooling/coding-agents]
---

## Summary

GitHub made issue artifacts generally available: agent outputs and other context, such
as plans, research, links, and HTML mockups, attached directly to an issue. They give
coding agents richer context to start from and leave teams a durable record of what an
agent produced.

## Key points

- **Add one:** **Add artifact** on an issue on github.com; or ask a GitHub Copilot app
  session for a plan or mockup, which attaches automatically.
- **From any agent:** tools that use GitHub CLI can run `gh issue artifact` to create,
  edit, list, view, download, and delete artifacts (the changelog gives no flags or
  minimum CLI version).
- **New at GA:** full-screen view, HTML artifacts created and edited in the Copilot app,
  and turning a Slack thread into an issue with the thread attached (Teams "coming
  soon").
- **Availability:** GitHub Free, Team, and Enterprise Cloud on github.com; Enterprise
  Server in 3.25; Enterprise Cloud with data residency planned for early 2027.
- Limits and retention are not stated in the changelog; see GitHub's "Using artifacts
  with issues" docs.

## Why it matters

Plans and research from one agent session usually vanish with the session. Attaching them
to the issue gives the next agent, or a reviewer, the same context, and works for any
agent that can call `gh`, not only Copilot.
