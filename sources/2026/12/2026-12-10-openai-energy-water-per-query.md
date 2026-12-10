---
title: "How much water and electricity does AI use? (OpenAI)"
url: https://openai.com/index/how-much-water-and-electricity-does-ai-use
archived:
type: article
author: OpenAI
date_published: 2026-12-09
date_added: 2026-12-10
tags: [openai, industry, deployment]
topics: [models/gpt]
---

## Summary

OpenAI published measured electricity, water, and emissions per query for ChatGPT and
Codex, based on July 2026 traffic. The median query uses about 0.33 Wh, and the average
is pulled up by a long tail of heavy requests. Training, API traffic, construction, and
chip manufacturing are excluded from the headline numbers.

## Key points

- **Electricity per query:** median 0.33 Wh, average 2.9 Wh, 90th percentile 2.7 Wh (the
  average exceeds p90 because of a few very large requests).
- **Data-centre water per query:** median 0.002 mL, average 0.97 mL. Water used to make
  the electricity (U.S. sites only): median 0.91 mL, average 11 mL.
- **Emissions (U.S. sites only):** median 0.15 g CO2e, average 1.5 g.
- From March to July 2026, average electricity per query fell 27% and data-centre water
  per query fell 49%.
- Training is reported separately: about 2.43 Wh per query so far for one flagship model.

## Why it matters

These are first-party, per-query figures with medians and tails, which are more useful
than earlier third-party estimates. They do not cover API use, so agent workloads run via
the API are not represented.
