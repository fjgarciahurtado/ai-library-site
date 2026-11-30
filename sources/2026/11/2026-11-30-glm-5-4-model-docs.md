---
title: "GLM-5.4 model page (Z.ai docs)"
url: https://docs.z.ai/guides/llm/glm-5.4
archived:
type: docs
author: Z.ai
date_published:
date_added: 2026-11-30
tags: [other-provider, transformers, coding-agents]
topics: [fundamentals/transformers, models/open-weight]
---

## Summary

Z.ai's official model page for GLM-5.4, read on 2026-11-30 because the announcement blog
post still returns an empty page to automated reads. It confirms the loop design: 28
layers of the GLM-5 base model are reused across **two** iterations. The page gives
context and output limits and availability, but no numeric benchmarks in text, no
licence, and no API price. The page carries no date.

## Key points

- **Loop design:** 28 layers of the GLM-5 base (about 750B scale) run twice. Z.ai claims
  intelligence "comparable to 2T-3T parameter models"; no total or active parameter
  count is stated.
- **Extra cost:** the second pass needs only one sliding window of KV cache, not a full
  context cache, and Z.ai calls the deployment cost increase over GLM-5.3 "well under
  control" at 1M context. No figure is given. Throughput is up to 200 tokens/s off-peak
  and 70–80 tokens/s at peak.
- **Limits:** 1M-token context, 128K maximum output; accepts text, image, video, and file
  input.
- **Benchmarks:** only charts (a win-rate chart and a 30B ablation) that could not be read
  as text. The text says the largest gains are in maths, scientific reasoning, and long
  context, and that output length falls 10–14% on GPQA-Diamond and MMLU-Pro.
- **Known weakness:** Z.ai says the model can get caught in overly long "marathon
  thinking" loops.
- **Availability:** all GLM Coding Plan users; weekly-quota plans get 1.5x the GLM-5.3
  quota. The API will open "upon completion of the security assessment", so there is no
  API price yet (GLM-5.3 is $1.40 input / $4.40 output per 1M tokens). No open weights on
  Hugging Face as of 2026-11-30.

## Why it matters

It replaces second-hand descriptions with the vendor's own facts: two loop passes, a
small KV-cache overhead, and gains concentrated in reasoning-heavy tasks. Benchmark
numbers are still missing.
