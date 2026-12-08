---
title: "quantum-safe: post-quantum cryptography migration skill"
url: https://github.com/DrCintas/quantum-safe
archived:
type: repo
author: DrCintas
date_published: 2026-12-05
date_added: 2026-12-08
tags: [skills, plugins, coding-agents, security, open-source]
topics: [tooling/skills, practices/security]
---

## Summary

An Agent Skill (also packaged as a Claude Code plugin) that inventories a codebase for
classical or weak cryptography and migrates it to hybrid post-quantum schemes (ML-KEM,
ML-DSA, SLH-DSA), then verifies the result with tests and TLS checks and writes a
`QUANTUM_SAFE.md` report. MIT licence. The repo is three days old (first commit
2026-12-05, five commits, one external PR) with about 240 stars, so treat it as early.

## Key points

- **Install in Claude Code:** `/plugin marketplace add DrCintas/quantum-safe`, then
  `/plugin install quantum-safe@quantum-safe`. Or copy `skills/quantum-safe` into
  `~/.claude/skills/` (or a project's `.claude/skills/`). Works in any agent that loads
  `SKILL.md`; for Claude apps, zip the folder and upload it under Settings → Capabilities
  → Skills.
- **Use without an agent:** `python3 skills/quantum-safe/scripts/pqc_scan.py <repo>`
  lists RSA, ECDH, ECDSA, legacy ciphers (now including ECB/CBC) and TLS/SSH settings
  without changing files; `scripts/check_tls.sh <host>` checks a live endpoint.
- **What it is good for:** a first inventory of where a codebase depends on
  quantum-vulnerable crypto, and a guided, test-checked migration plan.
- **Caveats:** the skill edits code, so review diffs before committing; the TLS script
  connects to whatever host you name. Its README says it never pushes, deploys, or
  touches live keys. Its regulatory claims dated December 2026 were not checked.

## Why it matters

Arrived days after Anthropic and OpenAI urged faster post-quantum migration. The
read-only scanner is a low-risk way to size the work before letting an agent change
anything.
