---
title: "OpenAI Agents SDK v1.0.0-alpha.6"
url: https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.6
archived:
type: release
author: OpenAI
date_published: 2026-12-09
date_added: 2026-12-10
tags: [openai, frameworks, sdk, agents]
topics: [frameworks/landscape]
---

## Summary

The sixth alpha of OpenAI Agents SDK 1.0 lets each agent pick its own model provider,
including one that signs in with a local ChatGPT account through the bundled Codex CLI.
It also removes the default 10-call run limit and turns off server-side history by
default, both breaking changes against alpha.5.

## Key points

- **Per-agent providers:** `ResponsesProvider`, `ChatCompletionsProvider`,
  `CallbackProvider`, and `ChatGPTProvider` (uses a local ChatGPT sign-in via Codex CLI).
- **Breaking:** `max_turns` now defaults to `None` (no limit). Pass `max_turns=10` to keep
  the old behaviour; the classic (0.x) API still defaults to 10.
- **Breaking:** Responses API server-managed history is off by default
  (`store_response=False`).
- Session prompt-cache TTL accepts `"30m"` or `"12h"`.
- With a fixed API key, an HTTP 401 now ends the run at once with a non-retryable
  `unauthorized` error.
- With `guardian=True`, Guardian reviews every call to MCP-discovered tools, including
  read-only ones.

## Why it matters

Agents written for alpha.5 can now run without a turn limit, so loops need an explicit
`max_turns` or budget guard. The ChatGPT provider makes it possible to prototype agents on
a ChatGPT subscription instead of an API key.
