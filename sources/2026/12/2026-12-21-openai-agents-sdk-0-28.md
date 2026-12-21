---
title: "OpenAI Agents SDK (Python) v0.28.0"
url: https://github.com/openai/openai-agents-python/releases/tag/v0.28.0
archived:
type: release
author: OpenAI
date_published: 2026-12-18
date_added: 2026-12-21
tags: [frameworks, agents, openai, sdk, mcp, multi-agent]
topics: [frameworks/landscape]
---

## Summary

Version 0.28.0 (2026-12-18) of the stable 0.x line of OpenAI's Agents SDK adds a typed
A2A client, per-call approval for MCP tools, automatic renewal of expired Streamable
HTTP MCP sessions, and new voice-pipeline limits. The voice pipeline's default models
change.

## Key points

- **A2A client:** `pip install "openai-agents[a2a]"` gives `A2AClient` for A2A 1.0
  JSON-RPC messages and task operations, so an Agents SDK app can call agents on other
  frameworks.
- **MCP approvals:** `mcp_config={"tool_needs_approval": True}` requires approval for
  every MCP tool call, on top of server rules (new approval-state schema 1.27).
- **MCP sessions:** `MCPServerStreamableHttp(..., renew_expired_session=True)` renews
  an expired session without replaying the failed call.
- **Streaming errors:** `stream_events()` failures report `failure_stage` (`model`,
  `input_guardrail`, `output_guardrail`, or `None`).
- **Tracing:** `get_trace_processors()` and `remove_trace_processor()`.
- **Voice:** `VoicePipeline` gains `max_concurrent_tts_calls` and
  `max_buffered_audio_bytes` (off by default). Behaviour change: it now defaults to
  `gpt-realtime-2.1-mini` instead of `gpt-4o-mini-tts`, and realtime input
  transcription defaults to `gpt-live-transcribe`.
- Minimum `openai` client is now 3.48.0.

## Why it matters

A2A support arrives in the stable line, not only the 1.0 alphas, and per-call MCP
approval gives a simple human-in-the-loop switch for untrusted servers.
