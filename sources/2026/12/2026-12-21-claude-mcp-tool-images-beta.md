---
title: "Claude Platform release notes: MCP tool images beta, TLS P-384, plugin update scanning (2026-12-18)"
url: https://platform.claude.com/docs/en/release-notes/overview#december-18-2026
archived:
type: docs
author: Anthropic
date_published: 2026-12-18
date_added: 2026-12-21
tags: [anthropic, mcp, plugins, security, tool-use, multimodal]
topics: [tooling/mcp, models/claude]
---

## Summary

The Claude Platform release notes for 2026-12-18 have three entries: images returned by
MCP tools now reach Claude through the API's MCP connector (beta), the Claude API,
Console, and claude.ai are moving to P-384 TLS certificates, and organization plugin
updates can wait for their content scan before members receive them.

## Key points

- **MCP tool images (beta):** send the beta header `mcp-client-2026-11-21` when using
  the MCP connector, and Claude receives images that a remote MCP tool returns
  (screenshots, charts, rendered pages). The response includes them in the
  `mcp_tool_result` block. Docs:
  <https://platform.claude.com/docs/en/agents-and-tools/mcp-connector#mcp-tool-images>.
  Good for connector setups where a tool's answer is visual, for example a browser or
  design server.
- **TLS P-384:** certificates for the Claude API, Console, and claude.ai are moving to
  P-384 keys. Most clients need nothing. A client or proxy on TLS 1.2 without P-384
  should enable TLS 1.3 (recommended) or P-384 now; Anthropic says the API will require
  TLS 1.3 in future (no date given). Check certificate pins.
- **Plugin update scanning:** git-synced updates to organization-owned plugins can wait
  for their content scan while members keep the current version. It rolls out
  gradually. Code using the Plugins API should not assume the newest version is the one
  served
  ([docs](https://platform.claude.com/docs/en/manage-claude/plugins-api#versions-and-the-served-version)).

## Why it matters

Until now the MCP connector passed only text from tool results; image results bring it
closer to what local clients such as Claude Code already handle. The TLS change is a
quiet breaking risk for old proxies and pinned clients.
