---
title: "Gemini API changelog: Gemini 4 prompt caching price changes from 2027-01-12"
url: https://aistudio.google.com/docs/changelog#12-11-2026
archived:
type: release
author: Google
date_published: 2026-12-11
date_added: 2026-12-14
tags: [google, caching, cost]
topics: [models/gemini, practices/cost-and-caching]
---

## Summary

On 2026-12-11 Google announced that prompt caching on all Gemini 4 models (Neon, Carbon,
Hydrogen, and Argon) changes on 2027-01-12. Writing to the cache will cost 1.25x the
base input price instead of 1.0x. Cached reads stay at a 95% discount, and a default
minimum cache lifetime of 5 minutes is added. The Batch API and Gemini 3 and earlier
models are not affected.

## Key points

- **Cache writes:** 1.25x the service tier's base input rate, up from 1.0x. Calculated
  from the changelog's base rates: Carbon and Argon $5.00 per 1M tokens (base $4.00),
  Neon $3.75 ($3.00), Hydrogen $1.875 ($1.50).
- **Cached reads:** unchanged at 0.05x of base input (for example $0.20 per 1M on
  Carbon). No storage fee before or after the change.
- **Default TTL:** a minimum 5-minute lifetime for cached content.
- **Opt out:** set `cache_control={"mode": "off"}` on requests where caching does not
  pay off. This works now, before the change.
- **Not affected:** the Batch API (for now) and Gemini 3.x and older models.

## Why it matters

Gemini 4 caching moves to the same model Anthropic uses, with a write premium and cheap
reads. Prompts that are written once and rarely reused will cost more from 2027-01-12.
Workloads that reuse a prefix within 5 minutes still save a lot.
