---
title: "Gemini 4 Live and Gemini 4 Live Translate"
url: https://aistudio.google.com/docs/changelog#2026-12-02
archived:
type: release
author: Google
date_published: 2026-12-02
date_added: 2026-12-03
tags: [google, multimodal, reasoning, tool-use]
topics: [models/gemini]
---

## Summary

On 2026-12-02 Google added two Live API models to the Gemini API: `gemini-4-live` for
real-time voice agents and `gemini-4-live-translate` for speech-to-speech translation.
Both keep the price of the models they replace and get higher rate limits. This note is
based on the Gemini API changelog entry (the old `ai.google.dev` changelog URL now
redirects to AI Studio); no separate announcement post was read.

## Key points

- **`gemini-4-live`:**
  - One endpoint for fast dialogue plus deeper background reasoning.
  - With `thinking_level` omitted or `MINIMAL`, time to first audio is over 3x faster
    than Gemini 3.8 Live (Google's figure). `LOW`, `MEDIUM`, and `HIGH` add multi-step
    reasoning and asynchronous tool use.
  - More than 2,000 preset voices; custom voice replication for Tier 3 projects.
  - Proactive Video, mid-session instruction and tool updates with
    `send_context_update`, and better voice activity detection for telephony.
  - Token prices match Gemini 3.8 Live; no absolute prices or context window are given
    in the entry.
- **`gemini-4-live-translate`:**
  - Real-time speech-to-speech translation in 70+ languages (4,900+ pairs).
  - Starts in under two seconds, about half the wait of Gemini 3.5 Live Translate.
  - Optional extended voice library via `speechConfig`; voices from the Voices API are
    not supported.
  - Price matches Gemini 3.5 Live Translate.

## Why it matters

Voice agents can now change their tools and instructions mid-call and choose how much to
think, without a price increase. This brings the Gemini 4 generation to the Live API.
