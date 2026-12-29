---
title: "Agent and LLM framework landscape"
tags: [frameworks, agents, sdk]
related: [agents/agent-patterns, agents/tool-use, tooling/mcp]
last_reviewed: 2026-12-29
---

## Overview

Frameworks provide building blocks for LLM applications: model clients, tool loops,
retrieval, memory, orchestration, tracing. They speed up getting started, but add a layer
between you and the model that can hide prompts and make debugging harder. Many teams
now start from vendor SDKs and add a framework only when it clearly helps.

## Key concepts

- **Vendor SDKs and agent kits:**
  - Anthropic SDKs (with tool runner) and the Claude Agent SDK (the Claude Code harness
    as a library), plus Managed Agents for hosted agents. A Rust SDK joined the client
    SDKs in public beta on 2026-12-16 (`cargo add anthropic`; breaking changes possible
    before 1.0; [source](../../sources/2026/12/2026-12-17-claude-rust-sdk-sign-in.md)). Since 2026-11-12 Managed
    Agents can also be fully self-hosted (server, PostgreSQL storage, and sandboxes on
    your infrastructure, inference via the Claude API, Bedrock, Google Cloud, Foundry,
    or your own gateway; access by request; see [Claude](../models/claude.md)). Since
    2026-12-01 Managed Agents is also in beta on Amazon Bedrock, billed by AWS and
    controlled by IAM through `AnthropicBedrock()`; OpenAI's Bedrock Managed Agents
    entered public preview the same day, so both vendors' hosted agent runtimes run on
    AWS. New SDK majors on 2026-10-21
    (Python 2.0, TypeScript 1.0, Go 2.0, Java 3.0, and others) target API version
    `2026-10-21`, drop sampling parameters and Text Completions, send keys as
    `Authorization: Bearer`, and move from MIT to Apache 2.0 (see
    [Claude](../models/claude.md)). They break code that sets `temperature`, `top_p`,
    or `top_k`, and proxies that read `X-Api-Key`. Agent SDK hooks can fail closed:
    with `on_failure="block"` on `HookMatcher` (Python 0.2.177, 2026-11-03) or
    `onFailure: "block"` (TypeScript 0.3.317), a hook callback that raises, returns
    nothing, or returns an invalid value blocks the action; connecting to an older CLI
    with the option set raises `CLIConnectionError`. TypeScript 0.3.317 also removed the
    `file_unchanged` Read result (breaking: a repeated Read now returns the content).
    TypeScript 0.3.332 (2026-11-25) adds the `PreSkillShellCommand` hook and changes
    `setPermissionMode()` to resolve with `{ mode }`. TypeScript 0.3.333 (2026-11-30)
    changes the MCP server delivery default (check your Claude Code version first; see
    the table), 0.3.334 lowers the default auto-compact point to about 400K tokens on
    1M-context models (set `autoCompactWindow` if your agent needs the full window), and
    0.3.335 adds the `Interrupt` hook event.
  - OpenAI SDKs and the OpenAI Agents SDK (stable line still 0.x; 0.23 hardened
    sandboxes, sessions, MCP, and realtime agents; the 0.24 previews (`RunBudget`
    limits, self-managed session storage, compaction hooks, A2A adapters, per-call tool
    approvals, non-OpenAI model clients, realtime voice in sessions) shipped in the 0.2x
    releases, with `Turn.get_result()` replacing `wait()`; 0.26 (2026-11-24) makes an input
    guardrail tripwire stop queued tools and changes Docker sandbox mounts). A 1.0 line
    is in GitHub-only alpha: 1.0.0-alpha.2 (2026-11-23) adds `ResumableSession`, which
    saves history and pending approvals together (Redis store supported), and
    experimental `RunConfig.tool_execution` hooks that rewrite tool inputs, outputs, and
    declarations. 1.0.0-alpha.3 (2026-12-02) makes the Codex harness the default:
    `from openai_agents import Agent, Runner` runs the Codex CLI's agent loop in-process,
    the old loop moves to `openai_agents.classic`, and code and saved conversations do
    not migrate automatically (`result.output_text` replaces `result.final_output`).
    1.0.0-alpha.4 (2026-12-04) brings MCP servers (including stdio servers in
    sandboxes), agents as tools, an A2A client, JSON-Schema-checked final answers, Redis
    checkpoints, and offline tests to the Codex-based loop. Breaking for alpha testers:
    custom `instructions` replace the Codex base prompt (`instructions_mode="codex"`
    appends instead), and `agent.run()` / `agent.start()` replace `Runner` and
    `RealtimeRunner`. On the stable line, 0.26.2 writes checkpoint schema 1.26, so
    upgrade readers first.
  - Google's Agent Development Kit (ADK); 2.11 added run cancellation, tool approval in
    workflows, SQLite memory, and opt-in MCP SDK 2.x support. 2.13 (2026-10-22)
    promoted 12 experimental features to stable. It added classifier nodes for routing
    (`LlmClassifier`, `TypesafeClassifier`, `ClassifierNode`), MongoDB session and
    memory services, live-audio barge-in, and eval commands whose exit code reflects
    pass or fail. Breaking change: telemetry now defaults to OpenTelemetry GenAI v2 and
    drops the `call_llm` span (opt out with
    `ADK_TELEMETRY_SCHEMA_VERSION_OPT_IN=otel_semconv_1_36`). Google's Agents CLI
    (scaffold, eval, deploy) no longer requires ADK: since 1.8.0 a LangChain extension
    deploys LangChain or LangGraph agents to Cloud Run, and Git-hosted extensions can
    override commands, for example to add an SBOM scan before deploy (`agents-cli create
    my-agent --agent google/agents-cli/extensions/langchain/template@v1.8.0 -d
    cloud_run`). Extensions are experimental and pinned to a commit. ADK 2.16.0
    (2026-12-03) adds an experimental `GroundingPlugin`, a grid-search optimiser over
    agent parameters (`GridSearchAgentOptimizer`), and `load_skill_from_markdown`, which
    loads a skill from a `SKILL.md` file (see [skills](../tooling/skills.md)).
  - Mistral AI Studio (2026-11-05): managed agents with skills, code sandboxes,
    subagents, and hooks; durable workflows with human approvals; hosted apps; and a
    Mistral MCP server for building from a coding agent and deploying with one command.
    It can run in Mistral's cloud, your VPC, or on-premises, and emits OpenTelemetry
    traces. No prices were given at launch.
