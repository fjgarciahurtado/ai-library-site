---
title: "MCP reference servers v2.8.0: git server trusts repositories, fetch concurrency cap"
url: https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0
archived:
type: release
author: Model Context Protocol
date_published: 2026-12-11
date_added: 2026-12-14
tags: [mcp, security, open-source]
topics: [tooling/mcp, practices/security]
---

## Summary

Release v2.8.0 of the official MCP reference servers (2026-12-11) publishes new versions
of the filesystem, fetch, and git servers. The most important change goes against the
direction of v2.6 and v2.7: `mcp-server-git` drops its hardening against hostile
repositories and now treats the repository as trusted, the way Git itself does. The
fetch server gets a concurrency cap and a per-page deadline. The other changes are
security fixes.

## Key points

- **Versions:** `@modelcontextprotocol/server-filesystem` 2.4.3 (npm),
  `mcp-server-fetch` 2026.12.11 and `mcp-server-git` 2026.12.11 (PyPI). The
  everything, memory, sequential-thinking, and time servers are unchanged.
- **Git server security model (breaking in practice):** the hardening against
  program execution, the refusals to write config, and the confinement to repository
  content are all removed, as is the minimum Git version. Argument-level protections
  remain. Git LFS checkouts and partial clones now work. `git_merge` and `git_checkout`
  are now marked `destructiveHint: true`. The release notes say to read the README
  "Security model" section before upgrading. **Only point it at repositories you
  trust.**
- **Fetch server:** at most 4 pages are simplified at once across all clients. Change
  this with `--max-concurrent-extractions` or `FETCH_MAX_CONCURRENT_EXTRACTIONS` (1–64).
  Requests over the cap wait or return a "busy" error. Each page now has a single
  60-second deadline, and the memory limit on the child process now applies on macOS
  and Windows as well. It also fixes advisory GHSA-hv7x-73r7-c6pf.
- **Upgrade trap (npm):** the TypeScript servers moved to semver at 1.0.0, so npm ranks
  2.4.3 below the old date-based versions. Install the version explicitly:
  `npm install @modelcontextprotocol/server-filesystem@2.4.3`.
- The repo no longer runs the MCP conformance suite in CI. The TypeScript SDK is now
  2.5.0.

## Why it matters

Anyone who uses the reference git server on code they did not write (cloned PRs,
third-party repositories) loses protections that v2.6 and v2.7 added. Either restrict it
to trusted repositories or sandbox it. The npm versioning trap means a plain upgrade can
leave you on an old filesystem server without any warning.
