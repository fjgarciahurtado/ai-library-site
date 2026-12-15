---
title: "Claude Agent SDK (Python) v0.2.194 and TypeScript v0.3.347"
url: https://github.com/anthropics/claude-agent-sdk-python/releases/tag/v0.2.194
archived:
type: release
author: Anthropic
date_published: 2026-12-15
date_added: 2026-12-15
tags: [anthropic, sdk, agents, frameworks, multi-agent]
topics: [frameworks/landscape]
---

## Summary

The Python Agent SDK 0.2.194 (2026-12-15) lets an app wait for background sub-agents
before a session ends, and can route auto-mode actions to a person when the safety check
is unreachable. The TypeScript SDK 0.3.347
(<https://github.com/anthropics/claude-agent-sdk-typescript/releases/tag/v0.3.347>,
2026-12-14) matches Claude Code 2.1.347 and tightens which Bash commands run without a
permission check. Both bundle or match Claude Code 2.1.347.

## Key points

- **Python, `wait_for_background_agents`:** `receive_response()` keeps reading after the
  `ResultMessage` while background sub-agents still run. Without it, their work could be
  lost on `disconnect()`. The SDK now warns when it stops a CLI that is still running.
- **Python, `ask_when_auto_mode_cannot_check`** (off by default): in auto mode, calls
  whose safety check cannot be reached go to `can_use_tool` with
  `context.auto_mode_unchecked=True` instead of being refused. The TypeScript SDK has had
  `askWhenAutoModeCannotCheck` since 0.3.339.
- **Python fix:** `disconnect()` inside a `receive_response()` loop no longer raises
  `anyio.ClosedResourceError`. Install: `pip install claude-agent-sdk==0.2.194`.
- **TypeScript, breaking:** read-only or `acceptEdits` Bash commands that contain `$`,
  brackets, comments, assignments, newlines, or non-ASCII letters now go to `canUseTool`;
  with `dontAsk` or no callback they are denied.
- **TypeScript:** `rewindFiles()` reports `skippedForFailedBackup` and leaves such files
  alone; MCP tasks for subagents now also work on Bedrock, Vertex, Foundry, or with
  telemetry off (with `CLAUDE_AUTO_BACKGROUND_TASKS=1` and streaming input);
  `SendFeedbackInput`/`SendFeedbackOutput` types removed. Install:
  `npm install @anthropic-ai/claude-agent-sdk@0.3.347`.

## Why it matters

Apps that start background sub-agents should turn on `wait_for_background_agents`, or
they may drop results at shutdown. TypeScript apps that relied on `acceptEdits` or
`dontAsk` for shell commands with variables or brackets will see more prompts or denials.
