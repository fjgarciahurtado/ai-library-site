---
title: "Grok 5 (SpaceX Super Intelligence)"
url: https://spacexsi.com/news/grok-5
archived:
type: release
author: SpaceX Super Intelligence
date_published: 2026-12-31
date_added: 2027-01-01
tags: [llm, other-provider, cost, evals]
topics: [fundamentals/llms]
---

## Summary

SpaceX Super Intelligence (formerly SpaceXSI, the Grok lab) released Grok 5 in beta on
2026-12-31. The announcement calls it a 1.8-trillion-parameter looped transformer trained
on 100 trillion tokens, in 11 days on 220,000 NVIDIA GPUs with a new C++ training stack.
Access is by request during the beta. On Artificial Analysis's Intelligence Index it
scores about level with Gemini 4 Neon, below GPT-6.3 Astra and Claude Opus 5.6.

## Key points

- **Access (2026-12-31):** beta by request at grok.com/grok-5-beta, in the Grok Build
  CLI, and through enterprise account teams. No weights; a model card is promised.
- **API price:** $2 per million input tokens, $6 per million output, $0.20 per million
  cached. The beta has 50% off. After the beta, a 1M-token long-context option costs 3×
  the standard price. The standard context length is not stated.
- **Artificial Analysis Intelligence Index v5.1.1** (as shown on the announcement):
  Grok 5 Beta 60, Grok 4.7 34, Gemini 4 Neon 59, GPT-6.3 Astra 61, Claude Opus 5.6 65.
- **Other benchmarks** (CodeBench 4.1, Terminal-Bench 4.1, SWE-Marathon, plus internal
  SpaceX and Tesla engineering tests) are self-reported. The headline claim that it
  "exceeds all publicly available models" on those internal benchmarks cannot be checked.
- Active parameters and architecture details beyond "looped" are not given.
- [Simon Willison's write-up](https://simonwillison.net/2026/Dec/31/grok-5-river-1/)
  matches the primary figures. It says "25 points" above Grok 4.7; the table gives 26.

## Why it matters

A fourth lab is now roughly level with the frontier on the independent index, at a
low output price ($6 per million). Looping layers, seen earlier in GLM-5.4, is being
used at very large scale.
