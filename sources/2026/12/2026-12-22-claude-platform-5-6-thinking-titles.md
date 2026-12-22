---
title: "Claude Platform release notes: Opus and Sonnet 5.6, thinking titles beta, schema_enforcement_failed (2026-12-21)"
url: https://platform.claude.com/docs/en/release-notes/overview#december-21-2026
archived:
type: release
author: Anthropic
date_published: 2026-12-21
date_added: 2026-12-22
tags: [anthropic, sdk, reasoning, structured-output, tool-use]
topics: [models/claude, agents/tool-use]
---

## Summary

The 2026-12-21 entry of the Claude Platform release notes covers the API side of the
Opus 5.6 and Sonnet 5.6 launch: migration warnings, a new stop reason for structured
outputs, a thinking-titles beta, fast mode for Opus 5.6 on Google Cloud, and Claude
Academy data in the Admin API.

## Key points

- **New stop reason:** on models later than Claude 5.5, structured outputs or strict
  tool calls can end with `stop_reason: "schema_enforcement_failed"`, meaning the output
  never matched the schema. Handle it and update the SDK before switching models (guide:
  <https://platform.claude.com/docs/en/build-with-claude/structured-outputs/later-models>).
- **Thinking titles (beta, Claude 4 and later):** short status lines instead of the
  thinking summary. Set `thinking.display: "titles"` on a streaming request with the
  beta header `thinking-display-titles-2026-12-01`.
- **Breaking changes on 5.6:** code that edits the system prompt, tools, or earlier
  messages in a conversation can break; thinking summaries now arrive only after
  reasoning ends, so show a separate progress indicator if you display them live.
  Sonnet 5.6 rejects requests that turn thinking off. Migration checklists:
  [Opus 5.6](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide),
  [Sonnet 5.6](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide).
- **Defaults:** Sonnet 5.6 defaults to effort `medium` (Sonnet 5.5 defaulted to `high`);
  set the level explicitly if you relied on the old default.
- **Data retention:** Opus 5.6 requires 30-day retention unless the organization is
  eligible for zero data retention.
- **Fast mode:** `speed: "fast"` for Opus 5.6 on both Claude Models on Google Cloud
  variants, at prices Google Cloud sets.
- **Claude Academy via Admin API:** Enterprise admins can read course enrolment and
  completion with an Admin API key scoped `read:academy` (not with HIPAA readiness).

## Why it matters

`schema_enforcement_failed` changes the contract of structured outputs: "guaranteed
schema" now has an explicit failure path that callers must handle. Thinking titles
give a cheap way to show progress during long reasoning.
