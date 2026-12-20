---
title: "MCP tunnels (Claude Platform docs)"
url: https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/overview
archived:
type: docs
author: Anthropic
date_published:
date_added: 2026-12-16
tags: [anthropic, mcp, security, deployment]
topics: [tooling/mcp]
---

## Summary

Anthropic's documentation page for MCP tunnels, read on 2026-12-16. MCP tunnels let the
Messages API and Managed Agents reach an MCP server on a private network through an
outbound-only connection. The page says they are in research preview with no uptime or
continuity commitment, and gives no GA date.

## Key points

- **Status (read 2026-12-16):** "MCP tunnels are in research preview." They are offered
  as-is, with no uptime, support, or continuity commitment, and Anthropic may change or
  end them at any time. The transport runs over Cloudflare, which makes no availability
  commitment either.
- **Where:** Messages API and Managed Agents, on the Claude API platform only. Tunnels
  created in the Console are not available as connectors in claude.ai.
- **Not eligible for** zero data retention or HIPAA.
- **Headers:** `mcp-client-2026-09-15` (or `mcp-client-2025-11-20`) for the Messages
  API. The Tunnels API uses `mcp-tunnels-2026-06-22`.
- **Access:** by request through a form at `claude.com/form/mcp-tunnels`.
- **Setup:** the official `mcp-tunnels` Claude Code plugin's `/create-docker-mcp-tunnel`
  command builds the Docker Compose stack (mcp-proxy plus cloudflared). It needs Docker,
  OpenSSL 1.1.1+, and a Console role that can manage tunnels. The plugin README points
  to this page for status.

## Why it matters

The plugin README dropped its "preview" wording on 2026-12-14, but the docs make clear
the feature is still a research preview. Do not depend on it for production workloads
that need uptime guarantees or ZDR.
