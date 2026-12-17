---
title: "MCP Apps in the GitHub Copilot app (public preview)"
url: https://blog.github.com/changelog/2026-12-16-mcp-apps-in-ghcp-app-public-preview/
archived:
type: release
author: GitHub
date_published: 2026-12-16
date_added: 2026-12-17
tags: [mcp, coding-agents, plugins]
topics: [tooling/mcp, tooling/coding-agents]
---

## Summary

On 2026-12-16 GitHub added MCP Apps support to the GitHub Copilot app as a public preview.
When a tool on a connected MCP server returns an MCP App (an interactive UI), Copilot
shows it inline in the chat or in the session side panel. This means the Copilot app
now renders the same MCP App interfaces that other MCP clients already show.

## Key points

- **How to try it:** connect an MCP server that ships an MCP App to the Copilot app (see
  GitHub's "Using MCP Apps" docs under customising the Copilot app). Nothing else needs
  turning on while the feature is in preview.
- The app can be used inline in the conversation or opened in the side panel next to
  the session.
- **Good for:** servers whose results are easier to work with as UI than as text, such
  as dashboards, forms, charts, or pickers.

## Why it matters

Another major client supports MCP Apps, so a server author can build one interactive UI
and expect it to work in Claude, VS Code, and now the Copilot app.
