---
title: "Using decision models with A2UI"
url: https://developers.googleblog.com/using-decision-models-with-a2ui/
archived:
type: article
author: Greg Spencer and Vishal Motwani (Google)
date_published: 2026-12-21
date_added: 2026-12-22
tags: [google, frameworks, agents, structured-output, cost]
topics: [frameworks/landscape]
---

## Summary

Google added `a2ui-agent-experimental`, a Python extension package for the A2UI Agent
SDK, that lets a small, fast "decision model" choose and fill a UI template while the
LLM only writes content. On Google's benchmark it matches LLM-written layouts with far
fewer input tokens.

## Key points

- **Install:** the package is on PyPI as `a2ui-agent-experimental`; the post gives no
  install command or code and points to a2ui.org/quickstart/decision-models/ and
  a2ui.org/guides/decision-models/.
- **DecisionCascadeRouter:** runs before the LLM to decide whether a request needs a
  screen and which registered template fits (default match threshold 0.7). Requests with
  no matching template fall back to A2UI Express, where the LLM writes the layout.
- **DecisionFormat:** fills a registered template with optional components and binds
  data from the LLM's content; low-confidence cases fall back to A2UI Express.
- **Results (Google's figures):** on 16 structured screens DecisionFormat passed 93.8%
  of runs, the same as A2UI Express, with 12x fewer input tokens.
- **Decision models:** `gemini-decision-2` (262K tokens, images, audio, video, PDFs) and
  TypeSafe's Jev (64K tokens). For a batch of about five questions the median latency
  was 113 ms on Jev and 317 ms on `gemini-decision-2`.

## Why it matters

A practical pattern for generative UI: route layout choice to a cheap classifier-style
model and reserve the LLM for content, cutting tokens and latency.
