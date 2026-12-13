---
title: "Reasoning models (OpenAI API guide)"
url: https://developers.openai.com/api/docs/guides/reasoning
archived:
type: docs
author: OpenAI
date_published: 2026-12-13
date_added: 2026-12-13
tags: [openai, reasoning, prompting]
topics: [practices/prompting, models/gpt]
---

## Summary

OpenAI's guide to its reasoning models, read on 2026-12-13 (the page shows no update
date, so the read date is used). It lists the reasoning effort values and which models
accept them, and now recommends `gpt-6.3-astra` as the starting model for most reasoning
workloads.

## Key points

- **Effort values:** `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, and `max`.
- **Not every model takes every value:** GPT-6 Astra, GPT-6.2 Astra, and GPT-6.2 Sol
  reject `none` (HTTP 400); GPT-6.1 Sol supports neither `none` nor `minimal`; GPT-6.3
  Astra lists `low` to `max`. Older models such as gpt-5.5 are advised to move to `none`.
- **Default pick:** "Start with `gpt-6.3-astra` for most reasoning workloads."
- The docs moved from platform.openai.com to developers.openai.com (301 redirect).

## Why it matters

Prompts and code that set effort `none` to switch reasoning off break on the newest
models. Check the model's supported values before porting a prompt or config.
