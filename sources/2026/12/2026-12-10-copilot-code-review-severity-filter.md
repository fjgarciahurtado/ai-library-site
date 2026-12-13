---
title: "Filter comments by severity in Copilot code review (GA)"
url: https://blog.github.com/changelog/2026-12-09-filter-comments-by-severity-in-copilot-code-review-ga/
archived:
type: release
author: GitHub
date_published: 2026-12-09
date_added: 2026-12-10
tags: [coding-agents, ide]
topics: [tooling/coding-agents]
---

## Summary

GitHub made severity filtering for Copilot code review generally available. Repository
admins can choose whether Copilot posts all review comments, only medium and high, or only
high-severity ones.

## Key points

- **Enable:** repository Settings → Copilot → Code review; requires admin access.
- **Options:** "Show all comments" (default), "Show medium and high", "Show high only".
- Available on github.com for Copilot Pro, Pro+, Max, Business, and Enterprise.
- Good for busy repositories where low-severity nits from automated review drown out
  real findings.

## Why it matters

Noise is the main complaint about AI code review. A per-repository threshold lets teams
keep automated review on without training people to ignore it.
