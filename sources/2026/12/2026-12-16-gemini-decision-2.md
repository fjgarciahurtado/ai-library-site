---
title: "Gemini Decision 2: a frontier decision model"
url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/
archived:
type: article
author: Google
date_published: 2026-12-15
date_added: 2026-12-16
tags: [google, llm, multimodal, cost]
topics: [models/gemini, practices/cost-and-caching]
---

## Summary

Google released Gemini Decision 2 (`gemini-decision-2`) on the Decisions API on
2026-12-15. It is a classifier-style model that returns yes/no probabilities and a
confidence score with no generated output. Input costs $0.10 per 1M tokens and output is
free.

## Key points

- **Model ID:** `gemini-decision-2`, on the Decisions API (`v1beta`), alongside Gemini
  Decision 1 (Gemini API changelog, 2026-12-15).
- **Price (2026-12-15):** $0.10 per 1M input tokens, $0 output.
- **Claims:** ties for the top score (79) on the Artificial Analysis Decision Index,
  with 120–170 ms end-to-end latency. These are Google's figures.
- **Input:** up to 256K tokens per request. Accepts text, images, audio, video, and
  PDFs.
- **Availability:** Google AI Studio (free tier for prototyping), and public preview in
  Gemini for business.
- **Good for:** routing, moderation, guardrail checks, and LLM-judge style pass/fail
  decisions where you only need a probability.

## Why it matters

Decision models compete directly with OpenAI's Decisions API at the same $0.10 input
price. Adding multimodal input and 256K context makes them usable for checking documents
and media, not just short text.
