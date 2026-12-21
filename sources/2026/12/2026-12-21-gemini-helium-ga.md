---
title: "Gemini Helium generally available, with robotics plugins for Antigravity"
url: https://aistudio.google.com/docs/models/gemini-helium
archived:
type: docs
author: Google
date_published: 2026-12-18
date_added: 2026-12-21
tags: [google, llm, coding-agents, plugins, robotics, cost]
topics: [models/gemini]
---

## Summary

Google made Gemini Helium (`gemini-helium`) generally available on 2026-12-18 in the
Gemini API and AI Studio, on free and paid tiers. It succeeds Gemini 4 Hydrogen as the
low-cost model, at the same price, with stronger agentic coding and multimodal
reasoning. A companion Google Developers Blog post adds four robotics plugins for
Google Antigravity.

## Key points

- **Model:** `gemini-helium`, on the Interactions API and `generateContent`. Text,
  image, video, audio, and document input; text output. 1,048,576-token unified context;
  65,536 output tokens per request by default, configurable up to the full window.
- **Thinking levels:** `minimal`, `low`, `medium`, `high` (default), `xhigh`.
- **Tools:** code execution, computer use, file search, function calling, Search and
  Maps grounding, URL context, structured output, tool retrieval (preview). No Live API,
  no explicit caching (implicit only), no image or audio generation.
- **Prices per 1M tokens (standard paid tier, 2026-12-18):** $1.50 input, $7.50 output
  including thinking, $0.075 cached. Batch and Flex: $0.75 / $3.75. Priority: $2.70 /
  $13.50. Free tier available. Same standard price as Hydrogen.
- **Robotics plugins (Antigravity):** a "Robotics & Hardware Engineering" shelf with
  Planning & Control, Simulation (MuJoCo Studio), Hardware Design (CAD and simulation),
  and Human-Robot Interaction. Install from Antigravity's Customizations with Helium
  selected; skills are Apache 2.0 at
  <https://github.com/google-deepmind/robotics-antigravity-plugin>
  ([blog post](https://developers.googleblog.com/go-agentic-across-robotics-domains-with-gemini-helium-and-google-antigravity/)).
- **Google's figures:** with the plugin, interactive control runs finished up to 55%
  faster with up to 58% fewer tokens than Hydrogen, and a 21-task hardware benchmark
  went from 71% to 100% pass rate. Not independently checked.

## Why it matters

Google's cheap tier moves on a month after Hydrogen with no price change, and Helium
drops the "Gemini 4" prefix from the name.
