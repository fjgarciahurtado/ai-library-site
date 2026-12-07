---
title: "MCP reference servers v2.7.0: 32 security fixes"
url: https://github.com/modelcontextprotocol/servers/releases/tag/v2.7.0
archived:
type: release
author: Model Context Protocol
date_published: 2026-12-05
date_added: 2026-12-07
tags: [mcp, security, open-source]
topics: [tooling/mcp, practices/security]
---

## Summary

Release v2.7.0 of the MCP reference servers (2026-12-05) fixes 32 security advisories
(5 critical, 11 high, 9 medium, 7 low), 20 of them in `mcp-server-git`. The release
notes say earlier versions remain affected and list the fixed versions; they give no
install commands.

## Key points

- **Fixed versions:** `mcp-server-git`, `mcp-server-fetch`, and `mcp-server-time`
  2026.12.5 (PyPI); `@modelcontextprotocol/server-filesystem` 2.4.2, `server-memory`
  2.2.3, `server-everything` 2.4.1, `server-sequential-thinking` 2.2.1 (npm).
- **mcp-server-git (5 critical):** a malicious repository could still make tools run
  programs it names, for example `gpg.program` through `git_merge` and `git_branch`,
  submodule filter drivers through `git_add`, and filters reached through
  `core.worktree` or a hidden `.git`. High-severity fixes cover reads and writes outside
  `--repository` through symlinks, hard links, and fake git directories, and
  config-based hooks (Git 2.54+) running on `git_status`.
- **server-filesystem:** `--read-only-dir` could be bypassed on case-insensitive Linux
  mounts (High) and through `move_file` with symlinks (Medium).
- **mcp-server-fetch:** small crafted pages or robots.txt files could exhaust memory or
  hang the server (Medium and Low).
- **Behaviour change:** `server-memory` 2.2.3 returns an error from `read_graph`,
  `search_nodes`, and `open_nodes` when the directory of `MEMORY_FILE_PATH` does not
  exist, instead of an empty graph.
- **Upgrade:** pin the versions above, for example `uvx mcp-server-git==2026.12.5` and
  `npx -y @modelcontextprotocol/server-filesystem@2.4.2`. Docker images now stop cleanly
  on `docker stop`.

## Why it matters

This is the third security batch for the reference servers in under four weeks. With
older versions, pointing the git server at an untrusted repository can still mean
running that repository's code. Anyone using these servers should update and pin.
