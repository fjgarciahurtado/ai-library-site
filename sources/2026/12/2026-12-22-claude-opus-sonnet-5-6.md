---
title: "Introducing Claude Opus 5.6 and Claude Sonnet 5.6"
url: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
archived:
type: article
author: Anthropic
date_published: 2026-12-21
date_added: 2026-12-22
tags: [anthropic, llm, coding-agents, reasoning, cost, safety]
topics: [models/claude, practices/cost-and-caching]
---

## Summary

Anthropic released Claude Opus 5.6 (`claude-opus-5-6`) and Claude Sonnet 5.6
(`claude-sonnet-5-6`) on 2026-12-21, at the same prices as the 5.5 models. Opus 5.6 is
pitched as more careful (reads sources more deeply, checks its own work) and stronger at
vision, spatial tasks, front-end work, and dense documents; Sonnet 5.6 as more
dependable on high-volume work. Both have 1M context, 128K output, an October 2026
knowledge cutoff, always-on adaptive thinking, and a default effort of `medium`.

## Key points

- **Prices (2026-12-21):** Opus 5.6 $4 / $20 per 1M input/output tokens, Sonnet 5.6
  $2 / $10. Batch is 50% off; cache reads cost 5% of base input. Fast mode for Opus
  5.6 (Google Cloud only at launch, Claude Platform "coming soon") is up to 2.5x faster
  at $8 / $40.
- **Availability:** Claude API, Bedrock, Claude Platform on AWS, both Google Cloud
  variants, and Microsoft Foundry. Sonnet 5.6 is the new default on the claude.ai Free
  plan. Retirement not sooner than 2027-12-21 (models overview).
- **Vendor benchmarks** (Opus 5.6 / Sonnet 5.6 / Opus 5.5, highest effort): FrontierCode
  2.0 57.6% / 52.1% / 47.3%; Terminal-Bench 4.1 73.0% / 67.9% / 69.2%; AutomationBench
  1.5 63.0% / 50.0% / 27.0%; Artificial Analysis Intelligence Index v5.1 65 / 59 / 55.
  Sonnet 5.5 is slightly ahead of Sonnet 5.6 on Terminal-Bench 4.1 (68.8%).
- **Cost note:** Anthropic says Sonnet 5.6 costs about 10% more than 5.5 at default
  effort in Claude Code because it calls more tools; at `low` it is cheaper than 5.5 and
  still scores higher.
- **Safeguards:** classifiers for biology, cybersecurity, cryptanalysis, and (Opus 5.6
  only) a narrow slice of LLM-pretraining research reroute blocked requests to older
  models (for example Opus 5.6 biology to Opus 5, crypto to 5.5). Trigger rates are given
  as under 0.5% (cyber, biology) and under 0.1% (cryptanalysis, LLM research).
- **Alignment figures:** severe-issue transcripts fell to 0.5% (Opus 5.6) and 0.6%
  (Sonnet 5.6) from 2.3% and 5.0% for the 5.5 models (Anthropic's own audit; details in
  the system card, not read).
- **Promotion:** eligible paid plans get up to 2x usage from 2026-12-21 to 2027-01-03.
- **Migration:** thinking cannot be disabled; if you used Sonnet 5.5 without thinking,
  set effort `low` and raise `max_tokens`.

## Why it matters

A same-price upgrade for both mid and top tiers, with the largest gains on agentic
automation benchmarks. The default effort drop to `medium` and always-on thinking on
Sonnet mean existing code and saved settings need a quick check before switching.
