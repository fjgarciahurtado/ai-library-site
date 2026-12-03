---
title: "GLM-5.4 on Mistral Cloud"
url: https://mistral.ai/news/glm-5-4/
archived:
type: article
author: Mistral AI
date_published: 2026-12-02
date_added: 2026-12-03
tags: [mistral, other-provider, open-source, coding-agents, cost]
topics: [models/open-weight]
---

## Summary

Mistral made Z.ai's GLM-5.4 available on Mistral Cloud on 2026-12-02, which it calls day
zero. It is the first API access to GLM-5.4 outside Z.ai's Coding Plan, served from EU
regional endpoints with zero data retention. The post gives prices and limits but names
no licence and does not mention open weights.

## Key points

- Model ID `zai-glm-5-4`.
- Context up to 1M tokens, output up to 128K tokens.
- Price, the same as GLM-5.3 on Mistral: $1.40 input, $0.14 cached input, and $4.40
  output per 1M tokens (as of 2026-12-02).
- Supports thinking mode, function calling, structured output, context caching, and
  image input.
- Access on demand, by committed usage, or as dedicated capacity.
- The page says "750B Active Parameters". This seems high for active parameters and may
  mean total parameters; Z.ai's own pages have not confirmed it.

## Why it matters

GLM-5.4 can now be used through an EU-hosted API at GLM-5.3 prices, so you no longer need
Z.ai's Coding Plan to try it. It still does not answer whether the weights will be
released.
