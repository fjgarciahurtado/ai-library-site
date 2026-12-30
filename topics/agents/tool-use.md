---
title: "Tool use (function calling)"
tags: [tool-use, agents, structured-output]
related: [agents/agent-patterns, tooling/mcp, tooling/skills]
last_reviewed: 2026-12-30
---

## Overview

Tool use lets a model call functions you define: search a database, call an API, run
code, edit files. The model does not run anything itself. It returns a structured request
(tool name plus JSON arguments); your code runs it and sends back the result. This is
how LLMs act in the world and the core of every agent.

## Key concepts

- **Tool definition:** name, description, and JSON Schema for the inputs. The
  description is a prompt: it is how the model knows when and how to use the tool.
- **Loop:** request, then `tool_use` response, run the tool, send `tool_result`, repeat
  until the model gives a final answer.
- **Parallel tool calls:** several calls in one turn; return all results together.
- **Strict mode:** constrains arguments to match the schema exactly. It is not an
  absolute guarantee: on Claude models after 5.5 a strict tool call or structured output
  can end with `stop_reason: "schema_enforcement_failed"` (2026-12-21), which the caller
  must handle, for example by retrying or falling back
  ([source](../../sources/2026/12/2026-12-22-claude-platform-5-6-thinking-titles.md)).
- **Server tools:** tools the provider runs for you (web search, web fetch, code execution).
- **Tool search / deferred loading:** with many tools, load definitions only when needed
  to save context. Now offered by Anthropic (tool search), OpenAI's Agents SDK
  (`ToolSearch`, alpha), and the Gemini API (tool retrieval, preview since 2026-11-19:
  `defer_loading: true` on tools or remote MCP servers plus a `{"type": "tool_search"}`
  tool, or `execution: "client"` for your own retrieval; Gemini 3.6 and later).
  Pydantic AI's `ToolBridge` (2.71.0) does the same inside the framework with
  `tool_search`, `tool_describe`, and `tool_call`, which keeps the prompt cache stable.
- **Programmatic tool calling:** the model writes code that calls your tools, so large
  intermediate results never enter its context. "Code mode" proxies apply this to MCP:
  MCPtoCodeMode (2026-10-22) puts any set of MCP servers behind `search`, `describe`, and
  `execute`, and runs the model's JavaScript in a QuickJS sandbox.
- **Tool runners:** SDK helpers that run the loop for you.
- **Standard connections:** [MCP](../tooling/mcp.md) packages tools as reusable servers.
- **Forcing a tool:** `tool_choice` can require a tool call on many APIs, but Claude
  Fable 5.1, Opus 5.5, and Sonnet 5.5 reject forced `tool_choice` (`any` or `tool`); use
  `auto` with clear instructions, strict schemas, or structured outputs instead.
