---
title: "Claude Platform release notes: workload authorization grants and Centralized Management GA"
url: https://platform.claude.com/docs/en/managed-agents/workload-authorization-grants
archived:
type: release
author: Anthropic
date_published: 2026-12-08
date_added: 2026-12-09
tags: [anthropic, agents, mcp, security]
topics: [tooling/mcp, practices/security]
---

## Summary

The Claude Platform release notes for 2026-12-08 add workload authorization grants
(beta) to Claude Managed Agents, so an agent can call an OAuth-protected MCP server as
itself without a stored secret. They also take Centralized Management out of beta and
widen what one-organization Compliance API keys can read. Facts come from the release
notes (<https://platform.claude.com/docs/en/release-notes/overview>); the URL above is
the feature's docs page.

## Key points

- **Workload authorization grants (beta):** a managed agent authenticates to an
  OAuth-protected MCP server as itself, so there is no client secret or token to store
  and rotate. Access is by request
  (<https://claude.com/form/workload-authorization-grants>); docs at
  <https://platform.claude.com/docs/en/managed-agents/workload-authorization-grants>.
- **Centralized Management GA:** once a parent organization is enrolled and includes a
  Claude Enterprise organization, Admin API keys created at admin.claude.com work across
  all its organizations. Keys created from claude.ai or the Console still cover one
  organization; existing keys keep their access.
- **Compliance Activity Feed:** keys restricted to one organization now also return
  sign-ins, sign-outs, and changes to the parent organization's security settings.
  Keep paging until `has_more` is `false`.

## Why it matters

Long-lived MCP credentials stored inside agents are a main secret-leak risk; workload
identity removes that secret for managed agents. Only the release-note summary was
read, not the beta docs.
