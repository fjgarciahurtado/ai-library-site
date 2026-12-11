---
title: "Programmatic tool calling in GitHub Copilot (public preview)"
url: https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/
archived:
type: release
author: GitHub
date_published: 2026-12-10
date_added: 2026-12-11
tags: [coding-agents, tool-use, cli, ide]
topics: [tooling/coding-agents, agents/tool-use]
---

## Summary

GitHub Copilot can now let the model write a short JavaScript program that calls
several tools and processes their results, then run it through a `run_program` tool,
instead of making one tool call per model turn. It is a public preview, off by default,
available in Copilot CLI, the Copilot app, VS Code, and the Copilot SDK.

## Key points

- How to turn it on (2026-12-10):
  - Copilot CLI 1.0.123 or newer: `/settings programmaticToolCalling on`, then restart.
  - Copilot app 1.7.0 or newer: Settings → Experimental.
  - VS Code 1.150.0 or newer: setting `chat.copilot.programmaticToolCalling.enabled`.
  - Copilot SDK 2.0.11 or newer: `tools.programmaticToolCalling.enabled: true`.
- Good for multi-step tool work (loops over files, search then filter, aggregating many
  results), where intermediate results no longer have to pass through the model's
  context.
- Same idea as Anthropic's programmatic tool calling and the code-mode proxies on the
  tool-use page; now in GitHub's own agent harness.

## Why it matters

Programmatic tool calling is becoming a standard feature of agent harnesses, not only of
model APIs. Copilot users can try it on long tool chains to save tokens and turns.
