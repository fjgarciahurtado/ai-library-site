---
title: "OpenAI Agents SDK v1.0.0-alpha.7"
url: https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.7
archived:
type: release
author: OpenAI
date_published: 2026-12-14
date_added: 2026-12-15
tags: [openai, sdk, frameworks, agents, tool-use, multi-agent]
topics: [frameworks/landscape]
---

## Summary

The seventh GitHub-only alpha of the Codex-based 1.0 line of the OpenAI Agents SDK
(Python), published 2026-12-14. It extends Code Mode to stored Responses and function
tools, adds sub-agent and tool-catalogue support to the experimental Temporal adapter,
and makes two breaking changes for alpha testers. The stable line stays 0.26.x.

## Key points

- **Code Mode:** now works with stored Responses, through `previous_response_id` chains
  or a provider-side `server_conversation_id`, and can call function tools.
  `direct_only=True` keeps a tool callable only directly by the model, not from code
  cells.
- **Hooks and agents as tools:** `RunHooks.on_tool_arguments_delta` reports progress
  from partial arguments (the notes warn never to use it to authorize a call);
  `Agent.as_tool()` gains `max_turns`.
- **Temporal adapter (experimental):** specialist agents via `as_tool()`,
  `run_with_subagents` for concurrent children, and `TemporalToolCatalog` for searchable
  tool catalogues.
- **Breaking:** an `exec_command` approval covers one attempt only; a retry with wider
  permissions gets a new approval ID, so drop caches keyed by command or call ID. The
  Codex MCP adapter now validates declared output schemas and rejects unsupported rules
  (`pattern`, `uniqueItems: true`, remote or recursive `$ref`) at discovery.
- **Migration:** `conversation_id` is deprecated (it refers to local storage). The POSIX
  sandbox gateway restarts Python with `-I`, so the SDK must be installed in that
  interpreter. Sessions saved with `direct_only` cannot be read by alpha.6.

## Why it matters

The 1.0 line is converging on Code Mode plus durable execution (Temporal) as its answer
to large tool sets and long runs. Alpha testers with MCP servers that use regex or
`uniqueItems` in output schemas will see them rejected.
