---
title: "MCP reference servers v2.10.0: git token leak fix, filesystem limits"
url: https://github.com/modelcontextprotocol/servers/releases/tag/v2.10.0
archived:
type: release
author: Model Context Protocol
date_published: 2026-12-25
date_added: 2026-12-28
tags: [mcp, security, open-source]
topics: [tooling/mcp, practices/security]
---

## Summary

Release v2.10.0 of the official MCP reference servers (tagged late on 2026-12-25) fixes
a credential leak in `mcp-server-git` and hardens the filesystem and git servers. It
also raises the Python floor to 3.11 for the git and time servers, so older Pythons
silently keep the vulnerable versions.

## Key points

- **Security fix (GHSA-wmqp-mjqx-wrvr):** `mcp-server-git` up to 2026.12.18 could pass a
  token embedded in a remote URL to the model through error messages. 2026.12.25 redacts
  these errors; some errors now omit Git's reason when the URL has a query or fragment.
- **Upgrade:** run the servers with `uvx mcp-server-git` (picks the latest) or
  `pip install -U mcp-server-git`. On Python 3.10, pip keeps installing the old,
  unfixed version (MCP Python SDK 2.4 dropped 3.10), so upgrade Python or use `uvx`.
- **server-filesystem 2.6.0:** whole-file text reads capped at 4 MiB; new
  `--compact-tree` flag for smaller `directory_tree` JSON; `move_file` refuses a symlink
  source; `edit_file` refuses an empty `oldText` and handles mixed tabs and spaces;
  works under Node's permission model.
- **mcp-server-git:** `git_checkout` never treats the name as a path, `git_reset` ends
  an in-progress merge, cherry-pick or revert, `git_create_branch` rejects invalid names.
- **server-everything 2.5.1:** binds a 2025-era HTTP session to the principal that
  created it; TypeScript SDK 2.6.0. fetch and time servers move to Python SDK 2.4.1.
- Unchanged: server-memory 2.2.4, server-sequential-thinking 2.2.2.

## Why it matters

The git server is one of the most widely copied MCP servers. The fix shows a common
agent-specific leak: secrets in error text end up in the model's context and logs.
Anyone using a private remote with a token in the URL should upgrade.
