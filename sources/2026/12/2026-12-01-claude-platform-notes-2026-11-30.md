---
title: "Claude Platform release notes: 2026-11-30"
url: https://platform.claude.com/docs/en/release-notes/overview#november-30-2026
archived:
type: docs
author: Anthropic
date_published: 2026-11-30
date_added: 2026-12-01
tags: [anthropic, llm, cost]
topics: [models/claude]
---

## Summary

The 2026-11-30 entry in Anthropic's platform release notes confirms two scheduled
removals: Claude Sonnet 4.5 is retired, and fast mode on Opus 4.8 is gone. It also adds
analytics and compliance coverage for the new projects experience. The URL points to that
date's entry on the shared release-notes page.

## Key points

- **Sonnet 4.5 retired:** `claude-sonnet-4-5-20250929` and `claude-sonnet-4-5` now return
  errors on the Claude API. Move to `claude-sonnet-5-5`.
- **Fast mode removed on Opus 4.8:** `speed: "fast"` on `claude-opus-4-8` now returns an
  error instead of falling back to standard speed. Managed Agents agents that set it
  need updating. Use Opus 5.5 to keep fast mode.
- **Enterprise Analytics API:** new beta endpoint
  `GET /v1/organizations/analytics/projects` for daily usage of the new projects
  experience.
- **Compliance API:** covers the new projects experience (beta), with a `project_ids[]`
  filter on the remote session list.
- The model deprecations page, checked on 2026-12-01, still lists Haiku 4.5 as Active,
  with retirement "not sooner than October 15, 2026" and no deprecation notice.

## Why it matters

Any code still calling Sonnet 4.5, or using fast mode on Opus 4.8, has been failing
since 2026-11-30.
