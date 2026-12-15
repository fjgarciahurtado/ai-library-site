---
title: "MCP tunnels plugin for Claude Code (claude-plugins-official)"
url: https://github.com/anthropics/claude-plugins-official/tree/main/plugins/mcp-tunnels
archived:
type: repo
author: Anthropic
date_published: 2026-12-14
date_added: 2026-12-15
tags: [anthropic, mcp, plugins, security, deployment]
topics: [tooling/mcp]
---

## Summary

An official Claude Code plugin that sets up an Anthropic MCP tunnel, which lets Claude
(Managed Agents or the Messages API) reach an MCP server on a private network over an
outbound-only connection, with no inbound ports or IP allowlists. On 2026-12-14 the
plugin's README and setup command dropped their "preview" wording; no announcement was
found, so whether MCP tunnels themselves left preview is not confirmed.

## Key points

- **Install:** `/plugin install mcp-tunnels@claude-plugins-official` (inferred from the
  marketplace's standard pattern; the plugin README gives no install line).
- **Use:** `/create-docker-mcp-tunnel [deployment-dir]` (default `~/mcp-tunnel`). It runs
  preflight checks, has you create the tunnel and upload a CA in the Claude Console,
  generates certificates with OpenSSL, scaffolds or wires up an upstream MCP server,
  writes `mcp-proxy.yaml` and `docker-compose.yaml`, starts the stack, and shows how to
  call it.
- **Requirements:** Docker and Docker Compose, OpenSSL 1.1.1+, a Console role that can
  manage MCP tunnels, and outbound access to `api.anthropic.com:443` and the tunnel edge
  on port 7844 (TCP/UDP).
- **Keys:** only `data/ca.crt` should leave the host; never copy `ca.key` or `tls.key`.
- **Scope:** single-host local testing with manual credentials. Hardened, Kubernetes
  (Helm), and Workload Identity Federation setups are in the official guides.
- **Good for:** connecting Claude to an internal database or service MCP server without
  exposing it to the internet.

## Why it matters

It turns a multi-step network and certificate setup into one guided command, so trying
private MCP servers with Claude's cloud features takes minutes rather than an afternoon.
