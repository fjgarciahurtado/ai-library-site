---
title: "Claude Agent SDK (TypeScript) v0.3.333"
url: https://github.com/anthropics/claude-agent-sdk-typescript/releases/tag/v0.3.333
archived:
type: release
author: Anthropic
date_published: 2026-11-30
date_added: 2026-12-01
tags: [anthropic, sdk, frameworks, mcp]
topics: [frameworks/landscape, tooling/mcp]
---

## Summary

Version 0.3.333 of the TypeScript Claude Agent SDK (2026-11-30, matching Claude Code
2.1.333) changes how MCP server configuration is handed to Claude Code by default. It
also adds progress descriptions to long-running tool calls and fixes subagent transcript
bugs.

## Key points

- **Breaking:** `mcpServersDelivery` now defaults to `'initialize'`. Apps that pass
  stdio, HTTP, or SSE `mcpServers` and run on Claude Code older than 2.1.326 must upgrade
  Claude Code or set `mcpServersDelivery: 'argv'`.
- **Progress:** `tool_progress` heartbeats for Bash, PowerShell, Agent, and Monitor calls
  now include a `description`. A host that connects mid-call can show what is running.
- **Git results:** Bash and PowerShell results can carry `gitOperation.pr.changed`. It is
  `false` when `gh` reported nothing to do.
- **Fixes:** `getSubagentMessages()` no longer drops tool calls from subagents that run
  tools in parallel, and `getSessionMessages` no longer hangs on transcripts over 2 GiB.
- The Python SDK had no matching release by 2026-12-01 (latest v0.2.189, 2026-11-25).

## Why it matters

Anyone embedding Claude Code through the TypeScript SDK with their own MCP servers should
check their Claude Code version before upgrading.
