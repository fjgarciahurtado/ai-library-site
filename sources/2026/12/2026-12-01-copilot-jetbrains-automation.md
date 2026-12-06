---
title: "Automation and more in GitHub Copilot for JetBrains"
url: https://blog.github.com/changelog/2026-11-30-automation-and-more-in-github-copilot-for-jetbrains/
archived:
type: release
author: GitHub
date_published: 2026-11-30
date_added: 2026-12-01
tags: [coding-agents, ide, mcp, skills]
topics: [tooling/coding-agents, tooling/mcp]
---

## Summary

GitHub's 2026-11-30 update to Copilot for JetBrains IDEs adds scheduled automations
(preview). It also lets you pick more models and set thinking effort, and lets you
continue sessions started in the Copilot app. The built-in JetBrains MCP server
integration is now generally available.

## Key points

- **Automation (preview):** create a task in Copilot for JetBrains and have the agent run
  it on a schedule.
- **Models:** the Copilot agent can use Microsoft Foundry and Azure OpenAI models, with a
  selectable thinking effort. A custom agent uses the first available model from its
  list of preferred models.
- **Sessions:** a session started in the Copilot app can be continued in IntelliJ IDEA.
- **MCP:** the integration with JetBrains' built-in MCP server is GA for JetBrains IDEs
  2026.1 and later, so the agent can use the IDE's own tools. No extra server install is
  needed.
- **UI:** settings now have their own pages, the `#` picker filters as you type, and
  commands and skills have distinct icons in slash suggestions.
- **Deprecated:** JetBrains IDEs 2025.2 are no longer supported.

## Why it matters

Scheduled agent tasks are now in the JetBrains IDEs too, not only in CLI agents and
cloud agents. The GA MCP integration lets Copilot use IDE features such as inspections
and refactorings directly.
