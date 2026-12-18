---
title: "List GitHub Code Quality findings with the GitHub MCP server"
url: https://blog.github.com/changelog/2026-12-17-list-github-code-quality-findings-with-the-github-mcp-server/
archived:
type: release
author: GitHub
date_published: 2026-12-17
date_added: 2026-12-18
tags: [mcp, coding-agents, other-provider]
topics: [tooling/mcp]
---

## Summary

The GitHub MCP server gains a `list_code_quality_findings` tool, so an agent can list a
repository's GitHub Code Quality findings and then fetch details with the existing
`get_code_quality_finding` tool.

## Key points

- **Tool:** `list_code_quality_findings` lists open or dismissed findings, sorted newest
  or oldest first, with paging.
- **How to enable:** turn on the `code_quality` toolset in your GitHub MCP server
  configuration. The repo needs GitHub Code Quality enabled and you need access to its
  findings.
- **Plans (2026-12-17):** GitHub Team and Enterprise Cloud; not Enterprise Server.
- **Good for:** asking a coding agent to work through open quality findings ("fix the
  five newest findings") without copying them from the web UI.

## Why it matters

A small but practical addition: code-quality backlogs become something an agent can read
and act on directly.
