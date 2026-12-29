---
title: "Ling-3.3-flash model card (inclusionAI, Ant Group)"
url: https://huggingface.co/inclusionAI/Ling-3.3-flash
archived:
type: docs
author: inclusionAI (Ant Group)
date_published: 2026-12-25
date_added: 2026-12-29
tags: [open-source, llm, multimodal, deployment, other-provider]
topics: [models/open-weight]
---

## Summary

Ant Group's inclusionAI team published Ling-3.3-flash, a native multimodal MoE model
with 560B total and 25B active parameters, 1M-token context, and an MIT licence on
Hugging Face. The card is undated. A news report says the repo appeared on 2026-12-24,
the card was filled in on 2026-12-25, and Ant announced it on 2026-12-26; no Ant
announcement page was found, so 2026-12-25 is an estimate.

## Key points

- **Size and architecture:** 560B total, 25B active (Hugging Face counts 564B). It is a
  hybrid linear-attention MoE with 72 layers in a 7:1 ratio of KDA (linear) to CSA layers,
  4 dense layers, and 512 routed experts plus 1 shared, 8 active per token.
- **Input and context:** text, image, and video in; 1M tokens.
- **Licence:** MIT (Hugging Face tag), plus an organisation note about third-party rights.
- **Benchmarks (publisher figures, against Ling-3.2-flash):** Artificial Analysis
  Intelligence Index 41 (was 30); Terminal-Bench-Science 39.0% (was 19.1%); AA-Omniscience
  hallucination rate 20.8% (was 34.7%).
- **Serving:** SGLang with `--tp-size 8 --reasoning-parser auto --tool-call-parser auto`
  (Docker image `lmsysorg/sglang:ling-3.3-flash`; 4× GB300 also works), with an optional
  `Ling-3.3-flash-dspark` draft model for speculative decoding. vLLM needs a source build
  and `--tool-call-parser ling3 --reasoning-parser ling3` on 8× H200/H20-3e or 4
  Blackwell GPUs. It is not on Hugging Face Inference Providers.
- **Usage:** temperature 1.0, top_p 0.95, top_k 20; thinking is on by default and can be
  turned off per request with `chat_template_kwargs: {"enable_thinking": false}`.

## Why it matters

It is one of the largest open models under a plain MIT licence with 1M context and
multimodal input, adding another to the list of permissively licensed frontier-scale
Chinese releases.
