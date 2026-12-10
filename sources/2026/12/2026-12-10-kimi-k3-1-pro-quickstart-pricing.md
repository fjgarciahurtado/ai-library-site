---
title: "Kimi K3.1 Pro quickstart and K3 pricing page (Moonshot AI platform docs)"
url: https://platform.kimi.ai/docs/guide/kimi-k3-1-pro-quickstart
archived:
type: docs
author: Moonshot AI
date_published: 2026-12-10
date_added: 2026-12-10
tags: [other-provider, open-source, cost, llm]
topics: [models/open-weight, practices/cost-and-caching]
---

## Summary

Moonshot's API docs (now at platform.kimi.ai; platform.moonshot.ai redirects there)
describe how Kimi K3.1 Pro is billed and served. The pricing page
(<https://platform.kimi.ai/docs/pricing/chat>) renders its price table with JavaScript,
so the per-token prices could not be read on 2026-12-10. The pages are undated;
`date_published` is the date they were read.

## Key points

- **Context:** 1,048,576 tokens for all K3-series models; default
  `max_completion_tokens` 131,072, up to the full context.
- **Billing:** flat pay-as-you-go, with no tiering by context length. Billable items are
  cache writes (5-minute and 1-hour TTL), cache-hit input, cache-miss input, and output.
  The model is unlocked after a top-up of at least $1.
- **Batch:** `kimi-k3.1-pro` and `kimi-k3` support batch inference at 60% of the standard
  price.
- **Variant:** `kimi-k3.1-pro-highspeed` is 2–3× faster.
- **K2 retirement:** K2-series models closed to new users on 2026-10-31 and are planned to
  be retired by the end of December 2026.
- **`moonshotai/Kimi-K3` on Hugging Face** is the original K3 release (2.8T total, 104B
  active, Kimi Delta Attention and Attention Residuals, 1M context, MXFP4) under the
  separate "Kimi K3 License", with the tech report on GitHub (MoonshotAI/Kimi-K3). Its
  page points to K3.1 Pro as the newer version.

## Why it matters

It corrects an earlier note that cached input costs the same as uncached input: the docs
bill cache hits, misses, and writes separately. The exact dollar prices still need a
rendered page.
