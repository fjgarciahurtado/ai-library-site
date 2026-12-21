---
title: "Microsoft Agent Framework python-1.29.0"
url: https://github.com/microsoft/agent-framework/releases/tag/python-1.29.0
archived:
type: release
author: Microsoft
date_published: 2026-12-18
date_added: 2026-12-21
tags: [frameworks, agents, sdk, mcp, anthropic]
topics: [frameworks/landscape]
---

## Summary

Python release 1.29.0 of Microsoft Agent Framework (2026-12-18) adds token, cost, and
time budgets for autonomous agent loops, plus loop signals that steer a run or tell it
to stop. It also adds MCP server identity to telemetry and structured shell logs, and
changes the Claude integration.

## Key points

- **Loop budgets:** `AgentLoopMiddleware` in `agent-framework-core` accepts token, cost,
  and time budgets, and loop signals can steer an autonomous run or end it. The release
  notes do not name the parameters; a new sample ("autonomous loop budgets and
  signals") shows usage.
- **Telemetry:** tool and prompt spans now carry the MCP server's identity, so traces
  show which server a tool came from.
- **Shell:** `agent-framework-tools` writes structured logs for shell execution.
- **Changed:** `agent-framework-claude` sends prompt text verbatim by default and
  requires Claude Agent SDK 0.2.158 or later; `agent-framework-ag-ui` no longer puts
  executor input and completion data in `ACTIVITY_SNAPSHOT` events.

## Why it matters

Hard budgets on autonomous loops are a basic safety control that most frameworks leave
to the developer; here they become middleware settings.
