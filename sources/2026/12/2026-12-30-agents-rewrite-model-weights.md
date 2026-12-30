---
title: "When Agents Can Rewrite Model Weights"
url: https://arxiv.org/abs/2612.44245
archived:
type: paper
author: Yutao Sun, Yue Xu, Mingshuai Chen, Tiancheng Zhao
date_published: 2026-12-28
date_added: 2026-12-30
tags: [research, training, agents, fine-tuning]
topics: [fundamentals/training-and-fine-tuning]
---

## Summary

This paper studies agents that edit a model's weights directly, without gradient
training, to change how the model behaves. The authors find that such edits give strong
control over existing behaviour, for example enforcing rules, resisting attacks, or
curbing repetition. They find little evidence that edits add new reasoning ability. The
paper was submitted 2026-12-28 and revised 2026-12-29 (v2), and was a top paper on
Hugging Face Daily Papers on 2026-12-30.

## Key points

- **Control, not new skills:** A published weight edit claimed a gain on MATH-500. The
  original model nearly matched that gain once truncated answers were retried with
  thinking turned off.
- **The editing model matters:** Across 48 matched editing sessions on Qwen3.5
  checkpoints, all four main scores went up as the editing agent changed from GPT-5.6 to
  GPT-6 to GPT-6.3.
- **Targeted repair beats rollback:** Editing a single output row curbed repetitive
  output and kept 96.6% of the newly correct answers. Rolling back the edit would have
  lost them.
- **Proposal:** The authors suggest agent-driven weight editing between gradient updates
  as a third way to steer training, alongside choosing data and choosing the algorithm.

## Why it matters

This points to a cheap way to patch specific behaviours in open-weight models without
fine-tuning. It also warns against reading benchmark gains from such edits as new
capability. The results come from one group on Qwen3.5 checkpoints and have not been
reproduced independently.
