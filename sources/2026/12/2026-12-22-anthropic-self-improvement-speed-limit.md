---
title: "Piloting a speed limit on AI self-improvement"
url: https://www.anthropic.com/news/piloting-a-speed-limit
archived:
type: article
author: Anthropic
date_published: 2026-12-21
date_added: 2026-12-22
tags: [anthropic, safety, industry]
topics: [models/claude]
---

## Summary

Anthropic reports on an internal pilot, announced on 2026-11-30, that bars a newly
trained frontier model from capabilities research for its first 14 days while allowing
safety work. For the internal model it calls "Model 8", capabilities-research use fell
to 0.3% of usage from about 12% for the previous model in the same window.

## Key points

- **Rule:** for 14 days after training ends, a new frontier model may be used for safety
  work but not capabilities research. Model 8 finished training on 2026-12-03; the
  policy applied from 2026-12-04.
- **Blocked work:** compute-multiplier research, speeding up training, building RL
  environments and datasets for capabilities, and directing other models to do these.
- **Result (preliminary):** 0.3% of Model 8 usage (95% CI 0.1–1.1%) went to capabilities
  research, versus about 12% (95% CI 11–14%) for Model 7; Anthropic calls this a
  roughly 98% reduction.
- **Enforcement:** mainly staff, with AI agents as a second check; over 95% of policy
  questions answered within 24 hours; violations described as minor and unintentional.
- A rule keeping maths and science results out of training was dropped after the period
  because it could not be enforced reliably. A redacted policy is published at
  anthropic.com/document/model-8-waiting-period-policy (not read).

## Why it matters

A concrete, measured attempt to slow recursive AI R&D, following Anthropic's
2026-12-10 move of its automated-AI-R&D risk rating to "uncertain".
