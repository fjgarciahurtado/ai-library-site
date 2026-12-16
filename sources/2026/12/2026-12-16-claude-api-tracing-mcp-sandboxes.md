---
title: "Claude Platform release notes: API tracing for MCP and more, limited sandboxes (2026-12-15/16)"
url: https://platform.claude.com/docs/en/release-notes/overview#december-15-2026
archived:
type: docs
author: Anthropic
date_published: 2026-12-16
date_added: 2026-12-16
tags: [anthropic, mcp, deployment, security, agents]
topics: [tooling/mcp, practices/security]
---

## Summary

Claude Platform release notes for 2026-12-15 and 2026-12-16 extend API tracing
(OpenTelemetry) to several new places: calls the API makes to your MCP servers, the
OpenAI-compatible endpoint, the advisor tool, and Managed Agents compactions. They also
tighten what Managed Agents sandboxes with `limited` network access may call, and flag
breaking changes in the Terraform provider.

## Key points

- **MCP tracing (2026-12-15):** each request the API sends to your MCP server
  (`initialize`, `tools/list`, `tools/call`) gets an MCP client span. The `traceparent`
  header your server receives points to that span, so you can join server-side traces to
  the Claude request.
- **OpenAI-compatible endpoint:** `POST /v1/chat/completions` gets an
  `anthropic.chat.completions.create` span. Destinations set to Full content also get
  prompts and responses.
- **Claude on Google Cloud (Anthropic managed):** API tracing is available. It needs
  `roles/claude.admin`. Add an OpenTelemetry destination in the Console or via the Admin
  API.
- **Advisor tool (2026-12-16):** advisor calls get an `anthropic.model_request` span with
  the advisor's model and token usage.
- **Compactions (2026-12-16):** in Managed Agents, compaction model and token usage now
  appear on the model-request spans. Queries that read them from the
  `anthropic.compaction` span must change.
- **Limited sandboxes (2026-12-15):** the API rejects more calls from Managed Agents
  sandboxes with `limited` network access, such as calls using another organization's
  API key. The errors roll out in stages.
- **Terraform provider:** breaking change. Some arguments are now objects, and setting
  them as strings stops `terraform plan`.

## Why it matters

Being able to trace MCP calls end to end makes remote MCP servers much easier to debug
and audit. The sandbox change closes a way to use another organization's credentials from
a limited sandbox.