- **Local runtimes:** Ollama runs open models locally behind an OpenAI-compatible API,
  and `ollama launch` wires them into coding agents such as Claude Code (it clamps
  Claude Code's auto-compact window since 0.40.7). Since 0.40.26 (pre-release,
  2026-12-24) it also has its own experimental agent runtime, `ollama run -x`, whose
  code in `agent/` can be used apart from the CLI
  ([source](../../sources/2026/12/2026-12-24-ollama-native-agent-runtime.md)). Recent releases: 0.40.7
  reports each model's chat template source, widens speculative decoding, and adds
  Perplexity's `pplx-decider` (27B); 0.40.8 adds Recursive's Flint coding model; 0.40.9
  (2026-10-22) adds Phonon text-to-speech (Apple Silicon, also on `/v1/audio/speech`),
  d3 decision models (2B–27B) for local classification, and Flint on Linux and Windows;
  0.40.12 and 0.40.13 (2026-10-27/29) add Liquid AI's LFM3 small models, now on macOS,
  Linux, and Windows (see [open-weight models](../models/open-weight.md)).
- **Orchestration frameworks:**
  - LangChain / LangGraph: components plus graph-based, stateful agent workflows.
    LangGraph 1.2 (2026-05-12) resumes error handlers durably after host crashes and
    adds `set_node_defaults()`; 1.2.12 added `response_schema` to `interrupt()`.
  - LlamaIndex: data and retrieval focus, with agent workflows.
  - CrewAI: role-based multi-agent teams ("crews") plus Flows, an event-driven
    workflow layer. Since 1.15 (2026-06-25) flows and crews can be declared in
    configuration files. 1.15.24 (2026-10-07) added `crewai eval`, which compares
    models by swapping them in via `llm_overlay`, plus Oracle integrations and an
    experimental job runner. 1.15.46 (2026-11-30) adds typed state for conversational
    agents, in-chat human feedback, and late-bound `Flow.install_persistence`. 1.15.48
    (2026-12-02) keeps tool calls across
    conversational turns, can pause a turn for approval before listed tools run, lets
    `load_skill` read a skill's reference files, and signs MCP HTTP requests with an
    `httpx.Auth`.
  - Microsoft Agent Framework: successor to AutoGen and Semantic Kernel, for .NET and
    Python. Version 1.0 (2026-04-03) brought stable APIs, long-term support, MCP and A2A
    interop, and migration guides from both predecessors. Python 1.23.0 (2026-10-22)
    moved to MCP 2.x as a breaking change, requires AG-UI endpoints to declare an auth
    scope or single-user mode, and renames the Docker shell's `extra_run_args` to
    `unsafe_extra_run_args`. Python 1.26.0 (2026-11-13) adds
    `create_harness_agent(loop_return_final_only=True)`, puts a 30-second default limit
    on Hyperlight code execution (breaking; raise `execution_timeout_seconds`), requires
    Copilot CLI 1.0.85+ for the GitHub Copilot integration, and deprecates the
    experimental `MemoryStore` family for removal after 2026-12-31 in favour of
    `FileMemoryProvider` (no automatic migration). Python 1.29.0 (2026-12-18) adds
    token, cost, and time budgets plus steering signals to `AgentLoopMiddleware` for
    autonomous runs
    ([source](../../sources/2026/12/2026-12-21-microsoft-agent-framework-1-29.md)).
    .NET 1.29.0 (2026-12-07) is a large breaking release: `net11.0` replaces `net8.0`
    and `net9.0`, A2A hosts are allow-listed and message-only by default, a new
    `Microsoft.Agents.AI.Copilot` package, and skills discovered through the MCP skills
    extension
    ([source](../../sources/2026/12/2026-12-21-microsoft-agent-framework-dotnet-1-29.md)).
  - Pydantic AI: typed, Python-first agents, with near-daily minor releases (2.61 to
    2.63 shipped in five days). Since 2.83 (2026-12-19) `ClaudeAgentModel` runs an agent
    through the user's own signed-in Claude Code (`pip install
    "pydantic-ai-slim[claude-agent]"`, then `Agent('claude-agent:sonnet')`; needs Claude
    Code 2.1.248+), meant for personal code rather than shipped products
    ([source](../../sources/2026/12/2026-12-21-pydantic-ai-2-83-claude-agent.md)). 2.59.0 and 1.107.9 fix a high-severity `web_fetch` HTML
    denial-of-service issue (GHSA-4whf-38hw-pxxh), so agents that fetch untrusted pages
    should be on at least those versions. The 2.5x
    line added sandboxed workspaces (E2B, SSH, Bubblewrap, Sprites, Daytona since 2.59,
    and local `DockerSandbox` for Docker/Podman and `BoxLiteSandbox` micro-VMs since
    2.60), plugins, and its own terminal agent (`clai2`, now Pax). 2.58 (2026-10-20) added hard
    limits on runs (`timeout=`, `RunContext.deadline`) and model requests
    (`request_timeout`, `max_retries`), steering for delegated tasks, and an
    `openai-chatgpt` provider that signs in with a ChatGPT plan. 2.59 added ElevenLabs
    realtime, `non_retryable_model_errors` for Temporal, and cache-preserving
    `on_change='append'` instructions. 2.60 (2026-10-22) added judge-model `SmartSearch`
    code search, `RelevanceCompaction`, and per-run `auth`/`headers` for `MCPToolset`.
    2.61 (2026-10-23) added structured citations on `TextPart`, normalized across
    Bedrock, OpenRouter, and xAI. It also added Kimi K3.1 Pro models and
    `Shell.max_log_bytes`, and made the durable engine's extension API public. 2.62
    (2026-10-26) lets `SubAgents` delegations run in the background, where you can steer,
    answer, or cancel them (`task_control`). It added `CompactOnRequest`, so the model can
    ask for compaction, plus `AnthropicModel.compact_messages()` and provider batch APIs
    (`BatchModelRequests`). Thinking effort can now change mid-conversation on OpenAI and
    Anthropic, and Temporal can run tool calls as child workflows. 2.63 (2026-10-27)
    added `DetectLoops` (interrupts repeated-action loops), `IPythonCodeMode`,
    `PostgresSpendStore` for spend budgets shared across processes, `task_timeout` for
    evals, AG-UI 1.0, and GPT-6.1 Terra; `CodeMode` now appends revealed tools by
    default (`dynamic_catalog=True`), which keeps the cached prompt stable. 2.64
    (2026-10-30) added a `ModelFallback` capability (per-attempt
    `prepare_model_request`, `sticky` fallback, and `first_event_timeout` for streams
    that never start), `BoxdSandbox`, and `ArtifactScanner` security scanning for
    `Memory` and `Skills`. Check before upgrading: `json-repair` became optional and
    `Coder` tools default to non-strict schemas. 2.67 (2026-11-10) makes `SubAgents`
    (`dynamic_agents`, `task_control`) durable under Temporal and DBOS, has `RepoContext`
    load nested per-directory instruction files (capped by `nested_max_chars`), and adds
    Claude Fable 5.2, Gemini 4 Carbon, and OpenAI `fast`/`ultrafast` service tiers.
    2.71 (2026-11-18) packages coding-agent-style safeguards as capabilities (permission
    rules for tools and shell, `Goal` for unattended runs, budget and limit reporting,
    verification, `ToolBridge` for deferred tools). 2.74 (2026-11-24) wraps OpenAI's,
    Anthropic's, and Google's computer-use tools behind one `ComputerTool` contract,
    with `desktop=True` sandboxes and a Chrome DevTools Protocol browser, and fixes four
    advisories in `PlaywrightBrowser` (upgrade if you use it). 2.76 (2026-11-26) lets
    realtime voice sessions add or remove tools without reconnecting (`UpdateTools`),
    lets Code Mode scripts return the final output, and adds desktop computer-use
    sandboxes to Pax; breaking for exhaustive `RealtimeInput` matches, and
    `FileSystem.read_file` offsets are now 1-indexed. 2.77 (2026-11-27) adds
    conversation stores for SQLite, Postgres, and MongoDB, a `compact_history()`
    capability hook with `RunContext.request_compaction()` and compaction stream events,
    and a cross-provider `thinking_summary` setting; skill folders that are missing are
    now skipped unless `missing_directories='error'`. 2.78 (2026-12-02) has
    `WrapUpAtLimits` wrap up before `cost_limit` and the run `timeout=` rather than
    fail, makes `FallbackModel`/`ModelFallback` move on when a provider rejects a
    request, makes agent-graph waits durable (Lambda, Absurd, pgtask), and makes the Pax
    CLI scriptable (stdin via `-`, `--output-format` JSON). 2.81 (2026-12-11) deprecates
    `clai` in favour of Pax (`pydantic-ai-pax`). Pax adds browser and `/review` built-ins
    (both off by default), per-prompt `$MODEL` and `+EFFORT` overrides, and plugins over
    `pax acp`, and renames `/sandbox` to `/workspace`. The framework adds
    `BedrockAgentCoreSandbox` and FTS5 search over stored step history
    ([source](../../sources/2026/12/2026-12-14-pydantic-ai-2-81-pax.md)).
  - Vercel AI SDK: TypeScript toolkit for AI apps, UIs, and agents. Version 7
    (2026-06-25) adds per-tool approval policies, durable resumable runs
    (`WorkflowAgent`), layered timeouts, a portable sandbox abstraction, OpenTelemetry
    integration, and an experimental `HarnessAgent` that wraps Claude Code, Codex, and
    other harnesses behind one interface.
  - DSPy: programming LLM pipelines with automatic prompt optimisation. Its GEPA
    optimiser can also change program structure (Flex, since 3.3). 3.4 (2026-09-25)
    is the "LM transition" release: model calls move to native engines with LiteLLM as
    fallback, and it adds experimental typed decision outputs and async ReActV2. 3.5.0
    (2026-11-10) removes the deprecated LM entry points, makes LiteLLM optional (the
    bundled lm15 engine is the default), graduates RLM, Flex, and GEPA from
    experimental, and makes ReActV2 the standard `dspy.ReAct`. It is breaking:
    `XMLAdapter` becomes the default adapter, so prompts change, and CodeAct and
    ProgramOfThought are removed. Re-evaluate optimised programs after upgrading.
- **Observability and evals:** Langfuse, LangSmith, Braintrust, Arize Phoenix,
  OpenTelemetry GenAI conventions.
- **Interop standards:** [MCP](../tooling/mcp.md) for tools and data; agent-to-agent
  protocols (such as A2A) for agents talking to each other; generative-UI protocols
  such as A2UI (1.0 on 2026-11-11) for agents that answer with forms, dialogs, or charts
  drawn from components the app has registered. A2UI has renderers for React, Angular,
  Lit, Flutter, SwiftUI, and Jetpack Compose (still 0.9.1), plus agent SDKs for
  TypeScript (`@a2ui/agent`), Python, and Dart; its web and Flutter renderers also work
  inside MCP Apps. Since 2026-12-21 the experimental Python package
  `a2ui-agent-experimental` lets a small decision model (such as `gemini-decision-2`)
  pick and fill a registered template (`DecisionCascadeRouter`, `DecisionFormat`) while
  the LLM writes only content; Google reports the same 93.8% pass rate as LLM-written
  layouts with 12x fewer input tokens
  ([source](../../sources/2026/12/2026-12-22-a2ui-decision-models.md)). A2A hosting is becoming a packaged option: Microsoft Agent Framework
  Python 1.28.0 (2026-12-15) serves agents and workflows over A2A through an optional
  package ([source](../../sources/2026/12/2026-12-16-microsoft-agent-framework-1-28.md)),
  and Gemini Enterprise (2026-12-18) runs a managed A2A 0.3.0 proxy for registered ADK,
  A2A, Dialogflow, and Workflow Builder agents (`message:send`, `message:stream`, agent
  card), so callers need no A2A server; mid-turn pauses return task objects that the
  simple request pattern does not handle
  ([source](../../sources/2026/12/2026-12-18-gemini-enterprise-agents-a2a.md)). Going the
  other way, Google ADK 2.17 exports a whole ADK app as an MCP server.
- **Shared direction (late 2026):** the main frameworks are converging on sandboxed code
  execution, human approval of tool calls, cancellation of long runs, and the newer MCP
  SDKs.

## How to use it

- Prototype directly with the vendor SDK to see real prompts and responses.
- Adopt a framework for a specific need: durable state, complex graphs, many providers,
  built-in tracing.
- Prefer frameworks that let you see and control the exact prompts.
- Add tracing from day one, whatever you choose.

## Current state

Latest versions from GitHub release feeds or PyPI, with the check date in each row
(rows without one were checked on 2026-10-04):

| Framework | Latest stable | Date | Note |
|---|---|---|---|
| Microsoft Agent Framework | Python 1.29.0 / .NET 1.29.0 | 2026-12-18 / 2026-12-07 | Python 1.29 adds loop budgets (token, cost, time) and steering signals on `AgentLoopMiddleware`, MCP server identity on telemetry spans; `agent-framework-claude` now needs Claude Agent SDK 0.2.158+ ([source](../../sources/2026/12/2026-12-21-microsoft-agent-framework-1-29.md)). .NET 1.29 (changelog and NuGet 2026-12-07, GitHub release 2026-12-08) adds `PersistPartialMessagesOnCancellation`; breaking: drops `net8.0`/`net9.0`, A2A client RC with `allowedHosts`, message-only A2A server, new `Microsoft.Agents.AI.Copilot`, MCP skills extension replaces archive skills ([source](../../sources/2026/12/2026-12-21-microsoft-agent-framework-dotnet-1-29.md)) (checked 2026-12-21). Python 1.28 adds the optional `agent-framework-foundry-hosting-a2a` package (serve agents and workflows over A2A) and keeps native search history for Responses replay; breaking: Foundry hosting imports move to `agent_framework.foundry` (checked 2026-12-16). 1.0 GA on 2026-04-03; Python 1.23 moved to MCP 2.x and 1.25 adds callable MCP discovery approval policies; Python 1.26 adds a 30 s Hyperlight limit (breaking) and deprecates the experimental memory store (Python checked 2026-12-03 on GitHub); .NET 1.28 (2026-11-06) adds a GA computer tool (`FoundryAITool.CreateComputerTool()`); .NET 1.26 had breaking AG-UI auth-scope and Docker parameter changes (checked 2026-11-12 on GitHub) |
| OpenAI Agents SDK (Python) | 0.29.0 | 2026-12-21 | 0.29 adds an A2A server-side executor (`A2AExecutor(agent)` from `agents.extensions.a2a`, with `openai-agents[a2a]`; status and complete artifacts, no token streaming), cooperative cancellation of non-streaming `Runner` tasks, and realtime transport hooks; saved runs may need RunState schema 1.28, so upgrade workers before sharing checkpoints ([source](../../sources/2026/12/2026-12-22-openai-agents-sdk-0-29.md)) (checked 2026-12-22). 0.28 (2026-12-18) adds a typed A2A client (`openai-agents[a2a]`, `A2AClient`), per-call MCP approval (`mcp_config={"tool_needs_approval": True}`), `renew_expired_session=True` for Streamable HTTP MCP, and `failure_stage` on streaming errors; behaviour change: `VoicePipeline` defaults to `gpt-realtime-2.1-mini`; needs `openai` 3.48+ ([source](../../sources/2026/12/2026-12-21-openai-agents-sdk-0-28.md)) (checked 2026-12-21; 0.27 not read). 0.26.0 breaking: Docker sandboxes need `DockerVolumeMountStrategy`; tripwires stop queued tools; 1.0.0-alpha.3 (2026-12-02) in preview makes the Codex harness the default; 1.0.0-alpha.4 (2026-12-04, GitHub only) restores MCP, agents as tools, and A2A, and custom `instructions` now replace the Codex base prompt; 1.0.0-alpha.5 (2026-12-07) adds `inherit_env="all"` on `Sandbox` so sandbox commands see variables such as `DOCKER_HOST` (checked 2026-12-08); 1.0.0-alpha.6 (2026-12-09) adds per-agent model providers including `ChatGPTProvider` (local ChatGPT sign-in via Codex CLI), and breaking: `max_turns` defaults to `None` and `store_response=False` (checked 2026-12-10); 1.0.0-alpha.7 (2026-12-14) extends Code Mode to stored Responses and function tools (`direct_only=True` opts a tool out), adds Temporal sub-agents and `TemporalToolCatalog`, and breaking: `exec_command` approvals cover one attempt, MCP output schemas with `pattern`/`uniqueItems` are rejected (checked 2026-12-15) |
| Google ADK (Python) | 2.17.1 / 1.40.0 | 2026-12-18 / 2026-12-18 | 2.17.0 exports full ADK apps as MCP servers, batches classifier questions, and switches classifier defaults to `gemini-decision-2` (behaviour change; pin `gemini-decision-1` to keep the old one); 2.17.1 forwards LiteLLM session IDs and 1.40.0 adds SSRF protection to REST and web-page tools (checked 2026-12-18; [source](../../sources/2026/12/2026-12-17-google-adk-2-17.md)). 2.16 adds an experimental `GroundingPlugin`, `GridSearchAgentOptimizer`, a Gemini Decisions API classifier, and `load_skill_from_markdown`; breaking: `Workflow.retry_config` frozen after construction (checked 2026-12-04). 2.15: non-blocking tools in live agents, `pass_at_k` evals and per-argument tool scoring, fsspec artifacts; breaking: Visual Agent Builder removed, dynamic instruction routing on by default (checked 2026-11-20) |
| Pydantic AI | 2.85.0 | 2026-12-28 | 2.85 adds `MCP(include_skills=True)` (an MCP server's skills become deferred capabilities), `LogfireHistorySource` for `ConversationSearch` over past runs, `RunContext.run_error` in `on_deactivate`, and Pax `/copy`, `/rename`, `pax sessions compact`; breaking: MCP `return_schema` read directly, stricter evaluator types, `MemoryState` replaces `MemorySnapshotPart` ([source](../../sources/2026/12/2026-12-29-pydantic-ai-2-85.md)) (checked 2026-12-29). 2.84 adds Claude 5.6 IDs, `CompactionSurvival` rules (keep the latest part of a kind through compaction), `ToolAvailabilityDeltaPart.tools_removed`, Fish Audio realtime and transcription, and `pax sessions --json` ([source](../../sources/2026/12/2026-12-23-pydantic-ai-2-84.md)) (checked 2026-12-23). 2.83 adds `ClaudeAgentModel` (`claude-agent:` prefix, runs agents through Claude Code), `Transcriber` for batch speech-to-text, `CapabilityState`, `on_activate`/`on_deactivate` hooks, `RunContext.cancel()`, `Agent37Sandbox`, and `gemini-helium`; guardrail span attributes renamed ([source](../../sources/2026/12/2026-12-21-pydantic-ai-2-83-claude-agent.md)) (checked 2026-12-21). 2.82 adds GPT-6.3 Astra, a `user_id` run argument, per-step `DynamicCapability`, and named retry-limit errors ([source](../../sources/2026/12/2026-12-17-pydantic-ai-2-82.md)); 2.81 (2026-12-11) makes Pax its terminal coding agent, deprecates `clai`, and adds an AgentCore sandbox ([source](../../sources/2026/12/2026-12-14-pydantic-ai-2-81-pax.md)) (checked 2026-12-17). 2.80 fixes four advisories (browser-tool SSRF, high; server-side tool arguments leaking to the UI for MCP App tools) and adds `AdaptiveReasoning`, `ModelFallback(passes=N)`, `max_tool_concurrency`, and a `process_history` hook (checked 2026-12-09 on GitHub; notes truncated). 2.78 wraps up before cost and timeout limits and falls back on rejected requests; Near-daily minor releases; 2.69 added `ToolBudgets` and Kubernetes/Windows sandboxes; 2.71 added harness capabilities (`WrapUpAtLimits`, `RequireVerification`, …), `PermissionRule`, `Goal`, `ToolBridge`; 2.74 adds a cross-provider `ComputerTool`/`ComputerUse()` and a `CDPBrowser` capability, and fixes six advisories (four in `PlaywrightBrowser`); 2.76 adds mid-session `UpdateTools` for realtime models and `CodeMode(allow_final_output=True)`; 2.77 adds SQLite/Postgres/MongoDB conversation stores and a `compact_history()` hook (checked 2026-12-03 on GitHub) |
| Claude Agent SDK (Python) | 0.2.194 | 2026-12-15 | 0.2.194 adds `wait_for_background_agents` (keep reading until background sub-agents finish, so their work is not lost on `disconnect()`) and `ask_when_auto_mode_cannot_check`, and bundles Claude Code 2.1.347 (checked 2026-12-15). The repo's [CHANGELOG](https://github.com/anthropics/claude-agent-sdk-python/blob/main/CHANGELOG.md) shows 0.2.178–0.2.193 were only bundled CLI bumps (from 2.1.318) and CI changes, with no new options (checked 2026-12-24). 0.2.204 and 0.2.205 (2026-12-23/24) have no notes and are not yet in the changelog. 0.2.177 bundles Claude Code 2.1.317; `HookMatcher(on_failure="block")` makes hooks fail closed (checked 2026-11-03) |
| Claude Agent SDK (TypeScript) | 0.3.352 | 2026-12-17 | 0.3.352 matches Claude Code 2.1.352 (fast mode on Google Cloud, `SESSION_NOT_FOUND` errors; checked 2026-12-18). 0.3.348 adds `attachments` to `UserPromptSubmitHookInput` and `usage_limit` on `SDKAPIRetryMessage` during unattended retry (checked 2026-12-16). 0.3.347 matches Claude Code 2.1.347; breaking: read-only or `acceptEdits` Bash commands with `$`, brackets, comments, assignments, newlines, or non-ASCII letters go to `canUseTool` (denied under `dontAsk` or with no callback); `rewindFiles()` reports `skippedForFailedBackup`; `SendFeedback*` types removed (checked 2026-12-15). 0.3.345 adds `settingsDelivery: 'initialize'` (inline `settings` and `sandbox` sent after start; needs Claude Code 2.1.327+; leaving it unset is deprecated and the default will flip), an alpha `@anthropic-ai/claude-agent-sdk/testing` export with `runSessionStoreConformance`, and `model` and `context_window` on hook inputs; passing `assistant` or `compact_boundary` messages into prompt streams is deprecated (use `resume`); a nested `allowRead` inside `denyRead` no longer applies (checked 2026-12-11). 0.3.340 deprecates the MCP SDK v1 peer dependency (`@modelcontextprotocol/sdk`), to be replaced by `@modelcontextprotocol/server` `^2.3.0` in a 0.3.x release at least seven days later; `acceptEdits` no longer covers `mv`; adds `lockedEffortLevel` and `CLAUDE_CODE_ENABLE_BG_SHELL_PRESSURE_REAP` (checked 2026-12-09). 0.3.339 adds `askWhenAutoModeCannotCheck`, which sends actions to `canUseTool` instead of refusing them when auto mode's safety check is unavailable (only for apps where a person answers), and matches Claude Code 2.1.339 (checked 2026-12-08). 0.3.336 adds `config` to `PermissionDecisionClassification` (a host can report answering a permission itself) and matches Claude Code 2.1.336 (checked 2026-12-04). 0.3.335 adds the `Interrupt` hook event and `utilization_precise` in `get_usage`; the Agent tool result no longer lists the subagent's tools, and Read PDF page images come from `tool_result`. 0.3.334 (2026-12-01): parity with Claude Code 2.1.334; auto-compact defaults to about 400K on most 1M-context models (set `autoCompactWindow` in `modelSettings` to keep 1M); new `startup_failure_reason` values for Consumer Terms prompts and a missing `--resume` target. 0.3.333 (2026-11-30) breaking: `mcpServersDelivery` defaults to `'initialize'` (needs Claude Code 2.1.326+, or set `'argv'`); `tool_progress` heartbeats carry a `description`. 0.3.319 added MCP tasks in the background (`CLAUDE_AUTO_BACKGROUND_TASKS=1`); 0.3.317 added `onFailure: "block"` on hook matchers (checked 2026-12-03) |
| CrewAI | 1.15.48 | 2026-12-02 | 1.15.48 adds approval before listed tools, tool calls kept across turns, skill reference files, and signed MCP HTTP requests; 1.15.46 adds `Flow.install_persistence`, typed state for conversational agents, and in-chat human feedback; 1.15.47 is docs only. 1.15.29 (2026-10-23) promoted AgentExecutor out of experimental (checked 2026-12-03 on GitHub) |
| LlamaIndex | 0.14.26 | 2026-11-13 | Maintenance release: integrations raise their minimum Python version (breaking) and add Claude 5.5 and GPT-6 models; still no 0.15 or 1.0 (checked 2026-11-17 on GitHub and PyPI) |
| LangGraph | 1.3.4 | 2026-12 | Patch releases: 1.3.3 (2026-12-12) deprecates v3 event streaming and SDK `client.threads.stream()`; 1.3.4 deprecates `step_timeout` on `invoke()`/`stream()`; checkpoint 4.4.0 (2026-12-14) adds transcript storage to the saver interface and drops Python 3.10 (checked 2026-12-17; exact 1.3.4 date not recorded). 1.3.0 speeds up message, subgraph, and v2 streaming and drops Python 3.10 (breaking) (checked 2026-12-09 on GitHub). 1.2.25 is a bug-fix release (`stream_mode="tools"` alone now streams tool events live); 1.2.0 on 2026-05-12; 1.2.18 snapshots `DeltaChannel` every 100 updates instead of 1000 (faster reads on long threads, more storage; `snapshot_frequency=1000` restores the old value) (checked 2026-12-02 on GitHub) |
| DSPy | 3.5.0 | 2026-11-10 | 3.5 removes the legacy LM entry points, makes LiteLLM optional, and defaults to `XMLAdapter` (breaking; notes read 2026-12-06 on GitHub); 3.4.0 on 2026-09-25; 3.0.0 on 2025-08-12 |
| Vercel AI SDK | 7.x | 2026-06-25 (7.0) | Latest 7.x patch not checked; date from Vercel's announcement (checked 2026-10-16) |

Release features are described under Key concepts.

- **2026-12-22:** A2A is now in the stable OpenAI Agents SDK both ways: 0.28 added the
  client and 0.29 the server side. Pydantic AI 2.83 can use Claude Code as a model
  backend (`ClaudeAgentModel`), and Microsoft Agent Framework Python 1.29 adds budgets
  for autonomous loops. A2UI gains an experimental decision-model path for cheaper
  generative UI. Claude Agent SDK Python 0.2.201 and TypeScript 0.3.354 (2026-12-21)
  track Claude Code 2.1.354 (Opus and Sonnet 5.6; the Python release has no notes;
  TypeScript `fastMode` on Google Cloud now runs Opus 5.6); their table rows were not
  otherwise updated.
- **2026-12-21:** Breaking changes: Microsoft Agent Framework .NET 1.29 (2026-12-07)
  drops `net8.0`/`net9.0` targets among many others, and OpenAI Agents SDK 0.29 saved
  runs may need RunState schema 1.28 (upgrade workers before sharing checkpoints).
- **2026-12-18:** Breaking or behaviour changes to check this week: ADK 2.17 switches
  classifiers to `gemini-decision-2`; Microsoft Agent Framework Python 1.28 moves Foundry
  hosting imports to `agent_framework.foundry`; Claude Agent SDK TypeScript 0.3.347
  sends more shell-syntax commands to `canUseTool`; and Python apps that start
  background sub-agents should set `wait_for_background_agents` (0.2.194;
  [source](../../sources/2026/12/2026-12-15-claude-agent-sdk-py-0-2-194.md)).
- **2026-12-15:** The OpenAI Agents SDK 1.0 line moves fast in GitHub-only alphas
  (alpha.3 to [alpha.7](../../sources/2026/12/2026-12-15-openai-agents-sdk-1-0-alpha-7.md)
  between 2026-12-02 and 2026-12-14; details in the table). alpha.6 removes the default
  10-turn limit (set `max_turns` yourself), turns off server-side history by default, and
  has Guardian review every MCP tool call when enabled. Expect a real migration from 0.x
  when 1.0 ships; 0.29.x is the stable line.
- **2026-12-09:** The Claude Agent SDK (TypeScript) is switching its MCP dependency to
  MCP SDK v2 (`@modelcontextprotocol/server`) in a 0.3.x release after 2026-12-15 (see
  table and [MCP](../tooling/mcp.md)).
- **2026-12-03:** Microsoft Agent Framework (Python) deprecates its experimental
  `MemoryStore` family for removal after 2026-12-31; move to `FileMemoryProvider` before
  then (no automatic migration).

## Open questions

- Is LlamaIndex heading for a 0.15 or 1.0? Partly answered (2026-11-17): 0.14.26
  shipped on 2026-11-13 (source added), but it is maintenance only. Releases now come
  about every two months (06-24, 08-19, 09-21, 11-13) and add model support rather than
  framework features, so treat LlamaIndex as maintained but slowing. Still no 0.15 or
  1.0 on GitHub or PyPI.
- Claude Agent SDK (Python): what changed between 0.2.177 and 0.2.194? Answered
  2026-12-24 from the repo's
  [CHANGELOG](https://github.com/anthropics/claude-agent-sdk-python/blob/main/CHANGELOG.md):
  nothing user-facing. 0.2.178 to 0.2.193 only bump the bundled Claude Code CLI (2.1.318
  onward) and change CI or tests; the only new options in the range are the two in
  0.2.194. Some versions in that range have no entry of their own. Still open: the
  GitHub release pages carry only an install line, so later versions (0.2.204, 0.2.205)
  must be checked in the changelog once it is updated.

## Sources

- [Ollama 0.40.26-rc1: native coding agent in `ollama run -x`](../../sources/2026/12/2026-12-24-ollama-native-agent-runtime.md)
- [Pydantic AI v2.85.0: MCP skills as deferred capabilities](../../sources/2026/12/2026-12-29-pydantic-ai-2-85.md)
- [Pydantic AI v2.84.0](../../sources/2026/12/2026-12-23-pydantic-ai-2-84.md)
- [OpenAI Agents SDK (Python) v0.29.0](../../sources/2026/12/2026-12-22-openai-agents-sdk-0-29.md)
- [Using decision models with A2UI](../../sources/2026/12/2026-12-22-a2ui-decision-models.md)
- [Pydantic AI v2.83.0: ClaudeAgentModel runs agents through Claude Code](../../sources/2026/12/2026-12-21-pydantic-ai-2-83-claude-agent.md)
- [OpenAI Agents SDK (Python) v0.28.0](../../sources/2026/12/2026-12-21-openai-agents-sdk-0-28.md)
- [Microsoft Agent Framework python-1.29.0](../../sources/2026/12/2026-12-21-microsoft-agent-framework-1-29.md)
- [Microsoft Agent Framework dotnet-1.29.0](../../sources/2026/12/2026-12-21-microsoft-agent-framework-dotnet-1-29.md)
- [Beyond the chat window: Calling Gemini Enterprise agents with A2A](../../sources/2026/12/2026-12-18-gemini-enterprise-agents-a2a.md)
- [Google ADK (Python) v2.17.0](../../sources/2026/12/2026-12-17-google-adk-2-17.md)
- [Pydantic AI v2.82.0](../../sources/2026/12/2026-12-17-pydantic-ai-2-82.md)
- [Claude Platform release notes: Rust SDK, Sign in with Claude, OpenTelemetry GA (2026-12-16)](../../sources/2026/12/2026-12-17-claude-rust-sdk-sign-in.md)
- [Microsoft Agent Framework python-1.28.0](../../sources/2026/12/2026-12-16-microsoft-agent-framework-1-28.md)
- [Claude Code release 2.1.348](../../sources/2026/12/2026-12-16-claude-code-2-1-348.md)
- [Claude Agent SDK (Python) v0.2.194 and TypeScript v0.3.347](../../sources/2026/12/2026-12-15-claude-agent-sdk-py-0-2-194.md)
- [OpenAI Agents SDK v1.0.0-alpha.7](../../sources/2026/12/2026-12-15-openai-agents-sdk-1-0-alpha-7.md)
- [Pydantic AI v2.81.0: Pax replaces clai, AgentCore sandbox](../../sources/2026/12/2026-12-14-pydantic-ai-2-81-pax.md)
- [Claude Agent SDK (TypeScript) v0.3.345](../../sources/2026/12/2026-12-11-claude-agent-sdk-ts-0-3-345.md)
- [OpenAI Agents SDK v1.0.0-alpha.6](../../sources/2026/12/2026-12-10-openai-agents-sdk-1-0-alpha-6.md)
- [Claude Agent SDK (TypeScript) v0.3.340](../../sources/2026/12/2026-12-09-claude-agent-sdk-ts-0-3-340.md)
- [Pydantic AI v2.80.0](../../sources/2026/12/2026-12-09-pydantic-ai-2-80.md)
- [LangGraph 1.3.0](../../sources/2026/12/2026-12-09-langgraph-1-3.md)
- [Claude Agent SDK (TypeScript) v0.3.339](../../sources/2026/12/2026-12-08-claude-agent-sdk-ts-0-3-339.md)
- [OpenAI Agents SDK v1.0.0-alpha.5](../../sources/2026/12/2026-12-08-openai-agents-sdk-1-0-alpha-5.md)
- [DSPy 3.5.0 release notes](../../sources/2026/12/2026-12-06-dspy-3-5-release.md)
- [OpenAI Agents SDK v1.0.0-alpha.4](../../sources/2026/12/2026-12-04-openai-agents-sdk-1-0-alpha-4.md)
- [Google ADK (Python) v2.16.0](../../sources/2026/12/2026-12-04-google-adk-2-16.md)
- [Claude Agent SDK (TypeScript) v0.3.335](../../sources/2026/12/2026-12-03-claude-agent-sdk-ts-0-3-335.md)
- [OpenAI Agents SDK v1.0.0-alpha.3: Codex harness](../../sources/2026/12/2026-12-03-openai-agents-sdk-1-0-alpha-3.md)
- [crewAI 1.15.48](../../sources/2026/12/2026-12-03-crewai-1-15-48.md)
- [Pydantic AI v2.78.0](../../sources/2026/12/2026-12-03-pydantic-ai-v2-78.md)
- [Microsoft Agent Framework (Python) 1.26.0](../../sources/2026/12/2026-12-03-microsoft-agent-framework-python-1-26.md)
- [Claude Agent SDK (TypeScript) v0.3.334](../../sources/2026/12/2026-12-02-claude-agent-sdk-ts-0-3-334.md)
- [Claude Managed Agents on Amazon Bedrock (beta)](../../sources/2026/12/2026-12-02-claude-managed-agents-bedrock.md)
- [Building effective agents](../../sources/2026/10/2026-10-04-building-effective-agents.md)
- [Microsoft Agent Framework version 1.0](../../sources/2026/10/2026-10-04-microsoft-agent-framework-1-0.md)
- [OpenAI Agents SDK v0.23.0](../../sources/2026/10/2026-10-04-openai-agents-sdk-v0-23.md)
- [Google ADK (Python) v2.11.0](../../sources/2026/10/2026-10-04-google-adk-python-v2-11.md)
- [Pydantic AI v2.54.0](../../sources/2026/10/2026-10-04-pydantic-ai-v2-54.md)
- [LangGraph 1.2.0 release notes](../../sources/2026/10/2026-10-08-langgraph-1-2-release.md)
- [crewAI 1.15.0 release notes](../../sources/2026/10/2026-10-09-crewai-1-15-release.md)
- [DSPy 3.4.0 release notes](../../sources/2026/10/2026-10-12-dspy-3-4-release.md)
- [AI SDK 7](../../sources/2026/10/2026-10-16-vercel-ai-sdk-7.md)
- [Pydantic AI v2.58.0](../../sources/2026/10/2026-10-21-pydantic-ai-v2-58.md)
- [Ollama v0.40.7](../../sources/2026/10/2026-10-21-ollama-v0-40-7.md)
- [Migrating to API version 2026-10-21](../../sources/2026/10/2026-10-22-claude-api-version-2026-10-21.md)
- [Agents CLI extensions and LangChain template](../../sources/2026/10/2026-10-22-google-agents-cli-extensions.md)
- [Pydantic AI v2.59.0](../../sources/2026/10/2026-10-22-pydantic-ai-v2-59.md)
- [Ollama v0.40.8 and Flint](../../sources/2026/10/2026-10-22-ollama-flint-coding-model.md)
- [Pydantic AI v2.60.0](../../sources/2026/10/2026-10-23-pydantic-ai-v2-60.md)
- [Microsoft Agent Framework (Python) 1.23.0](../../sources/2026/10/2026-10-23-microsoft-agent-framework-python-1-23.md)
- [Ollama v0.40.9](../../sources/2026/10/2026-10-23-ollama-v0-40-9-phonon-d3.md)
- [Google ADK (Python) v2.13.0](../../sources/2026/10/2026-10-26-google-adk-python-v2-13.md)
- [Pydantic AI v2.61.0](../../sources/2026/10/2026-10-26-pydantic-ai-v2-61.md)
- [Pydantic AI v2.62.0](../../sources/2026/10/2026-10-27-pydantic-ai-v2-62.md)
- [Pydantic AI v2.63.0](../../sources/2026/10/2026-10-28-pydantic-ai-v2-63.md)
- [Pydantic AI v2.64.0](../../sources/2026/11/2026-11-02-pydantic-ai-v2-64.md)
- [Pydantic AI v2.67.0](../../sources/2026/11/2026-11-11-pydantic-ai-v2-67.md)
- [A2UI 1.0](../../sources/2026/11/2026-11-12-a2ui-1-0-generative-ui.md)
- [Claude Agent SDK (Python) v0.2.177](../../sources/2026/11/2026-11-03-claude-agent-sdk-python-0-2-177.md)
- [Claude Agent SDK (TypeScript) v0.3.317 and v0.3.318](../../sources/2026/11/2026-11-04-claude-agent-sdk-ts-0-3-318.md)
- [Mistral AI Studio: managed agents and workflows](../../sources/2026/11/2026-11-06-mistral-studio-managed-agents.md)
- [Claude Agent SDK (TypeScript) v0.3.319](../../sources/2026/11/2026-11-09-claude-agent-sdk-ts-0-3-319.md)
- [Google ADK (Python) v2.14.0](../../sources/2026/11/2026-11-09-google-adk-python-v2-14.md)
- [Self-hosted Claude Managed Agents](../../sources/2026/11/2026-11-13-self-hosted-claude-managed-agents.md)
- [Pydantic AI v2.69.0](../../sources/2026/11/2026-11-17-pydantic-ai-v2-69.md)
- [OpenAI Agents SDK v0.24.0-alpha.8](../../sources/2026/11/2026-11-17-openai-agents-sdk-alpha-8.md)
- [LlamaIndex v0.14.26](../../sources/2026/11/2026-11-17-llamaindex-v0-14-26.md)
- [Google ADK (Python) v2.15.0](../../sources/2026/11/2026-11-20-google-adk-v2-15.md)
- [Pydantic AI v2.71.0](../../sources/2026/11/2026-11-20-pydantic-ai-v2-71.md)
- [OpenAI Agents SDK v0.26.0 and v1.0.0-alpha.2](../../sources/2026/11/2026-11-24-openai-agents-sdk-v0-26.md)
- [Pydantic AI v2.74.0: computer use and CDP browser](../../sources/2026/11/2026-11-25-pydantic-ai-v2-74-computer-use.md)
- [Claude Code release 2.1.332](../../sources/2026/11/2026-11-25-claude-code-2-1-332.md)
- [Pydantic AI v2.76.0: mid-session tool updates](../../sources/2026/11/2026-11-27-pydantic-ai-v2-76-realtime-tools.md)
- [Pydantic AI v2.77.0: conversation stores and compaction](../../sources/2026/11/2026-11-30-pydantic-ai-v2-77-compaction-stores.md)
- [Claude Agent SDK (TypeScript) v0.3.333](../../sources/2026/12/2026-12-01-claude-agent-sdk-ts-0-3-333.md)
- [CrewAI 1.15.46](../../sources/2026/12/2026-12-01-crewai-1-15-46.md)
