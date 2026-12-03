---
title: "Microsoft Agent Framework (Python) 1.26.0"
url: https://github.com/microsoft/agent-framework/releases/tag/python-1.26.0
archived:
type: release
author: Microsoft
date_published: 2026-11-13
date_added: 2026-12-03
tags: [frameworks, agents, memory, security]
topics: [frameworks/landscape]
---

## Summary

Python 1.26.0 of Microsoft Agent Framework (2026-11-13) adds options to the harness agent
and the GitHub Copilot integration and puts a time limit on Hyperlight sandboxes. It also
deprecates the experimental memory store in favour of a file-based provider. The repo
resolves at its usual address again (checked 2026-12-03), so the 404s seen in late
November were temporary.

## Key points

- Upgrade with `pip install -U agent-framework==1.26.0`.
- `create_harness_agent(loop_return_final_only=True)` returns only the final loop
  response to non-streaming callers.
- Experimental `SecureAgentConfig.message_labeler` lets the app classify messages from
  context providers.
- The GitHub Copilot integration's `response_format` accepts Pydantic models and JSON
  Schema.
- **Breaking:**
  - The GitHub Copilot integration needs Copilot CLI 1.0.85 or later; startup fails
    otherwise.
  - Hyperlight code execution now stops after 30 seconds by default and on cancellation;
    raise `execution_timeout_seconds` on `HyperlightCodeActProvider` or
    `HyperlightExecuteCodeTool` for longer jobs.
- **Deprecated:** experimental `MemoryContextProvider`, `MemoryFileStore`, `MemoryStore`,
  and related types will be removed after 2026-12-31. Move to `FileMemoryProvider` with
  an `AgentFileStore` such as `FileSystemAgentFileStore`. This is not a drop-in
  replacement and existing files are not migrated.

## Why it matters

Anyone using the experimental memory classes has until the end of December 2026 to
migrate. The default 30-second sandbox limit can break long code-execution tasks after
upgrading.