- **Hosted computer use:** providers increasingly run the browser or desktop for the
  agent (OpenAI's Agents API since 2026-09-29), while the application handles site
  approvals and sign-in. The client-run model remains common: Gemini's Computer Use tool
  (GA 2026-10-30) only proposes browser, desktop, or mobile actions, and the client runs
  them and handles safety confirmations. Computer use has also reached small models:
  Claude Haiku 5.5 (2026-10-07) and Gemini 3.5 Flash-Lite support it. Gemini's Computer
  Use offers per-action `safety_decision` confirmations and opt-in prompt injection
  detection (see [Gemini](../models/gemini.md)). In December 2026 computer use spread to
  three new places. In the cloud: Copilot cloud sessions (2026-12-15) use a browser and
  desktop apps inside GitHub's sandbox and return screenshots and videos for review
  ([source](../../sources/2026/12/2026-12-16-copilot-computer-use-cloud.md)). On your
  own machine: OpenAI's Skydive (2026-12-14) works from a live video feed rather than
  screenshots, which OpenAI says is over 10× faster than its earlier computer use; it
  runs in the ChatGPT macOS app for Pro (outside the EEA, UK, and Switzerland) and
  Business Premium, pauses before sending or deleting, yields when you move the mouse,
  and has no API ([source](../../sources/2026/12/2026-12-15-openai-skydive-mac-computer-use.md)).
  Locally and open: [localdive](../../sources/2026/12/2026-12-17-localdive-local-voice-computer-use.md)
  is a voice-driven, Ollama-based take on the same idea with an MCP server,
  [droidpod](../../sources/2026/12/2026-12-17-droidpod-android-mcp-server.md) lets an
  agent tap, type, and read notifications on an Android phone over remote MCP, and
  Ollama 0.40.24 runs Ai2's MolmoWeb2 browser-agent models (2B–27B) locally, driving
  Chrome through Ai2's extension
  ([source](../../sources/2026/12/2026-12-18-ollama-molmoweb2-clef-2.md)). Tools that
  control real devices belong on a dedicated machine or phone.
- **Decision models:** for a classification or gate step, ask a structured question and
  get per-option probabilities back instead of parsing generated text. OpenAI and Google
  offer Decisions APIs, and Copilot added decision models (`gpt-6-luna-decisions`,
  `microsoft-decision-1-1`) to its CLI and SDK in preview on 2026-12-12
  ([source](../../sources/2026/12/2026-12-14-copilot-decision-models.md)).
- **Rich tool results:** results need not be text. Since 2026-11-05 Gemini function
  responses can carry Office and OpenDocument files, audio, and video (see
  [Gemini](../models/gemini.md)).
- **CLIs as tools:** instead of an MCP server, a vendor can ship one binary built for
  agents to discover and call. Google's `gemini-api` CLI (beta, 2026-10-27) has `--help`,
  `--schema`, `--dry-run`, and `-o json`, plus a suggested `CLAUDE.md`/`AGENTS.md`
  snippet instead of a skill. Small shell tools work the same way: webframe (MIT, Go)
  runs a page in the system's web view, prints console output to stdout, and takes
  JavaScript on stdin (`go install tractor.dev/webframe/cmd/webframe@latest`). Simon
  Willison found it fast for scraping but limited (CSP failures, a 0×0 viewport, hanging
  loads, no HTTP metadata; 2026-10-26).
- **Tools called from code:** instead of one tool call per model turn, the model writes a
  short program that calls several tools, chains results, and returns only what it needs
  to read. MCP proxies such as MCPtoCodeMode did this first; Claude Code has it built in
  as experimental Code Mode (2.1.323+, `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`; see
  [coding agents](../tooling/coding-agents.md)). The trade-off is review: in Claude
  Code's auto mode the safety classifier sees the program once, not each call, so values
  computed at run time escape it; per-call rules and hooks still apply. GitHub Copilot
  added the same idea as
  [programmatic tool calling](../../sources/2026/12/2026-12-11-copilot-programmatic-tool-calling.md)
  (public preview, 2026-12-10): a `run_program` tool executes the model's JavaScript in
  Copilot CLI, the app, VS Code, and the SDK (off by default). In VS Code 1.151
  (2026-12-15) it is turned on with `chat.copilot.programmaticToolCalling.enabled`
  ([source](../../sources/2026/12/2026-12-16-vscode-1-151-agent-features.md)).
- **Async tools:** a slow tool need not block the loop. Since 2026-12-09 the Claude
  Messages API accepts a `tool_result` with `status: "running"`; Claude then waits or
  checks back through a tool you declare, and `capabilities.async_tools.supported` in the
  Models API says which models support it. Managed Agents have it in beta
  (`async_tools: {"type": "enabled"}`), with `auto` / `always_ask` permission policies
  for custom tools
  ([source](../../sources/2026/12/2026-12-10-claude-async-tools-permission-policies.md)).

## How to use it

- Write tool descriptions like documentation for a new colleague: purpose, when to use,
  input meaning, examples, edge cases.
- Prefer a few well-designed tools over many overlapping ones.
- Return concise, high-signal results; truncate or paginate big outputs.
- Return errors as tool results (with an error flag) so the model can recover.
- Validate inputs and require confirmation for destructive actions. Frameworks now build
  this in: the OpenAI Agents SDK 0.24 previews (alpha.8, 2026-11-16) let you review a
  Python tool call's arguments and approve or reject it, optionally for the rest of the
  session, and Pydantic AI 2.71.0 (2026-11-18) adds `PermissionRule` to allow, ask, or
  deny tool and shell calls by rule.
- For data tools, make reading the default and writing an explicit, approved step.
  Datasette Agent (0.7a1, alpha) is a compact example: read-only `sql_query` with named
  parameters, `execute_write_sql` and `save_query` only after approval in the chat, and a
  plugin hook (`register_agent_tools`) for adding tools
  (`datasette install datasette-agent`).

## Current state

- **2026-12-30:** Computer use now reaches physical phones through MCP.
  [phone-cli](../../sources/2026/12/2026-12-30-phone-cli-phone-control-mcp.md) lets a
  coding agent tap through apps on real iPhones (iOS 27+, no Xcode) and Android devices
  (adb). It joins droidpod and the desktop agents listed under Hosted computer use.
- **2026-12-22:** Moving to Claude Opus or Sonnet 5.6? Add a handler for the new
  `schema_enforcement_failed` stop reason first (see Strict mode).
- **2026-12-17:** Computer use is moving fast and mostly in preview or early release:
  Copilot cloud sessions, Skydive (no API), localdive, droidpod, and MolmoWeb2 on Ollama
  0.40.24 (pre-release) all arrived in one week (see Hosted computer use).
- **2026-12-17:** Code-calling tools are still previews: Copilot programmatic tool
  calling (a VS Code 1.151 setting since 2026-12-15) and Claude Code's experimental Code
  Mode, where outside tests put savings at about 35–37% of raw input tokens but only
  about 17% of cost ([source](../../sources/2026/12/2026-12-17-claude-code-mode-token-test.md)).
  Async tools on Managed Agents are beta; on the Messages API they are new (2026-12-09).
- **2026-11-20:** Deferred tool loading is in preview or alpha at two of the three
  vendors (Gemini tool retrieval, OpenAI Agents SDK `ToolSearch`); expect GA and API
  changes.
- **2026-10-30:** Gemini API Computer Use is GA on Gemini 4 Argon, 3.8 Flash, and 3.5
  Flash-Lite; rate limits are not yet published.
- **2026-10-22:** MCPtoCodeMode's claim of about 5.7× fewer input tokens is
  self-reported; see [MCP](../tooling/mcp.md) for install commands.

## Open questions

- Best practices for very large tool catalogues (hundreds of tools). Two approaches so
  far: tool search / deferred loading, and code-mode proxies that hide tools behind
  search and execute (2026-10-22). There is no independent comparison of the two yet.
  By 2026-11-20 deferred loading is supported by Anthropic, Google, and OpenAI's Agents
  SDK, so it is the de facto default; code mode remains vendor- or proxy-specific.

## Sources

- [phone-cli: control real iPhones and Android phones from the CLI or MCP](../../sources/2026/12/2026-12-30-phone-cli-phone-control-mcp.md)
- [Claude Platform release notes: Opus and Sonnet 5.6, thinking titles beta, schema_enforcement_failed (2026-12-21)](../../sources/2026/12/2026-12-22-claude-platform-5-6-thinking-titles.md)
- [Ollama 0.40.23 and 0.40.24: MolmoWeb2 browser agents, Clef 2, Nemotron 3.5 Decision](../../sources/2026/12/2026-12-18-ollama-molmoweb2-clef-2.md)
- [localdive: local voice-driven computer use with an MCP server](../../sources/2026/12/2026-12-17-localdive-local-voice-computer-use.md)
- [droidpod: turn a spare Android phone into a remote MCP server](../../sources/2026/12/2026-12-17-droidpod-android-mcp-server.md)
- [Claude Code's Code Mode: does it actually save tokens?](../../sources/2026/12/2026-12-17-claude-code-mode-token-test.md)
- [GitHub Copilot now supports computer use in cloud sessions](../../sources/2026/12/2026-12-16-copilot-computer-use-cloud.md)
- [Visual Studio Code 1.151 release notes](../../sources/2026/12/2026-12-16-vscode-1-151-agent-features.md)
- [Meet Skydive: ChatGPT operates your Mac in real time](../../sources/2026/12/2026-12-15-openai-skydive-mac-computer-use.md)
- [Decision models in GitHub Copilot (public preview)](../../sources/2026/12/2026-12-14-copilot-decision-models.md)
- [Programmatic tool calling in GitHub Copilot (public preview)](../../sources/2026/12/2026-12-11-copilot-programmatic-tool-calling.md)
- [ReAct](../../sources/2026/10/2026-10-04-react-reasoning-and-acting.md)
- [Claude models overview](../../sources/2026/10/2026-10-04-claude-models-overview.md)
- [OpenAI API changelog: GPT-6.1 Sol](../../sources/2026/10/2026-10-06-openai-api-changelog-gpt-6-1-sol.md)
- [Claude Haiku 5.5](../../sources/2026/10/2026-10-08-claude-haiku-5-5.md)
- [MCPtoCodeMode](../../sources/2026/10/2026-10-23-mcptocodemode-mcp-code-mode-proxy.md)
- [webframe](../../sources/2026/10/2026-10-27-webframe-headless-webview-runner.md)
- [Gemini API CLI (gemini-api) beta](../../sources/2026/10/2026-10-28-gemini-api-cli-beta.md)
- [Gemini API changelog, 2026-11-05](../../sources/2026/11/2026-11-06-gemini-api-files-in-function-responses.md)
- [Gemini API Computer Use generally available](../../sources/2026/11/2026-11-02-gemini-computer-use-ga.md)
- [Run tool calls from code with Code Mode](../../sources/2026/11/2026-11-16-claude-code-code-mode-docs.md)
- [OpenAI Agents SDK v0.24.0-alpha.8](../../sources/2026/11/2026-11-17-openai-agents-sdk-alpha-8.md)
- [Datasette Agent](../../sources/2026/12/2026-12-07-datasette-agent.md)
- [Gemini API: tool retrieval (preview) and Genie 4 GA](../../sources/2026/11/2026-11-20-gemini-api-tool-retrieval-preview.md)
- [Pydantic AI v2.71.0](../../sources/2026/11/2026-11-20-pydantic-ai-v2-71.md)
- [Claude Platform release notes: async tools and custom tool permission policies](../../sources/2026/12/2026-12-10-claude-async-tools-permission-policies.md)
