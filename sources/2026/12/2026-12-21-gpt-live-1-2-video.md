---
title: "Introducing GPT-Live-1.2 with full-duplex video"
url: https://openai.com/index/introducing-gpt-live-1-2
archived:
type: release
author: OpenAI
date_published: 2026-12-18
date_added: 2026-12-21
tags: [openai, multimodal, llm]
topics: [models/gpt]
---

## Summary

OpenAI released GPT-Live-1.2 on 2026-12-18, a voice model that adds native full-duplex
video: it listens, speaks, and watches a live camera or shared screen at the same time.
It is the default voice model in ChatGPT for paid plans and in Codex voice, and is
available in the API with a new `speech_eagerness` parameter.

## Key points

- **Models:** GPT-Live-1.2, and GPT-Live-1.2 Quip, the default for Free and Go users in
  ChatGPT. The post gives no API model ID string.
- **ChatGPT:** default voice for Plus, Pro, Business, and Enterprise; live video and
  screen sharing on iOS and Android (tap the video icon in a voice chat, or + then
  "Share screen"). These features no longer use Advanced Voice, retired earlier in
  December.
- **API:** live video input is available; `speech_eagerness` controls how quickly the
  model replies. Guide: <https://developers.openai.com/api/docs/guides/live>.
- **Voices:** 10 new API voices (40 total); 15 new ChatGPT voices (41 total, 11
  languages).
- **Not stated:** pricing, context window, and session limits are not in the post
  (checked 2026-12-21).
- **Limitations (OpenAI's own):** may miss quick movements, misread small text, or
  claim a skipped step was done. System card:
  <https://deploymentsafety.openai.com/gpt-live-1-2>.

## Why it matters

Full-duplex voice plus video in one model makes "show the agent your screen and talk"
a standard API capability, matching Google's `gemini-live-duplex-1` from the same week.
