---
title: "Claude Platform release notes: Resumable Messages beta, usage report nulls, Claude Tag API (2026-12-22)"
url: https://platform.claude.com/docs/en/release-notes/overview#december-22-2026
archived:
type: release
author: Anthropic
date_published: 2026-12-22
date_added: 2026-12-23
tags: [anthropic, sdk, cost]
topics: [models/claude, practices/cost-and-caching]
---

## Summary

The 2026-12-22 Claude Platform notes add Resumable Messages in beta, which lets a client
continue a response that stopped early instead of starting over. They also warn that
Enterprise usage and cost reports can now contain `null` fields and in-month costs, and
extend the Claude Tag API beta. The URL uses the date-heading anchor, as earlier notes
from this page do.

## Key points

- **Resumable Messages (beta):** send the header `resumption-2026-10-08`. When a response
  stops at `max_tokens`, at the server timeout, or with `pause_turn`, it can return a
  resumption token. Send the complete content blocks back with the token and Claude
  continues where it stopped. Docs:
  <https://platform.claude.com/docs/en/build-with-claude/resumption>
- **Usage and cost reports:** for data from 2026-11-01 (UTC), `model`, `product`, and
  `context_window` can be `null` in the Usage and Cost Analytics API and the Claude
  Enterprise Analytics API; integrations must accept that. Some costs now appear during
  the month, so November and December 2026 totals can exceed saved reports; re-request
  both months and replace saved rows. These are not new charges.
- **Claude Tag API (Enterprise beta):** can now manage a Claude Tag Bundle's service
  credentials and allowed or blocked domains (header `experimental-claude-tag-2026-10-21`,
  Admin API keys with `write:claude_tag`).

## Why it matters

Long generations that hit limits no longer have to be regenerated from scratch, which
saves tokens and time on large outputs. Anyone reconciling Claude spend should refresh
November and December data.
