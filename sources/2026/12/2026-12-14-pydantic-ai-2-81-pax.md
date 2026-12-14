---
title: "Pydantic AI v2.81.0: Pax replaces clai, AgentCore sandbox"
url: https://github.com/pydantic/pydantic-ai/releases/tag/v2.81.0
archived:
type: release
author: Pydantic
date_published: 2026-12-11
date_added: 2026-12-14
tags: [frameworks, cli, coding-agents, open-source]
topics: [frameworks/landscape]
---

## Summary

Pydantic AI 2.81.0 (2026-12-11) is a large release, with about 60 features. The main
change is that `clai` is deprecated in favour of Pax, the framework's own terminal agent
app (`pydantic-ai-pax`). Pax gains built-in browser and code-review tools, plugin loading
over ACP, and more providers. On the framework side, there is a sandbox backed by Amazon
Bedrock AgentCore and full-text search over stored run history. The release page was
only partly read, so the end of the feature list is less certain.

## Key points

- **Pax:** the built-in `browser` tool (Playwright) and `macroscope` code review (`/review`)
  are both off by default. Per-prompt `$MODEL` and `+EFFORT` overrides choose the model
  and effort for one prompt. `pax acp` loads user plugins (`--stock` to skip them).
  `pax --agent` accepts a factory that returns `(agent, deps)`. Pax adds compact
  transcripts and terminal notifications (OSC 9), plus the new providers `orcarouter`,
  `refuseless`, `synthetic`, and `deepinfra`.
- **Renames:** `/sandbox` is now `/workspace`, and the web `/workspace DIR` is now
  `/cd DIR`. Outside `/permissions full`, Pax asks before the agent changes its own
  settings (`protected_paths`).
- **Framework:** `BedrockAgentCoreSandbox` adds a workspace on AgentCore Code Interpreter.
  Also new: `ModalSandbox(allow_internet_access=)`, a `working_dir=` option on
  `FileSystem`, `Shell`, and `Coder`, a `workspace.untrusted_paths` config key, and
  `SqliteIndexedHistorySource` (FTS5 search over step history).
- **Observability and approvals:** `RunContext.instrumentation`, `RunContext.durability`,
  `ToolReturnPart.answered_by`, and events for waits on deferred tool calls.
- **Compatibility:** supports `google-genai` 3 and requires `genai-prices` 0.3.0. Function
  tools on models whose profile has `supports_tools` off now raise
  `ModelFeatureUnsupportedError`.
- Upgrade: `pip install -U pydantic-ai` (or `pydantic-ai-pax` for the app).

## Why it matters

Pydantic AI now ships its own coding-agent terminal app, in the same space as Claude Code
and Codex CLI. Unlike those, it can run any model the framework supports. The AgentCore
sandbox adds another managed place to run untrusted agent code.
