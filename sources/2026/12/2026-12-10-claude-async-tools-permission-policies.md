---
title: "Claude Platform release notes: async tools and custom tool permission policies"
url: https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools
archived:
type: release
author: Anthropic
date_published: 2026-12-09
date_added: 2026-12-10
tags: [anthropic, tool-use, agents, security]
topics: [agents/tool-use, practices/security]
---

## Summary

The Claude Platform release notes for 2026-12-09 add async tools to the Messages API
(and, in beta, to Managed Agents), so a slow tool no longer has to block the turn. Managed
Agents also gain permission policies for custom tools, a pause switch for self-hosted
agents, and an Admin API for the IP allowlist (beta). Facts come from the release notes
overview page; the linked docs pages were not read in full.

## Key points

- **Async tools (Messages API):** answer a slow tool call with a `tool_result` whose
  `status` is `"running"`, and declare the tool Claude uses to wait or check back in
  `tools`. Check `capabilities.async_tools.supported` in the Models API to see which
  models support it.
- **Async tools in Managed Agents (beta):** set `async_tools` to `{"type": "enabled"}`
  when creating a session.
- **Custom tool permission policies (Managed Agents):** `auto` (the server checks each
  call) or `always_ask` (you approve each call); only allowed calls run. Custom tools
  without a policy now show `always_allow` in API responses. Update the `ant` CLI before
  the next `ant apply`.
- **Pause a self-hosted agent:** one request interrupts running sessions and refuses new
  work until unpaused.
- **Admin:** IP allowlist readable and replaceable through the Admin API (beta);
  Compliance API can read connectors (Enterprise, beta); Console API keys, including Admin
  keys, can now only view and test telemetry destinations.

## Why it matters

Long jobs (builds, crawls, human approvals) can now be modelled as tools that report
"still running" instead of holding a request open or being faked with polling prompts.
Permission policies give Managed Agents the same allow / ask split that coding agents
already have.
