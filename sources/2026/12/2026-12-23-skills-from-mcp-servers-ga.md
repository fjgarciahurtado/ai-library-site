---
title: "Skills from MCP servers are now generally available"
url: https://claude.com/changelog/skills-from-mcp-servers-are-generally-available
archived:
type: release
author: Anthropic
date_published: 2026-12-18
date_added: 2026-12-23
tags: [anthropic, mcp, skills, coding-agents]
topics: [tooling/mcp, tooling/skills, tooling/coding-agents]
---

## Summary

Skills delivered by MCP servers ("Skills over MCP", in beta since Claude Code 2.1.332)
became generally available on 2026-12-18. An MCP server can ship skills (task
instructions) alongside its tools, and Claude Code loads them when the server is
connected. The feature is on for Pro, Max, and Ultra; Team and Enterprise get it on by
default from 2027-01-21 unless admins opt out. The details below combine the changelog
with the Claude Code MCP docs, read on 2026-12-23 partly through a summary.

## Key points

- **Enable:** nothing to do on Pro, Max, and Ultra; connect an MCP server that provides
  skills. Needs Claude Code 2.1.331 or later, and 2.1.347 or later for skills from
  claude.ai connectors.
- **Use:** skills are named `<server>:<skill>` (for example `docs:pdf`). Ask Claude, or
  type `/docs:pdf report.pdf`. Type `/` or run `/skills` to list them. Connector and
  plugin servers add a prefix, such as `claude_ai_Docs:pdf` or `plugin_my-plugin_docs:pdf`.
- **Team and Enterprise:** off by default today. On **2027-01-21** it turns on by default
  for members who sign in with `/login`. To keep it off, change two settings before then:
  `Skills over MCP` (Organization settings > Connectors, Owner only; choose "Keep
  disabled") for connector skills, and `disableDirectMcpSkills: true` in managed settings
  for other servers, including plugin servers. The organisation's "Plugins and skills"
  setting must also be on for skills to load.
- **Context cost:** each loaded skill takes up context; `/skill-doctor` (available since
  September 2026) lists unused skills and what each costs.

## Why it matters

Server authors can now bundle "how to use these tools well" with the tools themselves,
so a connected server arrives with its own playbook. Admins have a dated decision to make
before 2027-01-21.
