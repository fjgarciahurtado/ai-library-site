---
title: "Connect Azure DevOps, Trello, Cypress, and more to Copilot"
url: https://blog.github.com/changelog/2026-12-03-connect-azure-devops-trello-cypress-and-more-to-copilot/
archived:
type: release
author: GitHub
date_published: 2026-12-03
date_added: 2026-12-04
tags: [mcp, coding-agents, ide]
topics: [tooling/mcp, tooling/coding-agents]
---

## Summary

GitHub added 17 GitHub-verified MCP connectors to Copilot on 2026-12-03, in public
preview for all Copilot plans. They join the 30+ existing connectors (Slack, Figma,
Sentry and others) and can be connected from the Copilot app, Copilot CLI, VS Code, or
github.com.

## Key points

- **New connectors:** Algolia, Attio, Azure DevOps, BrowserStack, ClickHouse, Cypress,
  Evernote, Fathom, Fireflies, Granola, Klaviyo, Plaid, PlanetScale, Sanity, Semgrep,
  Todoist, and Trello.
- **How to connect:**
  - Copilot CLI: run `/mcp`, open the Connectors tab, and select Connect.
  - VS Code: Agents window > Customizations, then connect the service.
  - Copilot app: Customize > Connect; on github.com, the Copilot customization page.
- **Requirements:** on Business and Enterprise an admin must enable the "Editor preview
  features" policy, and add the new connectors if the enterprise MCP allowlist names
  connectors one by one. Azure DevOps needs a Microsoft Entra ID account; Cypress Cloud
  needs an admin to turn on its Cloud MCP integration.

## Why it matters

Verified connectors save setting up each MCP server by hand. Semgrep, Azure DevOps,
Cypress, and PlanetScale are directly useful in coding sessions.
