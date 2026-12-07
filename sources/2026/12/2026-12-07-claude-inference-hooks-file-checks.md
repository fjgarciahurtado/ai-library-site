---
title: "Claude inference hooks: file checks (beta)"
url: https://platform.claude.com/docs/en/manage-claude/inference-hooks-file-checks
archived:
type: docs
author: Anthropic
date_published: 2026-12-04
date_added: 2026-12-07
tags: [anthropic, security]
topics: [practices/security, models/claude]
---

## Summary

On 2026-12-04 Anthropic put file checks for inference hooks into beta for Claude
Enterprise. When a member attaches a file on claude.ai, the organization's own security
server receives the file's metadata (and optionally the whole file) and can allow or
deny it before it is stored or reaches Claude.

## Key points

- **What is sent:** a "file frame" with file metadata, Microsoft Purview (MIP)
  sensitivity labels read from Word, Excel, PowerPoint, and PDF files, the member's ID,
  and, when available, email, app, and conversation ID. The file itself is sent only if
  **Send file content** is on (the server must then accept bodies up to 64 MiB).
- **Verdicts:** `allow` or `deny`; on deny the file is not stored and the member sees
  the reason plus an optional message of up to 500 characters.
- **Enable:** Organization settings > Data and privacy > Inference hooks (needs
  `organization:manage`, that is Owner or Primary owner), then turn on **Check files**
  and set **Largest file size (MB)** (1 to 30, default 30) and **File verdict timeout
  (ms)** (up to 10,000, default 10,000). Start in shadow mode, then enforce verdicts.
- **Covered:** files attached in chats and projects, connector files stored as files,
  and project documents saved by members or by Claude Code or Cowork while signed in.
- **Not covered:** Claude Code and Cowork sessions themselves, cloud sessions, the Files
  API, Claude in Chrome, Google Drive-synced text, and plain text or code files whose
  text is sent with the message. Not available on HIPAA-ready Enterprise plans. No price
  is stated.

## Why it matters

Inference hooks previously saw only prompts and tool calls; file checks cover sensitive
documents uploaded to claude.ai and can reuse existing Purview labels.
