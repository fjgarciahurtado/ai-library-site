---
title: "Mistral 5 Flash and Nano Preview weights on Hugging Face (NemoChonk)"
url: https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview
archived:
type: docs
author: Mistral AI
date_published: 2026-12-17
date_added: 2026-12-29
tags: [open-source, llm, multimodal, deployment, mistral]
topics: [models/open-weight]
---

## Summary

The Mistral 5 preview models announced on 2026-12-17 already have public, ungated
weights on Hugging Face under the internal name "NemoChonk":
`NemoChonk-Flash-422B-A24B-Preview` and
[`NemoChonk-Nano-95B-A7B-Preview`](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview),
grouped in the [Mistral 5 collection](https://huggingface.co/collections/mistralai/mistral-5).
Checked 2026-12-29.

## Key points

- **Flash:** 422.1B total, 24.1B active; image and text in; 1M context. Runs on 8× H100,
  4× H200, 2× B200, or 2× B300.
- **Nano:** 95.2B total, 6.7B active; image and text in; 1M context; MXFP4 weights. Runs
  on one H100 or H200 (FP8).
- **Licence:** Mistral 5 Ecosystem Open-Weight License, a modified MIT licence.
  Model-as-a-service use, or any organisation with over $1B annual revenue, needs a
  separate agreement with Mistral. That revenue limit is new: the Large 4 licence
  restricted only model-as-a-service use.
- **Serving:** Mistral recommends its own vLLM fork
  (`github.com/mistral/Mistral5-NemoChonk-Preview`) for now. Settings: temperature 1.0,
  top_p 1.0, min_p 0.005; `reasoning_effort` low, high (default), or max.

## Why it matters

The Mistral 5 weights can be self-hosted now, before the final release. The new $1B
revenue limit makes this licence stricter than Mistral's earlier open-weight terms.
