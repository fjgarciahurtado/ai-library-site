---
title: "OpenAI Agents SDK v1.0.0-alpha.3: Codex harness"
url: https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.3
archived:
type: release
author: OpenAI
date_published: 2026-12-02
date_added: 2026-12-03
tags: [openai, sdk, frameworks, agents, coding-agents]
topics: [frameworks/landscape]
---

## Summary

The third alpha of the OpenAI Agents SDK 1.0 line (2026-12-02, GitHub only, not on PyPI)
makes the Codex harness the default. `from openai_agents import Agent, Runner` now runs
what the release calls "the same agent loop as the Codex CLI" inside your Python process,
while your app supplies tools, permission checks, approvals, and storage. The previous
loop moves to `openai_agents.classic`.

## Key points

- Install from the release wheels (four platforms, CPython 3.10 to 3.14, with
  `SHA256SUMS`). An unpinned install by package name can still pick the 0.x line.
- **New layout:** Codex harness at the root, Codex tools in `openai_agents.codex`, the
  old loop (with voice and Python model adapters) in `openai_agents.classic`, and
  realtime in `openai_agents.realtime`. There is no `agents` alias.
- **What the Codex harness does:** reacts to tool results, compacts long conversations,
  and resumes saved checkpoints on another worker.
- **Migration:** code and saved conversations do not migrate automatically; read
  `result.output_text` instead of Classic's `result.final_output`.

## Why it matters

OpenAI is following the same path as Anthropic's Claude Agent SDK: the vendor's coding
agent harness becomes the default agent library. Anyone building on the 0.x API should
expect a real migration when 1.0 ships.
