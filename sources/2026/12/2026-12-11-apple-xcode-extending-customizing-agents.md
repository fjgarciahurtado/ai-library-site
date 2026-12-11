---
title: "Xcode: Extending and customizing agents"
url: https://developer.apple.com/documentation/xcode/extending-and-customizing-agents
archived:
type: docs
author: Apple
date_published: 2026-09-30
date_added: 2026-12-11
tags: [ide, skills, plugins, mcp, coding-agents]
topics: [tooling/coding-agents]
---

## Summary

Apple's Xcode documentation on adding skills, plug-ins, subagents, and MCP servers to
Xcode's built-in coding agents, and on exporting Xcode's bundled skills for use by other
agents. Read on 2026-12-11 to find out which Xcode version provides the `xcrun agent`
command used by Apple's `xcode` plugin for Claude Code. The page carries no date;
`date_published` is the date of the earliest dated third-party report of the feature
(Classmethod, 2026-09-30), so treat it as approximate.

## Key points

- Xcode plug-ins can bundle subagents, MCP servers, and skills. Add them with the Add
  Plug-in button under Settings → Intelligence → Agents → Plug-ins.
- `xcrun agent skills export` exports the skills bundled with Xcode so that other agents
  can use them. The Claude agent configuration lives in
  `~/Library/Developer/Xcode/CodingAssistant/ClaudeAgentConfig`.
- The page does not document `xcrun agent plugin path --plugin-format claude` (the
  command the `xcode` marketplace plugin runs) and states no minimum Xcode version.
- Third-party evidence: Classmethod's write-up (2026-09-30,
  <https://dev.classmethod.jp/en/articles/xcode-agent-skills-claude-code/>) used
  `xcrun agent plugin path --plugin-format claude` with **Xcode 27**. Its output path
  contains `27A266a`, most likely the Xcode build. Load the result in Claude Code via
  `CLAUDE_CODE_PLUGIN_DIRS`, or install Apple's `xcode` plugin from the official
  marketplace; skills appear with the `xcode-integration:` prefix.
- MCP-only route on any Xcode with agent support (separate page, "Giving external agents
  access to Xcode"): `claude mcp add --transport stdio xcode -- xcrun mcpbridge`.

## Why it matters

It answers when the Claude Code `xcode` plugin works: it needs Xcode 27, which has the
`xcrun agent` command; Xcode 26.x does not. For older Xcode, use the `mcpbridge` MCP
route instead.
