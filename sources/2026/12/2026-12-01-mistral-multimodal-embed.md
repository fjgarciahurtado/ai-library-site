---
title: "Introducing Mistral Multimodal Embed (Clipstral)"
url: https://mistral.ai/news/mistral-multimodal-embed/
archived:
type: release
author: Mistral AI
date_published: 2026-11-30
date_added: 2026-12-01
tags: [mistral, embeddings, multimodal, open-source]
topics: [fundamentals/embeddings, models/open-weight]
---

## Summary

Mistral released Mistral Multimodal Embed, codenamed Clipstral, on 2026-11-30. It is a
1.24B-parameter open-weight model, licensed Apache 2.0, that embeds images, short
videos, and multilingual text into one 1,024-dimensional space for search and zero-shot
classification. Weights and inference code are on Hugging Face. The announcement and
model page name no hosted API endpoint or price.

## Key points

- **Size:** 1.24B parameters in total: a 409M vision encoder, a 50M video encoder, and a
  783M text encoder.
- **Inputs:** images at native aspect ratio (tested from 224 to 1036 px), video as 16
  frames per clip (trained on clips up to about a minute), and text with a 131k-token
  multilingual tokenizer. There is no audio. Each input is embedded separately; mixed
  image-and-text input is not encoded jointly.
- **Output:** 1,024-dimensional L2-normalised vectors, so a dot product gives cosine
  similarity.
- **Use:**
  - Load `mistralai/Mistral-Multimodal-Embed` with `transformers`, passing
    `trust_remote_code=True`; the model card also uses the ID `...-Embed-1B`.
  - Encode with `get_text_features`, `get_image_features`, and `get_video_features`.
  - It runs on a single H100 or H200.
- **Mistral's results:** 37 zero-shot benchmarks against 13 open encoders up to 4B
  parameters.
  - Image retrieval: 80.2 mean R@1, against 77.5 for Qwen3-VL-Embedding-2B.
  - Video retrieval: 64.0, against 61.9.
  - It trails on image classification (79.2 against 81.6 for PE-Core-G) and slightly on
    video classification (57.0 against 57.8).
  - These are Mistral's own numbers.
- Fine-tuning is offered through Mistral Forge.

## Why it matters

A small, permissively licensed encoder that handles images, video, and text together
makes multimodal search over your own media practical on one GPU, without sending data
to an API.
