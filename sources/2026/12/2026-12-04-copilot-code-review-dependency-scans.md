---
title: "Copilot code review: dependency vulnerability and license compliance scans"
url: https://blog.github.com/changelog/2026-12-03-copilot-code-review-dependency-scans/
archived:
type: release
author: GitHub
date_published: 2026-12-03
date_added: 2026-12-04
tags: [coding-agents, security]
topics: [tooling/coding-agents, practices/security]
---

## Summary

Copilot code review can now comment on pull requests that add or update dependencies
with known vulnerabilities or unusual licences. Both scans are in public preview since
2026-12-03, are off by default, and use extra AI credits.

## Key points

- **Vulnerability scan:** checks added or updated packages against reviewed advisories
  in the GitHub Advisory Database; comments name the advisory, severity, and first
  patched version. Low-severity advisories are not reported.
- **Licence scan:** compares each package's licence with a built-in list of commonly
  allowed open source licences. It does not use your enterprise licence policy, skips
  packages without licence data, and does not run on branches whose rulesets require
  its result before merging.
- **Plans:** Copilot Pro, Pro+, Max, Business, and Enterprise.
- **Enable:** organization or repository Settings > Copilot > Code review, then turn on
  "Dependency vulnerabilities", "License compliance", or both. Repository settings
  override the organization default.

## Why it matters

Agent-written pull requests often add packages. Flagging vulnerable or oddly licensed
dependencies in the review comment, rather than in a separate Dependabot alert, puts
the check where the decision is made.
