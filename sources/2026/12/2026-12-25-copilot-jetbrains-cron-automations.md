---
title: "Automations cron trigger and more in Copilot for JetBrains"
url: https://blog.github.com/changelog/2026-12-24-automations-cron-trigger-and-more-in-copilot-for-jetbrains/
archived:
type: release
author: GitHub
date_published: 2026-12-24
date_added: 2026-12-25
tags: [coding-agents, ide, mcp]
topics: [tooling/coding-agents]
---

## Summary

GitHub's changelog entry for the December 2026 update of the GitHub Copilot plugin for
JetBrains IDEs. It adds cron schedules for Copilot Automations (preview), moving an
inline chat into the main chat, starting remote sessions from either side, answers to
MCP elicitation requests, and per-host proxy exclusions. Assisted approvals for agent
sessions are now generally available.

## Key points

- **How to get it:** update the GitHub Copilot plugin from the JetBrains Marketplace.
  The entry names no plan limits. Only the cron trigger is marked as a preview.
- **Cron trigger for Automations (preview):** schedule a Copilot task at set times, for
  example a nightly dependency check. You can stop an active run from its run details.
- **Continue in Chat:** moves an inline chat, including its unaccepted changes, into
  Copilot Chat. The inline session stays in chat history.
- **Remote sessions from either side:** start a chat in a connected remote environment
  if the host allows it. With remote access on, other Copilot clients can start sessions
  on your machine. The "Allow creating new sessions" setting is **on by default**, so
  turn it off if you don't want that.
- **Reviewing tool requests:** when the agent asks to run a tool, you can choose
  **Comment** (decline and say why) or **Copy Command** (run it yourself).
- **MCP elicitation:** when an MCP server asks for input during a tool call, you answer
  in a chat form or through a browser link. You can also decline or cancel.
- **Proxy exclusions:** Settings > GitHub Copilot > Network > "No proxy for" lists hosts
  to reach directly, such as internal MCP servers.
- **Smaller changes:** "Autopilot" appears in the agent mode picker. "Try again"
  reconnects a remote environment. Tools > GitHub Copilot > "Load Copilot Sessions"
  restores missing sessions. Turning on the sandbox in enterprise managed settings
  disables the local harness.

## Why it matters

Scheduled agent runs and remote sessions now work in JetBrains IDEs as well as VS Code
and the Copilot app. Because remote session creation is on by default, review it
before you turn on remote access.
