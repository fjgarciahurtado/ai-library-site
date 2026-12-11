---
title: "Amazon Ergo model card"
url: https://huggingface.co/Amazon-FMR/Ergo
archived:
type: docs
author: Amazon Frontier Model Research
date_published: 2026-12-01
date_added: 2026-12-11
tags: [open-source, other-provider, coding-agents, cost, deployment]
topics: [models/open-weight]
---

## Summary

Ergo is Amazon's first open-weight model, released on 2026-12-01 by Amazon Frontier
Model Research. It is a 1.1T-parameter mixture-of-experts model (55B active) aimed at
agentic coding, published under the Amazon Ergo Open-Weights License and also sold on
Amazon Bedrock. It is added late: the release came out before 2026-12-10 and was missing
from the library.

## Key points

- Architecture: MoE transformer with 256 routed experts (8 active per token) plus 1 shared
  expert; 1,048,576-token context, 128K max output, knowledge cutoff June 2026. Text
  only, and it always reasons (fixed effort). Recommended sampling: temperature 1.0,
  top_p 0.99.
- Licence: free; running, fine-tuning, modifying, redistributing, and commercial use are
  allowed subject to an acceptable use policy (the AUP text itself was not read).
  Training data and full recipe are not released.
- Weights: MXFP4 in `Amazon-FMR/Ergo` (626 GB), MXFP8 in `Amazon-FMR/Ergo-mxfp8`
  (1.17 TB), BF16 in `Amazon-FMR/Ergo-bf16` (2.22 TB; use this one for Transformers
  inference or fine-tuning). No GPU requirements are stated beyond the sizes.
- Serving: `vllm serve "Amazon-FMR/Ergo"`, SGLang
  (`python3 -m sglang.launch_server --model-path "Amazon-FMR/Ergo"`), or Docker Model
  Runner (`docker model run hf.co/Amazon-FMR/Ergo`). OpenRouter lists it as
  `amazon/ergo-1.0`.
- Bedrock price (card, 2026-12-01): $1 per 1M input tokens, $0.03 per 1M cached input,
  $3 per 1M output, over 400 output tokens/s, zero data retention. A 2,200 tokens/s Turbo
  mode is in limited preview with no price yet.
- Amazon-reported benchmarks: DeepSWE 74.2, FrontierSWE v2 31.5, Terminal-Bench 4.0
  46.2, FMR-Bench AI SWE 65.4. On the card's own table Kimi K3.1 Pro beats it on DeepSWE
  (77.9) and Terminal-Bench 4.0 (63.3), so "leading US open-weight model" excludes
  Chinese models.

## Why it matters

A large US lab now ships frontier-scale open weights under a permissive commercial
licence, with an unusually low hosted price. For local use it is out of reach of
ordinary hardware (626 GB even at MXFP4).
