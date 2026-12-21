---
title: "Pydantic AI v2.83.0: ClaudeAgentModel runs agents through Claude Code"
url: https://github.com/pydantic/pydantic-ai/releases/tag/v2.83.0
archived:
type: release
author: Pydantic
date_published: 2026-12-19
date_added: 2026-12-21
tags: [frameworks, agents, anthropic, coding-agents, sdk, open-source]
topics: [frameworks/landscape]
---

## Summary

Pydantic AI 2.83.0 (2026-12-19) adds `ClaudeAgentModel`, which runs a Pydantic AI agent
through the user's own signed-in Claude Code via the Claude Agent SDK. It also adds batch
speech-to-text (`Transcriber`), typed per-run capability state, capability lifecycle
hooks, a persistent `Agent37Sandbox`, and `gemini-helium` support.

## Key points

- **`ClaudeAgentModel`:** install the `claude-agent` extra of `pydantic-ai-slim` (it is
  not in `all`), then use the `claude-agent:` model prefix, for example
  `Agent('claude-agent:sonnet')`. Needs Claude Code 2.1.248 or later; without
  `cli_path`, the SDK's bundled CLI is used. Settings in `ClaudeAgentModelSettings`:
  `claude_agent_config_dir`, `claude_agent_inherit_mcp_servers`,
  `claude_agent_keep_transcripts`; provider `ClaudeAgentProvider(cli_path=..., cwd=...)`.
- Claude Code's own tools, settings, skills, and connectors are off by default; your
  function tools run in Pydantic AI, which never reads the Claude credentials. The PR
  says this subscription path is meant for your own code, not for products shipped to
  others. Strict function tools are not supported.
- **Other features:** `Transcriber`/`TranscriptionModel` (batch speech-to-text);
  `CapabilityState` (typed per-run state; `ToolBudgets` and `WrapUpAtLimits` moved to
  it); `on_activate`/`on_deactivate` and `resolve_model_settings` capability hooks;
  `RunContext.cancel()`; `Workspace.read_file` returning `BinaryContent`;
  `Agent37Sandbox` for persistent Harness workspaces; MCP servers at `'none'` authority
  reachable through one bridge tool per server.
- **Models:** `gemini-decision-2` and `gemini-helium`; mid-conversation system prompts
  sent to Gemini 4 as `system_input` steps.
- **Pax (terminal agent):** `auto` permissions can ask the run's model about undecided
  calls, Ctrl+B backgrounds a running tool or shell call, unattended sessions can skip
  or time out `ask_user_question`, and `pax sessions compact` was added.
- **Compatibility:** guardrail span attribute names changed; several capability hooks
  raise `UserError` below `'operator'` authority.
- The PR renamed `ClaudeCodeModel`/`claude-code:` to `ClaudeAgentModel`/`claude-agent:`
  before release; one review comment still uses the old setting names, so check names
  against the installed package.

## Why it matters

It is the first mainstream Python framework to use Claude Code itself as a model
backend, letting typed Pydantic AI agents run on a Claude subscription for personal
automation.
