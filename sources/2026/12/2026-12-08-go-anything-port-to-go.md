---
title: "go-anything: port an app to Go, checked against the original"
url: https://github.com/boracomet/go-anything
archived:
type: repo
author: boracomet
date_published: 2026-12-07
date_added: 2026-12-08
tags: [coding-agents, mcp, skills, cli, open-source]
topics: [tooling/coding-agents]
---

## Summary

A CLI plus agent integration that rewrites an application in Go piece by piece. It
records the original program's real outputs, and a "gate" must pass before each ported
piece is accepted. Supports TypeScript/JavaScript, Python, Rust, Ruby, Java, C, PHP, C#,
Kotlin, PowerShell, and Swift, with dedicated flows for Laravel and Spring apps. MIT
licence; credits rust-anything as its basis. Active (about 590 commits, latest
2026-12-07) but self-described as "being built": "No language is verified yet".

## Key points

- **Install:** `go install github.com/boracomet/go-anything/cmd/go-anything@latest`
  (Go 1.25+ and a C compiler) or a prebuilt binary from the releases page. Then
  `go-anything setup` registers it with Claude Code, Codex, Cursor, Gemini CLI, and
  OpenCode, and `go-anything doctor` checks the install. Other MCP clients can use
  `go-anything mcp`.
- **Workflow:** `record` captures behaviour of the original, the agent ports a piece,
  the gate compares outputs, and `enable` switches the original to call the port (one
  removable block in the original's files).
- **Safety:** recording runs the original's real code. Work on a copy, point it at a
  test database, and use `record --sandbox` (no network, read-only repo, CPU limit via
  sandbox-exec on macOS or bubblewrap on Linux). Outgoing calls are not blocked by
  default; `app record --effects` points apps at local stand-ins.
- **Good for:** incremental, test-backed migrations of a service or CLI to Go, rather
  than a one-shot rewrite.

## Why it matters

Same "record, port, gate" pattern as [fast-anything](../11/2026-11-23-fast-anything-port-hot-paths.md),
applied to whole-app migration: behaviour captured from the real program is a stronger
check on agent-written ports than tests the agent writes itself.
