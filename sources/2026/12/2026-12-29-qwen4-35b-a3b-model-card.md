---
title: "Qwen4-35B-A3B model card"
url: https://huggingface.co/Qwen/Qwen4-35B-A3B
archived:
type: docs
author: Qwen (Alibaba)
date_published: 2026-12-04
date_added: 2026-12-29
tags: [open-source, llm, multimodal, deployment, other-provider]
topics: [models/open-weight]
---

## Summary

The Hugging Face card for Alibaba's first Qwen4 open model: a small-active multimodal
MoE under Apache 2.0 with 1M-token native context. The card cites a December 2026
release and logs an MTP update on 2026-12-07. The publication date used here
(2026-12-04) comes from news reports and Ollama's support for the model in 0.40.21.

## Key points

- **Licence:** Apache 2.0, not the custom Qwen Community 1.0 licence used by
  Qwen3.8-Flash-Next.
- **Size:** 35B total with 3B active, plus 20B of n-gram embeddings and a 2B MTP
  (multi-token prediction) module. Hugging Face counts 57B parameters in all.
- **Architecture:** 40 layers in blocks of three Gated DeltaNet (linear attention)
  layers and one Qwen Sparse Attention layer (2,048-token budget), each followed by an MoE
  with 256 experts, 8 routed plus 1 shared active per token.
- **Context and input:** 1,048,576 tokens native; image and video input.
- **Reasoning control:** `reasoning_effort` set to `xhigh`, `high` (default), `low`, or
  `off`. Suggested sampling: thinking temperature 1.0, top_p 0.95, top_k 20; non-thinking
  temperature 0.7, top_p 0.8, presence_penalty 1.5.
- **Running it:** Transformers, vLLM, SGLang, and TokenSpeed, plus llama.cpp and Ollama
  (Ollama added it in 0.40.21; the exact `ollama run` tag was not checked). The card
  states no minimum versions.
- **Benchmarks (Hugging Face eval sidebar, mixed sources):** GPQA Diamond 86.9,
  DeepSWE 61.8, Terminal-Bench 4.1 21.2.

## Why it matters

The first Qwen4 weights go back to Apache 2.0, which answers part of the open question
about which Qwen releases use the custom community licence. With 3B active it runs on a
single consumer GPU or a laptop with enough memory.
