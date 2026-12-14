---
title: "Gemini API rate limits: Gemini Decision 1"
url: https://aistudio.google.com/docs/rate-limits
archived:
type: docs
author: Google
date_published: 2026-12-14
date_added: 2026-12-14
tags: [google, cost, deployment]
topics: [models/gemini]
---

## Summary

Google's Gemini API rate-limits page (the `ai.google.dev` docs now redirect to
`aistudio.google.com/docs`) has a section on Gemini Decision 1, the model behind the
Decisions API. It lists standard interactive limits for each tier. It is the first
official page found that gives limits for this API. The page is undated, so
`date_published` is the date it was read.

## Key points

- Limits for `gemini-decision-1` on the Decisions API, checked 2026-12-14
  (requests per minute / tokens per minute / requests per day):
  - Free: 200 / 50,000 / 10,000
  - Tier 1: 4,500 / 3,000,000 / 150,000
  - Tier 2: 15,000 / 12,000,000 / unlimited
  - Tier 3: 90,000 / 60,000,000 / unlimited
- Gemini Decision 1 does not support the Batch API.
- No release stage is given anywhere. The models page lists Decision 1 under "Specialized
  task models" with no "Stable" or "Preview" tag. The 2026-11-11 changelog entry gives no
  label, and the dedicated `/docs/decisions` page still returned 404 on 2026-12-14.
- The same page has no Computer Use limits. The deprecations page confirms that
  `gemini-3.5-flash` routes to `gemini-3.6-flash`, but does not say which price applies.

## Why it matters

Anyone planning to use the Decisions API for high-volume classification now has
published limits to plan against. Whether it is GA or preview is still undocumented.
