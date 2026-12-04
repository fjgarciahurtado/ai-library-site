---
title: "OpenAI Agents SDK v1.0.0-alpha.4"
url: https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.4
archived:
type: release
author: OpenAI
date_published: 2026-12-04
date_added: 2026-12-04
tags: [openai, sdk, frameworks, agents, mcp]
topics: [frameworks/landscape]
---

## Summary

The fourth 1.0 alpha of the OpenAI Agents SDK for Python (2026-12-04, GitHub wheel only,
not on PyPI) fills in much of what the Codex-based loop from alpha.3 lacked: MCP
servers, agents as tools, an A2A client, schema-checked final answers, Redis
checkpoints, and offline tests. It also changes how custom instructions combine with
the Codex base prompt.

## Key points

- **Structured output:** final answers are validated against JSON Schema before return.
- **Tools:** tool policies and deferred function definitions; for decorated functions
  without approval or an input transform, the model can fix invalid arguments in the
  same turn. An agent can be used as a tool.
- **MCP and A2A:** MCP server connections, including stdio servers inside sandboxes; an
  A2A client for approved endpoints that can continue tasks needing more input.
- **State and tracing:** Redis session checkpoints, filtering of conversation snapshots
  before storage, and OpenTelemetry trace streams.
- **Testing:** offline tests with scripted Responses API replies.
- **Breaking:** custom `instructions` now replace the Codex base prompt; use
  `instructions_mode="codex"` to append as in alpha.3. `RealtimeRunner` becomes
  `agent.start()`, and Codex `Runner` calls become `agent.run()`.

## Why it matters

With MCP, A2A, and agents-as-tools back, the 1.0 line is close to feature parity with
0.x. The instructions change matters for anyone testing the alphas with long system
prompts.
