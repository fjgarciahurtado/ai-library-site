---
title: "OpenAI Agents SDK v1.0.0-alpha.5"
url: https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.5
archived:
type: release
author: OpenAI
date_published: 2026-12-07
date_added: 2026-12-08
tags: [openai, sdk, frameworks, agents, multi-agent]
topics: [frameworks/landscape]
---

## Summary

The fifth alpha of OpenAI Agents SDK (Python) 1.0, a prerelease from 2026-12-07. Its
one new item lets sandboxes inherit the executor's environment; the release notes also
restate the 1.0 highlights collected over the alphas.

## Key points

- New: sandbox commands and command hooks can read executor variables such as
  `DOCKER_HOST` when you set `inherit_env="all"` on `Sandbox`.
- 1.0 highlights listed again: a Pydantic model as `output_type` with the typed value on
  `result.final_output`; handoffs to a named agent or registered native subagent roles;
  `usage.turn_with_subagents`; guardrails and `RunHooks`; steering an active turn by ID
  or stopping after the current tools; a detachable stream reader; on-demand compaction
  of session history; resuming a pending local tool approval after a worker restart.
- Still a prerelease: install with `pip install --pre openai-agents`.

## Why it matters

The 1.0 feature set appears settled; `inherit_env` makes sandboxes usable on hosts that
reach Docker or other services through environment variables.
