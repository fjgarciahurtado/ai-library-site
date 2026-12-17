---
title: "localdive: local voice-driven computer use with an MCP server"
url: https://github.com/EschatiaLabs/localdive
archived:
type: repo
author: EschatiaLabs
date_published: 2026-12-15
date_added: 2026-12-17
tags: [computer-use, mcp, open-source, cli]
topics: [agents/tool-use]
---

## Summary

localdive is an Apache-2.0 open-source take on OpenAI's Skydive (see
[Skydive](2026-12-15-openai-skydive-mac-computer-use.md)): an assistant you drive by voice
or text that clicks, types, and opens apps on macOS, Windows, and Linux. It can run on
local models through Ollama and also exposes an MCP server. It appeared in the GitHub
trends report as new this week (about 330 stars in 2 days; `date_published` is
approximate).

## Key points

- **Install:** `npx localdive`, `npm install -g localdive`, or
  `brew install eschatialabs/tap/localdive`. Then run `localdive setup`, `localdive up`,
  and a command such as `localdive do "Open github.com in my browser"`.
- **As an MCP server:** `uvx --from "localdive @ git+https://github.com/EschatiaLabs/localdive" localdive mcp`,
  which lets a coding agent drive the desktop.
- **Good for:** desktop automation with models kept on your machine, and trying
  computer use without a ChatGPT plan or a Mac.
- About 120 commits with CI and packaging. The README is promotional (comparisons,
  sponsorship requests), and the tool controls the mouse and keyboard, so read its
  safety notes first.

## Why it matters

Open, local alternatives to Skydive-style computer use appeared within days of OpenAI's
announcement, which shows how quickly the pattern spreads.
