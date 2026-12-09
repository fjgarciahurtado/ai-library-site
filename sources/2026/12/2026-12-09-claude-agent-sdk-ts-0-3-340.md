---
title: "Claude Agent SDK (TypeScript) v0.3.340"
url: https://github.com/anthropics/claude-agent-sdk-typescript/releases/tag/v0.3.340
archived:
type: release
author: Anthropic
date_published: 2026-12-08
date_added: 2026-12-09
tags: [anthropic, sdk, agents, mcp]
topics: [frameworks/landscape, tooling/mcp]
---

## Summary

Version 0.3.340 (2026-12-08) of the TypeScript Claude Agent SDK matches Claude Code
2.1.340 and announces the move from MCP SDK v1 to v2: the `@modelcontextprotocol/sdk`
peer dependency is deprecated and will be replaced by `@modelcontextprotocol/server`
`^2.3.0` in a 0.3.x release at least seven days later.

## Key points

- **MCP SDK v2 migration:** apps that import from `@modelcontextprotocol/sdk` should
  declare it as their own dependency now, because the Agent SDK will stop pulling it in.
  Plan to move in-process MCP servers to `@modelcontextprotocol/server` 2.3+.
- **Permissions:** `acceptEdits` no longer covers `mv`; it goes to `canUseTool` unless a
  rule such as `Bash(mv *)` allows it.
- **Managed effort:** `lockedEffortLevel` fixes an effort level users cannot change.
- **Memory pressure:** `CLAUDE_CODE_ENABLE_BG_SHELL_PRESSURE_REAP` lets an idle headless
  session stop its background commands when memory runs critically low.

## Why it matters

This is the first Anthropic SDK in the library to set a dated path off MCP SDK v1, a
concrete step in the move to the stateless MCP protocol.
