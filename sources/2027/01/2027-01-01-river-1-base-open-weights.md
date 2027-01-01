---
title: "River-1-Base: a 2.66T-parameter open-weight base model (River)"
url: https://river.ai/river-1-base
archived:
type: release
author: River AI
date_published: 2026-12-31
date_added: 2027-01-01
tags: [open-source, llm, training, other-provider]
topics: [models/open-weight]
---

## Summary

River, a four-person lab co-founded by Igor Babuschkin, released River-1-Base on
2026-12-31: a 2.66-trillion-parameter mixture-of-experts base model with 52.8B active
parameters and a 1M-token native context. The weights are on Hugging Face
(`riverai-org/River-1-Base`, 5.32 TB in BF16) under the River Open Model License. It is a
pure base model, not instruction-tuned, aimed at people who post-train their own models.

## Key points

- **Architecture:** 62 layers, hidden size 8,192, 1,536 routed experts with top-16
  routing plus 2 shared experts, hybrid attention, and an "Engram" conditional memory of
  about 235B parameters. Context 1,048,576 tokens.
- **Training:** 15.42T tokens on 2,304 NVIDIA GB300s in about 60 days. River estimates
  about 1.38M GPU-hours, "~$7.5M all-in" at $5.45 per GPU-hour.
- **Licence:** commercial use, fine-tuning, RL, distillation, and redistribution are
  allowed. Distributed derivative models must carry "River" in their name. The full
  licence text was not read; this is River's own summary.
- **Serving:** the Hugging Face card gives vLLM and SGLang instructions. No hosted
  inference API is listed (as of 2027-01-01). River's own API is for post-training
  (SFT, RL, distillation).
- **Benchmarks (River's, same harness):** against DeepSeek-V4-Pro-Base (33T tokens),
  SWE-bench Verified (function-level) 59.91% vs 44.40%, MATH 82.18% vs 71.24%, GPQA
  Diamond 57.07% vs 51.52%. River says it trails DeepSeek on SimpleQA and TriviaQA.
  Nothing is independently verified yet.

## Why it matters

It is the largest open-weight base model in the library so far, and its licence is
among the most permissive at this size. The claimed training cost, under $10M, suggests
that small teams can now pre-train frontier-scale base models.
