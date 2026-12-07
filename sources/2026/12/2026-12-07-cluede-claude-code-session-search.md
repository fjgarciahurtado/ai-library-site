---
title: "cluede: lossless, searchable memory for Claude Code"
url: https://github.com/dwisiswant0/cluede
archived:
type: repo
author: dwisiswant0
date_published: 2026-12-04
date_added: 2026-12-07
tags: [memory, mcp, plugins, coding-agents, open-source]
topics: [agents/memory, tooling/coding-agents]
---

## Summary

cluede archives every Claude Code transcript under `~/.claude/projects` into a
compressed archive (checked with SHA-256) and builds a redacted SQLite FTS5 index that
Claude Code can search through four MCP tools. It addresses two gaps: Claude Code
deletes transcripts after 30 days by default, and it cannot search old sessions. A young
project (6 commits, about 30 stars, no tagged releases when read on 2026-12-07);
`date_published` is approximate (listed as new this week in GitHub trends). Apache-2.0,
macOS and Linux only.

## Key points

- **Install:** `curl -fsSL https://github.com/dwisiswant0/cluede/releases/latest/download/install.sh | sh`
  (checks SHA-256, installs to `~/.local/bin`) or
  `go install go.dw1.io/cluede/cmd/cluede@latest`. Build the index with `cluede sync`.
- **Enable in Claude Code:** `/plugin marketplace add dwisiswant0/cluede`, then
  `/plugin install cluede@cluede`. The plugin adds the MCP tools `sessions_list`,
  `sessions_search`, `sessions_read`, and `sessions_query` (read-only SQL), plus a
  compaction hook. Subagent transcripts and large tool outputs are indexed too.
- **Keep history longer:** the README recommends `"cleanupPeriodDays": 365` in
  `~/.claude/settings.json` so Claude Code stops deleting transcripts after 30 days.
- **Good for:** "how did we fix X last month?", and finding earlier commands, decisions,
  and tool output across projects.
- **Cautions:** the archive is verbatim, secrets included; redaction in the index is best
  effort. Old transcripts can carry prompt injection back into a session. It depends on
  Claude Code's internal transcript format, which changes between releases. Storage is
  large (the author reports about 0.5 GiB of archive and 0.5 GiB of index for a month).
  `cluede purge` deletes (asks for confirmation unless `--yes`). The headline results
  come from the author's own small evaluation.

## Why it matters

Recalling past sessions is a common need with coding agents. cluede keeps everything
locally and exposes search as MCP tools, instead of summarising sessions into a memory
store as claude-mem does.
