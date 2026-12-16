---
title: "Visual Studio Code 1.151 release notes"
url: https://code.visualstudio.com/updates/v1_151
archived:
type: release
author: Microsoft
date_published: 2026-12-15
date_added: 2026-12-16
tags: [ide, coding-agents, tool-use, other-provider]
topics: [tooling/coding-agents, agents/tool-use]
---

## Summary

VS Code 1.151 (2026-12-15) makes GitHub environments generally available, so you can pick
up an agent session from another device. It previews automations that run with no client
connected, and programmatic tool calling for Copilot. Image generation in Copilot is now
generally available.

## Key points

- **GitHub environments (GA):** share your dev machine so agent sessions continue from
  another device. The host must stay online. Automations on them are in preview
  (`chat.automations.githubEnvironments.enabled`, off by default).
- **Background automations (preview):** scheduled automations run with no client
  connected when `chat.automations.runInBackground` is on. This starts `code agent host`.
- **Programmatic tool calling (preview):** `chat.copilot.programmaticToolCalling.enabled`
  gives Copilot a `run_program` tool that runs JavaScript to chain tool calls in code.
- **Experimental:** Apple `container` for Dev Containers on Apple silicon with macOS 26+
  (`chat.agentHost.devContainer.appleContainer.enabled`, then "Agents: Install Apple
  Container"; no Docker Compose). Custom agent handoffs in the Agent Host
  (`chat.agentHost.handoffs.enabled`).
- **Image generation (GA):** set `chat.copilot.imageGeneration.model` to `off` to turn it
  off.
- **Deprecations:** macOS Ventura and Sonoma and 32-bit ARM Linux are no longer supported
  after 1.150. The Local harness will be removed in February 2027.

## Why it matters

Programmatic tool calling in Copilot puts the code-mode pattern into an editor most
developers already use. Background automations make VS Code usable as a scheduled agent
runner.
