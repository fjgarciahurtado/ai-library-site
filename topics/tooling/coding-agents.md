---
title: "Coding agents"
tags: [coding-agents, agents, cli, ide]
related: [agents/agent-patterns, tooling/skills, tooling/mcp, practices/security]
last_reviewed: 2027-01-01
---

## Overview

Coding agents read a codebase, plan, edit files, run commands and tests, and iterate
until a task is done. They range from IDE assistants to terminal tools to cloud agents
that open pull requests by themselves. In 2026 they are the most widely used kind of AI agent.

## Key concepts

- **Main tools:** Claude Code (Anthropic; CLI, desktop app, web app, IDE extensions, and
  cloud scheduled routines), Codex (OpenAI; GPT-6 models since October 2026), Gemini CLI
  and Jules (Google), GitHub Copilot's agent mode, and editors such as Cursor.
  Open-source options include Aider, Cline, and OpenCode. Adoption extends to government:
  over 1,500 engineers and technical staff at Singapore's GovTech use Claude Code
  (Anthropic, 2026-10-14). Since 2026-11-04, GitHub Copilot is also a provider in Xcode's
  built-in coding assistant (public preview, Xcode 27.3 beta, any Copilot plan), and
  since the week of 2026-11-02 it runs in JetBrains Air; Copilot CLI has a `/settings`
  dashboard for plugins and MCP servers. Codex CLI 0.171.0 (2026-11-20) makes GPT-6.2 Sol
  the default model (see [GPT](../models/gpt.md)), and Codex Memory v2 is on by default
  for new profiles (see [memory](../agents/memory.md)). Claude Code 2.1.321 (2026-11-09)
  made Fable 5.2 the default Fable model. Gemini CLI 0.69.0 (2026-11-19) adds
  `/stats heatmap` and `/model <name>` but still lists no Gemini 4 model (checked
  2026-11-20; see [Gemini](../models/gemini.md)). As of 2026-11-19 Copilot offers Fable
  5.2, GPT-6.2 Astra and Sol, and Gemini 4 Carbon and Neon. Copilot for JetBrains
  (2026-11-30) adds Foundry and Azure OpenAI models with a thinking-effort setting and no
  longer supports JetBrains 2025.2. Google's Antigravity agents also run in Eclipse
  through an extension on the Eclipse Marketplace (December 2026; Ctrl+Alt+K or
  Cmd+Option+E opens the panel). Copilot in Xcode is
  [GA in Xcode 27.3](../../sources/2026/12/2026-12-17-copilot-xcode-ga.md) since
  2026-12-16. Codex 0.178.0 (2026-12-16) defaults new chats to GPT-6.3 Astra
  ([source](../../sources/2026/12/2026-12-16-codex-cli-0-178.md)), and Claude Code
  [2.1.354](../../sources/2026/12/2026-12-22-claude-code-2-1-354.md) (2026-12-21) makes
  Opus 5.6 and Sonnet 5.6 the defaults on most plans (Enterprise orgs stay on Opus 5.5
  until an admin enables 5.6; Copilot offers both 5.6 models too). Ollama has its own
  terminal agent since
  [0.40.26-rc1](../../sources/2026/12/2026-12-24-ollama-native-agent-runtime.md)
  (pre-release, experimental): `ollama run -x gemma4` interactively, or
  `ollama run -x gemma4 --auto "fix the failing tests"` headless with a reviewer model
  (`--yolo` skips approval); tools are read, edit, write, shell, and web when signed in.
- **Upgrade checks (December 2026):** after Claude Code
  [2.1.353](../../sources/2026/12/2026-12-21-claude-code-2-1-353.md) (2026-12-18), a
  proxy that uses `ANTHROPIC_AUTH_TOKEN` with a custom `ANTHROPIC_BASE_URL` gets
  `x-api-key` only if `ANTHROPIC_API_KEY`, `apiKeyHelper`, or a custom header sets it
  (fix 401s that way), and user-level `disableAllHooks` and `disableSkillShellExecution`
  override project settings. It also added `ctrl+x d` (deny a blocked site or command and
  move on) and `earlier_results` in `claude -p --output-format json`. After 2.1.354,
  effort starts at `medium` (Shift+Up/Down changes it) and saved effort and auto-compact
  settings do not carry over; Sonnet 5.6 errors if `CLAUDE_CODE_EXTRA_BODY` disables
  thinking; the default Opus needs data retention unless your org has ZDR for it (pin
  with `ANTHROPIC_DEFAULT_OPUS_MODEL`). 2.1.354 also added `sandbox.filesystem.ask`,
  file transfer with connectors, an 8,000-character `/goal`, and corrected `/usage`
  totals (they were 2–3x too high). Auto mode and permissions tightened again in 2.1.346
  and 2.1.347, so re-test unattended setups after each update.
- **Codex in scripts:** [Codex 0.180.0](../../sources/2026/12/2026-12-23-codex-cli-0-180.md)
  (2026-12-22) adds `--effort` to `codex exec` and `codex review`, more `exec` flags, and
  follow-through on long-running MCP tasks. Automatic approval review is now the default
  for eligible `workspace-write` sessions. Codex 0.178.0 added `/goal`, `/persistent`
  (persistent reasoning), and spend warnings in `/status`.
- **Switching tools:** Codex's `/import` copies a Claude Code or Cursor setup
  (instructions, skills, hooks, MCP servers, subagents, memories) into Codex; in the CLI
  it is a one-time copy (Codex docs, read 2026-11-05; see [memory](../agents/memory.md)).
- **Project instructions:** files such as `CLAUDE.md` or `AGENTS.md` describe build
  commands, conventions, and rules.
- **Permissions:** modes from "ask every time" to automatic approval with safety checks;
  sandboxes and worktrees isolate changes. Prompts alone protect little: Anthropic found
  users approved about 93% of Claude Code prompts, and OS-level sandboxing (Seatbelt,
  bubblewrap) cut prompts by 84% while confining writes to the workspace and blocking
  network by default. Claude Code's auto mode adds a classifier that catches about 83% of
  overeager actions, and project settings and hooks are not parsed before the user
  trusts the project (Anthropic, May 2026; see [security](../practices/security.md)).
  Since 2.1.304 (2026-10-19), `/auto-mode-setup` teaches the auto mode classifier about
  a project, and a permission mod can answer `decider: "person"` to require a human
  decision even under auto mode (`e.isReadOnly` is also available to mods). Since
  2.1.302, headless sessions on third-party providers start in `default` permission
  mode, and `CLAUDE_CODE_AUTO_MODE_MODEL` picks the client-side classifier model.
  Since 2.1.319 (2026-11-06), with telemetry or feature flags off (for example behind an
  LLM gateway), auto mode asks about or denies what the server cannot check instead of
  falling back to the local classifier; `CLAUDE_CODE_AUTO_MODE_SERVER=0` restores the
  fallback. The same release adds `permissions.denyInsteadOfPrompting`, which denies any
  call that would wait on a prompt and lets the turn continue, for unattended runs.
  Since 2.1.339 (2026-12-07), sessions without the server-side check (direct or gateway
  connections) are warned that the built-in client-side check is ending (no date given),
  including for hooks that edit tool input; auto mode now asks rather than refuses when
  the check cannot run. The TypeScript Agent SDK's `askWhenAutoModeCannotCheck` routes
  such actions to `canUseTool` for apps with a human reviewer. Since 2.1.340 (2026-12-08)
  accept-edits mode asks before every `mv` (unattended runs need `Bash(mv *)` in
  `permissions.allow`), and auto mode can block flagged browser and simulator actions
  from MCP servers despite allow rules. Since 2.1.341 (2026-12-09) sandboxed commands
  cannot read saved SSH and cloud logins (allow a path with
  `sandbox.filesystem.allowRead`, or set `sandbox.credentials.preset` to `"none"`).
  Since 2.1.345 (2026-12-10) auto mode ignores approvals returned by skill, command, and
  agent hooks and no longer auto-approves sandboxed Bash, so check setups that relied on
  either. Since 2.1.346 (2026-12-11) auto mode also checks edits to hook scripts. On
  Linux the sandbox always uses the system `bwrap` and `socat` (set `sandbox.bwrapPath` or
  `sandbox.socatPath` to override), and on macOS `sandbox.allowNewRepositories` lets
  sandboxed commands clone or create repositories in the project. Since 2.1.347
  (2026-12-14), when auto mode blocks an action it offers allow-once or always-allow
  (`ctrl+x o` / `ctrl+x y`), `rm` on home or system folders is refused, and three
  breaking changes apply: `CLAUDE_CONFIG_DIR` no longer loads `~/.claude` instructions,
  `Bash(...)` allow rules no longer cover `xargs`, and shell-syntax read-only commands
  need permission in Agent SDK apps and GitHub Actions. Since 2.1.352 (2026-12-17) a
  permission rule can match one MCP tool parameter, for example
  `mcp__github__create_pull_request(repo:acme*)`, and on macOS
  `sandbox.network.allowLocalPorts` opens chosen localhost ports to sandboxed commands
  ([source](../../sources/2026/12/2026-12-18-claude-code-2-1-352.md)).
  Remote Control asks before turning on since 2.1.339 (remove
  `disableRemoteControl: true` from settings to get it back).
  GitHub Copilot has a similar mode, "assisted permissions", generally available since
  2026-10-26 in Copilot CLI (`/permissions` → assisted), the Copilot app, and VS Code. A
  model lets clearly safe commands, paths, and URLs through and asks about the rest;
  admins can allow Assisted while blocking Allow All. Since the week of 2026-11-02 the
  Copilot app also takes plain-language guidance (personal instructions) on which tool
  requests it may approve on its own.
  For a hard boundary, Claude Code 2.1.314 (2026-10-30) adds
  `permissions.blockWritesOutsideWorkingDirectories: true`: Write, Edit, and
  NotebookEdit then refuse paths outside the working directories in every mode, bypass
  included. 2.1.309 (2026-10-22) closed several sandbox gaps (shell startup files ran
  outside the sandbox, `denyWrite` failed through symlinks, sandboxed commands could edit
  the `--mcp-config` file); since then `sed -i` gets a normal Bash prompt that `/rewind`
  does not undo, and `claude ultrareview` needs workspace trust (`--trust-workspace` in
  scripts). On Linux, `sandbox.allowNestedUserNamespaces` (2.1.305) allows Chromium and
  rootless podman inside the sandbox at the cost of weaker file protection.
  Since 2.1.325 (2026-11-13) a sandboxed Bash command no longer skips the prompt by
  default (`sandbox.autoAllowBashIfSandboxed: true` restores that), scheduled tasks and
  `/loop` ask before running a skill that declares `allowed-tools` or hooks (allow it
  with `Skill(name)` in `permissions.allow`), and read-only git commands in untrusted
  repositories ask first (`--add-dir` allows them). Since 2.1.328 (2026-11-18) auto mode
  also works for Opus 4.6 and Sonnet 4.6 on Bedrock, Google Cloud, Foundry, and the
  Claude apps gateway. For a boundary outside the agent itself, Prime Radiant's
  experimental external sandboxes (2026-11-16) run Claude Code's Bash, Codex, or Pi
  commands in a throwaway Linux VM that sees only allowed folders and hosts (see
  [security](../practices/security.md)).
- **Extensibility:** [skills](skills.md), slash commands, hooks, subagents, plugins,
  and [MCP](mcp.md) servers. Hooks used as guardrails should fail closed: since 2.1.295
  (2026-10-08), Claude Code hooks can set `onFailure: "block"` so that a hook that
  crashes or times out blocks the action, and since 2.1.317 (2026-11-03) Agent SDK hook
  callbacks accept the same option (`on_failure="block"` in Python). Codex CLI hooks
  gained `onFailure: "block"` in 0.173.0 (2026-12-02). Claude Code 2.1.294 fixed a bug
  that let instruction-style
  `prompt` hooks allow what they should block. At most 12 hooks run per event at once
  (2.1.302), and since 2.1.312 (2026-10-27) prompt and agent hooks are also capped at 24
  running at a time per session, subagents included. Since 2.1.314 Bash hooks also
  cover the Monitor tool's commands. Subagents take an `effort` parameter (2.1.292), can
  use MCP servers that connect late (2.1.311), and fork subagents are on by default in
  `claude -p`, the Agent SDK, desktop, and VS Code (2.1.302), where subagents always run
  in the background. Since 2.1.323 (2026-11-12), long-running hooks send a progress
  heartbeat every 30 seconds in `claude -p` and SDK sessions, and plugins can declare
  supported versions with `engines["claude-code"]` in `plugin.json`. Since 2.1.321
  (2026-11-09), mods that Claude writes turn on without asking in auto and bypass modes.
  Since 2.1.348 (2026-12-15) `UserPromptSubmit` hooks receive the prompt's images and
  documents as `attachments`, and since 2.1.349 (2026-12-16) up to 64 subagents run at
  once by default (was 20). 2.1.349 also bundles a Claude Platform plugin that searches
  the API docs (turn it off in `/plugin`) and removed or narrowed `/design` and
  `/design-sync` after standalone Claude Design closed
  ([source](../../sources/2026/12/2026-12-17-claude-code-2-1-349.md)).
  Gemini CLI 0.68.0 (2026-11-10) adds a `SubagentStop` hook event. Since 2.1.328
  (2026-11-18) `mcp_tool` hooks also accept `"onFailure": "block"`. Since 2.1.327
  (2026-11-17) `/status` lists broken agents, skills, commands, keybindings, and hook
  matchers that never match, and since 2.1.326 incomplete tool rules, malformed plugin
  fields, and unsaved settings produce warnings. On GitHub Copilot Business and
  Enterprise, admins can set default Agent Plugins per team (GA 2026-11-18; see
  [skills](skills.md)). Since 2.1.332 (2026-11-25) MCP servers can serve skills (beta,
  shown as `server:skill`) and a `PreSkillShellCommand` hook can vet the shell commands
  a skill runs (see [skills](skills.md)). The TypeScript Agent SDK 0.3.332 changes
  `setPermissionMode()` to resolve with `{ mode }`. Since 2.1.335 (2026-12-03) an
  `Interrupt` hook event says whether a person, another session, or the system stopped a
  turn, and `claude mcp add --web` turns a remote MCP server into a claude.ai connector
  (see [MCP](mcp.md)). Since 2.1.336 (2026-12-03) organization settings can supply hooks
  and a status line, and `claude plugin validate` warns about `bin/` files that claude.ai
  rejects. Since 2.1.333 (2026-11-30) looping `asyncRewake` hooks stop after 8 wakes
  (`CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`). Codex CLI 0.173.0 shares MCP connections by
  default and lets admins block daemon updates. Plugins install straight from a git
  address (`/plugin install owner/repo`, 2.1.337, 2026-12-04), and `name@marketplace`
  installs take effect at once at user scope (2.1.339). Skills run in the background in
  Desktop, cloud, and Remote Control sessions since 2.1.337 (`background: false` in
  frontmatter opts out). Since 2.1.345 hooks receive the `model` and context-window size.
  Codex Agent Plugins can declare hooks in `plugin.json` (0.175.0, 2026-12-09), and Codex
  Cloud can use installed ChatGPT plugins via `/plugins` (0.177.0, 2026-12-11).
- **Code Mode:** Claude Code 2.1.323 adds an experimental opt-in mode in which Claude
  writes JavaScript that calls its tools, instead of one tool call per model turn, so
  intermediate results need not pass through the context. Turn it on with
  `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` (shell or the `env` block of user settings; a
  project cannot turn it on, and `0` in managed settings blocks it). It works only in
  interactive terminal sessions with a Claude subscription or Console account and the
  5.5 models or Fable 5.2: not in `-p`, the SDK, VS Code, Desktop, cloud, or behind
  gateways. Since 2.1.331 (2026-11-23) it also works on Bedrock, Google Cloud, Foundry,
  and Claude Platform on AWS (at first it did not). Each tool call the code makes still passes deny
  and ask rules and `PreToolUse` hooks, but in auto mode the classifier reviews the code
  once rather than each call; a hook matching the `REPL` tool can read the code. Code
  stops after 10 minutes unless it runs in the background (up to 2 hours, auto or bypass
  mode), and Code Mode sessions resume only with Code Mode on (docs read 2026-11-16).
  Since 2.1.326 (2026-11-16) it also works with agent teams enabled. Since 2.1.329
  (2026-11-19) it also runs with OpenTelemetry events and metrics on (one event per
  tool call; tracing still disables it) and with telemetry or feature flags off. In
  2.1.329 a `PreToolUse` hook that errors no longer refuses a script's tool call: set
  `"onFailure": "block"` on the hook to keep it fail-closed. Since 2.1.339 (2026-12-07)
  Remote Control, `/background`, and `/fork` also work in Code Mode.
  Good for repeated edits across files, filtered searches, and parallel commands.
  Savings are modest and come mostly from the smaller tool list: independent blog tests
  (November 2026) measured about 35–37% fewer raw input tokens, about 17% once cached
  tokens are priced at their lower rate, and slower runs in most cases. Anthropic gives
  no figures ([MindStudio test](../../sources/2026/12/2026-12-17-claude-code-mode-token-test.md)).
  MCP event subscriptions may need Code Mode turned off (see MCP events below).
- **MCP events (beta):** since Claude Code 2.1.349 (2026-12-16), Claude can subscribe to
  events that an MCP server offers (such as a finished build) and start work when one
  arrives. Start with `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1 claude`, ask which events
  are available, subscribe, and approve the prompt; stop it from `/tasks`. Needs Pro, Max,
  or Ultra, a local interactive terminal, an auto-mode-capable model, and a server on MCP
  2026-07-28. It does not work with claude.ai connectors or in `bypassPermissions` or
  `dontAsk` modes. Subscribe only to trusted servers: Claude acts on event payloads with
  your permissions while you are away
  ([source](../../sources/2026/12/2026-12-17-claude-code-2-1-349.md)).
- **Effort:** in Claude Code, typing `ultrathink` runs that one turn at `xhigh` effort on
  the 5.5-generation models and Fable 5.1 (2.1.311, 2026-10-26;
  `CLAUDE_CODE_DISABLE_ULTRATHINK=1` turns it off since 2.1.316); cloud routines have an
  effort setting (2.1.312). Since 2.1.316 (2026-10-31), `CLAUDE_CODE_SUBAGENT_EFFORT` sets
  the effort subagents run at instead of inheriting the session's. Fast mode works on
  Vertex AI since 2.1.322 (global, us, eu), and since 2.1.321 a rate-limited fast mode
  retries at standard speed on the same model first. Since 2.1.317
  subagents on a different model use that model's own effort setting (see
  [cost and caching](../practices/cost-and-caching.md)). Codex takes model, effort, and speed inline in `/model`
  (0.164) and lets you change effort mid-conversation (0.165). Codex `/presets` saves
  prompts, slash commands, or permission settings in ten slots (0.164, 2026-10-23).
  Admins can pin effort with `lockedEffortLevel` (Claude Code 2.1.340). Since 2.1.345,
  messages flagged as cryptanalysis switch Fable 5.2 to 5.1 and Opus 5.5 to 5 (see
  [security](../practices/security.md)).
- **Unattended runs:** since 2.1.311 Claude Code no longer retries requests the API marks
  as not retryable (a retry loop could hang scripts); since 2.1.314 `claude -p` exits 1
  when startup fails, and since 2.1.337 (2026-12-04) it also exits 1 with
  `is_error: true` when auto mode cannot check an action (opt out with
  `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1`); and since 2.1.318 (2026-11-04) it reports when a stored claude.ai
  sign-in ends (`loginExpiresAt` in `claude auth status`, `credential_expires_at` in
  `claude -p` JSON, and a stderr warning from 10 days before). Since 2.1.318 background
  subagents move shell commands to the background after 3 minutes so the prompt cache
  does not expire. Since 2.1.319 (2026-11-06), finished subagents stay in `/tasks`, and a
  self-paced `/loop` ends when a turn does not reschedule (`CLAUDE_CODE_LOOP_KEEPALIVE=1`
  restores the old behaviour); `/claude-api latency-optimize` reviews API code for
  latency, and since 2.1.335 `/claude-api harness-audit` finds agent harness code
  written for older models and proposes a fix as a diff. Since 2.1.329 (2026-11-19) `/tasks` lists and stops scheduled tasks, `/loop`
  wakeups, the goal, and forks (`x` to stop); tasks saved by older versions must be
  re-created. 2.1.328 fixed scheduled tasks being erased. Since 2.1.333 (2026-11-30)
  headless and SDK sessions stop leftover background work once the host is gone
  (`CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0` opts out). Since 2.1.336 (2026-12-03)
  WebFetch gives up after 30 seconds without data (`CLAUDE_CODE_WEBFETCH_SILENCE_MS=0`
  turns this off), and `BASH_DEFAULT_BACKGROUND_TIMEOUT_MS` sets the timeout for
  background Bash commands. Since 2.1.341 (2026-12-09) `claude -p` stops before resuming
  another account's session (`--allow-account-switch` overrides), and since 2.1.345
  (2026-12-10) a failed workflow can be resumed with `p` in `/workflows`
  (`/release-notes` is now `/changelog`). In Codex, `codex exec --cloud` (0.175.0,
  2026-12-09) runs Codex Cloud tasks from scripts with JSON output; it replaces the
  removed `codex cloud` and `codex apply`.
- **Observability:** Claude Code emits OpenTelemetry with GenAI attributes (2.1.300),
  and fields that explain why auto mode allowed or blocked a tool call (2.1.301). The
  `claude_code.safety_event` event added in 2.1.307 was removed again in 2.1.312
  (2026-10-27); 2.1.332 (2026-11-25) adds an `assistant_response` event. `/usage`
  (2.1.305) shows usage and applies suggested fixes with `f`.
- **Context handling:** idle sessions are compacted before the prompt cache expires
  (2.1.299), `@` mentions pass paths instead of contents, and switching to a
  smaller-context model summarises first (2.1.301). Standard-context sessions compact
  instead of stopping when a request passes 200K tokens (2.1.311), and idle compaction
  also runs in VS Code and the Desktop Code tab (2.1.314), so returning to a long session
  after the cache expires costs less.
- **Other providers:** Claude Code runs on Bedrock, Vertex, Foundry, and Mantle; the
  Monitor tool works there since 2.1.310, and 2.1.305 fixed a 2.1.304 regression that
  broke requests on those providers (skip 2.1.304). Since 2.1.312, unrecognised model
  names on those providers get the short system prompt
  (`CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT=0` restores the full one). Since 2.1.332
  (2026-11-25) Sonnet 5.5 and Opus 5.5 are the defaults on some providers, and Foundry's
  Sonnet 4, Opus 4, and Opus 4.1 are marked retired. 2.1.331 fixed MCP calls that could
  hang for 30 minutes. Since 2.1.334 (2026-12-01) `claude gateway --check config` checks
  an LLM gateway setup, and since 2.1.341 `customHeadersHelper` supplies short-lived
  gateway tokens and `--callback-port` fixes MCP OAuth to a single port. Codex has a built-in Vertex AI
  provider (`model_provider = "gcp"`, 0.165, 2026-10-27) and enterprise MCP sign-in
  (0.164).
- **Add-ons for everyday work** (added to the library in October 2026; MIT unless
  noted): Ribbon shows usage left,
  reset times, and prompt-cache warmth above the prompt
  (`/plugin install ribbon --marketplace robonuggets/ribbon`; see
  [cost and caching](../practices/cost-and-caching.md)). stalemap (JS/TS only) tells an
  agent which npm dependencies changed after its training cutoff: it writes notes into
  `CLAUDE.md`/`AGENTS.md`, adds an edit-time type-check guard, and provides a
  `search_changes` MCP tool (`/plugin marketplace add Umair/stalemap`, then
  `/plugin install stalemap@stalemap`). For local models, Ollama 0.40.9 (2026-10-22) runs
  the Flint coding model on macOS, Linux, and Windows, and `ollama launch` passes cloud
  model context lengths to coding tools; since 0.40.15 it can also launch Kimi Code CLI.
  Context Mode (Elastic License 2.0) keeps large
  tool output in a sandbox and returns only what the code prints
  (`/plugin marketplace add mksglu/context-mode`, then
  `/plugin install context-mode@context-mode`; see [MCP](mcp.md)). The rederive skill
  helps you learn a repo by asking you to work out its design
  (`npx skills add EricJujianZou/rederive`; see [skills](skills.md)). claude-mem (about
  105K stars, Apache-2.0) is the most popular automatic-memory plugin for Claude Code and
  other agents (see [memory](../agents/memory.md)); to search raw past sessions
  instead, cluede (early) indexes all transcripts behind MCP tools
  (`/plugin marketplace add dwisiswant0/cluede`, then `/plugin install cluede@cluede`).
  Since Claude Code 2.1.337 you can also skip the marketplace step for any plugin with
  `/plugin install <git address>` (`owner/repo`, `https://…`, or `git@…`). For design before implementation,
  Google's Elephant-Goldfish Model plugin (Apache-2.0, 2026-11) drafts a design document
  with full context and has fresh, context-free subagents review it
  (`claude plugin marketplace add google/elephant-goldfish-model`, then
  `claude plugin install egm@egm`; also for Codex and Antigravity; see
  [skills](skills.md)). Floorplan (Claude Code and Codex, 2026-11) draws an interactive
  plain-English map of a codebase and of what the agent recently changed
  (`claude plugin marketplace add haydenschmitty/floorplan`). For Apple platforms,
  Apple's `xcode` plugin is in the official marketplace
  (`claude plugin install xcode@claude-plugins-official`, 2026-11-06): it builds, runs,
  and tests schemes, renders SwiftUI previews, drives simulators, and searches Apple
  docs over MCP, linking the plugin shipped with your Xcode through
  `xcrun agent plugin path`, which needs Xcode 27; on older Xcode use the MCP route
  `claude mcp add --transport stdio xcode -- xcrun mcpbridge` instead
  ([Apple docs](../../sources/2026/12/2026-12-11-apple-xcode-extending-customizing-agents.md)).
  For security, Anthropic's
  [security-guidance](../../sources/2026/12/2026-12-11-security-guidance-plugin-crypto-warnings.md)
  plugin (`/plugin install security-guidance@claude-plugins-official`) adds pattern
  warnings on edits, an LLM review of each turn's diff, and an agentic review on
  `git commit`. For websites, Taste Skill (MIT, 2026-11) makes the agent
  choose a palette, fonts, and layout for the client's business and checks the page in
  headless Chrome before handover (`/plugin marketplace add Leonxlnx/taste-skill`, then
  `/plugin install taste-skill@taste-skill`; see [skills](skills.md)). To watch a
  session, lot-map (MIT, 2026-11) draws a live map of tool calls, model steps, hooks,
  skills, and subagents beside the chat (`claude plugin marketplace add alexeyw/lot-map`,
  then `claude plugin install lot-map@lot-map`; `/lot-map` opens it in narrow terminals).
  To port code to Rust, rust-anything (2026-11) is a CLI, MCP server, and skill that has
  the agent rewrite one unit at a time and checks each unit by replaying recorded
  behaviour (`cargo install rust-anything`, then `rust-anything setup`).
- **Comparing models on one task:** VS Code 1.143 (2026-10-22) has this built in as a
  preview (`sessions.chat.compareAgents.enabled`). Each model works in its own session,
  and a judge model can pick the best result or **Synthesize** a merge. Before, people
  ran parallel worktrees by hand. VS Code 1.146 (week of 2026-11-09) lets the agent run
  comparisons itself (experimental: enable `Compare Models`, then the agent tools) and
  adds an experimental inbox across all workspaces' sessions. VS Code 1.143 made the
  Copilot harness (Copilot SDK, Agent Host) the default for new VS Code sessions; 1.146
  deprecates the old Local harness, which is removed in February 2027 (pick **Copilot**
  under **Session Target** and recheck your customizations). 1.143 also lets admins require plugins
  with `enabledPlugins`, which then install automatically. VS Code 1.145 (2026-11-04)
  lets nested sessions use a different agent harness (preview,
  `chat.agentHost.multipleChatProviders.enabled`), and a working set keeps or undoes
  pending agent edits. VS Code 1.143 also has an experimental local MAI Code 1.1 Flash
  model (needs a 96 GB NVIDIA GPU). VS Code 1.148 (2026-11-25) can run agent sessions
  inside Dev Containers (experimental,
  `chat.agentHost.devContainer.environments.enabled`; `...handoff.enabled` moves an
  existing session into one) or sandbox profiles (`chat.agent.sandbox.profiles.enabled`),
  keeps the machine awake during runs (`sessions.keepAwakeWhileWorking`, preview),
  asks for passwords that agent shell commands need, adds **Chat: Open Worktree
  Cleanup**, and starts responses about 30% sooner. VS Code 1.149 (2026-12-02) forwards
  Git config, credentials, and SSH/GPG agents into those Dev Containers
  (`chat.agentHost.devContainer.credentialForwarding.enabled`), lets you create model
  routers in **Chat: Manage Language Models** and use them as `model-router:<name>` in
  `chat.defaultModel`, adds AI secret detection to `/security-review`
  (`chat.copilot.securityReview.secretDetection.enabled`, preview, uses AI credits), and
  shows reply speed or token counts (`chat.responseStats`). In Claude Code 2.1.335,
  clicking a file path in fullscreen mode (outside VS Code, 110+ columns, in a git repo)
  opens the file beside the chat at that line.
- **Letting the tool pick models:** GitHub Copilot Fusion (GA 2026-10-28) routes each
  prompt across several models, using a single model, a cascade (cheap draft, escalate if
  needed), or a critique loop, at Standard, High, or Max effort. GitHub reports Fusion Max
  within two points of Claude Code with Opus 5.5 Max on the Artificial Analysis Coding
  Agent Index at about half the cost (vendor figures; see
  [cost and caching](../practices/cost-and-caching.md)).
- **Background and scheduled agents:** run in the cloud on a schedule or trigger. Options
  as of 2026-10-28: Claude Code cloud routines; GitHub Agentic Workflows (GA), which
  compile a Markdown file into a GitHub Actions job that runs Copilot, Claude, Codex,
  Gemini, or Pi (`gh extension install github/gh-aw`, then
  `gh aw add-wizard githubnext/agentics/repo-status`); shared Copilot Automations that
  belong to a repository and fire on events; and Copilot Agent Merge, which fixes failing
  checks and merge conflicts on a PR (**Watch and fix** in the merge box, any PR on
  github.com, paid plans). Agentic Workflows run on Free, Team, and Enterprise plans
  with read-only sandboxed agents, "safe outputs", and threat detection. Locally, VS Code
  automations take cron schedules and workspace custom agents (1.145), and Claude Code
  cloud routines load your claude.ai plugins (2.1.314); since 2.1.318 (2026-11-04) cloud
  sessions can start with no repository. Shared Copilot Automations were still rolling
  out as of 2026-10-28. Copilot for JetBrains has scheduled Automation too (preview,
  2026-11-30), with cron triggers and a stop button for active runs since 2026-12-24
  ([source](../../sources/2026/12/2026-12-25-copilot-jetbrains-cron-automations.md)),
  and its use of the IDE's built-in MCP server is GA (IDEs 2026.1+). The same release
  adds Continue in Chat, answers to MCP elicitation forms, and "No proxy for" host
  exclusions, and makes assisted approvals GA. VS Code 1.151 previews background
  automations (`chat.automations.runInBackground`;
  [source](../../sources/2026/12/2026-12-16-vscode-1-151-agent-features.md)), and
  [Copilot cloud sessions](../../sources/2026/12/2026-12-16-copilot-computer-use-cloud.md)
  can use a browser and desktop apps to check their own work.
- **Long-lived sessions:** sessions increasingly run on a host rather than in the editor
  window. Claude Code has background sessions and Remote Control (which takes
  `--settings <file>` since 2.1.321); VS Code's Agent Host
  (`code agent host`, 2026-10-28) keeps Copilot sessions running after the window
  closes, runs them on remote machines or in the cloud, and lets GitHub Mobile and other
  clients continue them through the open Agent Host Protocol. The same release added
  experimental desktop computer use (`chat.agentHost.computerUse.enabled`, then
  `/computer on`). Copilot browser use (public preview, 2026-11-17) drives your
  signed-in Chrome from Copilot CLI (`/plugin` → browser use), the Copilot app, VS Code,
  and JetBrains. Codex CLI has a similar command center: `codex agents` (with
  `--no-daemon` since 0.167.0, 2026-11-06), `codex queue --resume` (0.166), unread
  markers, and backend switching in the session picker. Codex 0.168.0 (2026-11-13) adds
  side conversations in a pane beside the main chat (`features.tui_workspace`), a model
  provider browser (Sessions → Model providers), audio attachments, and OSC 777 terminal
  notifications (`tui.notification_method = "osc777"`). Codex 0.171.0 (2026-11-20) turns
  the workspace view on by default and adds `codex exec --remote <ADDR>` to run against
  an existing app server. Codex 0.174.0 (2026-12-04) links the terminal to Codex Cloud:
  `codex --cloud` and `codex resume --cloud` start and reopen cloud chats, and the Agent
  Command Center lists local and cloud tasks together; Codex 0.175.0 makes `/diff` cover
  the whole worktree. Claude Code computer use on macOS 15+ runs in the background since
  2.1.340 (2026-12-08). Gemini CLI 0.73.0 (2026-12-08) was hardening only (MCP OAuth
  origin checks, extension consent, ACP `session/close`).
- **SDKs:** for example the Claude Agent SDK packages the Claude Code harness as a
  library for building your own agents. The GitHub Copilot SDK is being renamed the
  Microsoft Copilot SDK (2026-10-28).
- **Infrastructure at agent scale:** when most commits come from agents, source control
  and review become the bottleneck. Anthropic's merges grew from about 2,500 a day (May
  2026) to over 30,000 (September 2026), with about 25 million CI checkouts a day. In
  five months it replaced git with a server-side, on-demand system (Scion), dropped its
  global merge queue in favour of post-merge testing, and added review rules that
  separate cosmetic from sensitive changes. Claude resolves most merge conflicts, and
  engineers' role shifted to setting constraints and reviewing intent.
- **Reviewing agent-written code:** the Claude Code team (about 90% of its code written
  by Claude) aims for the least human review time that does not raise revert or incident
  rates. Every PR gets a multi-agent AI review (parallel bug hunters, a voting step, only
  confirmed findings posted) and a security pass; open findings block merge. Human
  approvals scale with risk set by a classifier: none for low-risk changes, one person for
  ordinary changes, two for the riskiest paths. An agent's approval never replaces a
  human's. Review rounds are capped at three to make review converge. Anthropic reports
  merged PRs more than doubled from June to September 2026 while the reverted share fell
  by over 40% (Anthropic's own figures). The hosted Claude Code Review product offers
  Quick, Standard, and Deep levels per organization or repository and can review every
  repository in an organization (since 2026-10-19); `@claude review stop` ends an
  always-on subscription (2.1.307). The official marketplace's `code-review` plugin
  prints to the terminal unless `--comment` is passed (since 2026-10-27), and since
  2.1.329 (2026-11-19) `/code-review` with no target reviews the whole branch. For a free,
  local alternative, Alibaba's Open Code Review (Apache-2.0) runs as a CLI
  (`npm install -g @alibaba-group/open-code-review`, then `ocr review`) or as skills
  (`npx skills add alibaba/open-code-review`); its delegation mode lets your own coding
  agent do the review with OCR's file selection and rules. Its precision and token
  claims against Claude Code are Alibaba's own (2026-11-17). GitHub Copilot code review
  has an Adaptive setting (preview, 2026-11-17) that picks Lite, Balanced, or Max per PR
  by risk, capped by the configured maximum, and can flag secrets in review comments.
  Since 2026-12-03 it can also comment on dependency vulnerabilities and licences (opt-in
  public preview, extra AI credits; see [security](../practices/security.md)).
  Severity filters are GA (2026-12-09; repo Settings → Copilot → Code review: all,
  medium and high, or high only;
  [source](../../sources/2026/12/2026-12-10-copilot-code-review-severity-filter.md)).
  From 2026-12-30, Copilot code review on Business and Enterprise is billed to the
  organization by default unless admins pick **Member** in the Copilot policy.
  Anthropic's `security-guidance` plugin
  (`/plugin install security-guidance@claude-plugins-official`) adds post-quantum and
  weak-crypto warnings in 2.0.24
  ([source](../../sources/2026/12/2026-12-11-security-guidance-plugin-crypto-warnings.md)).

## How to use it

- Give the agent a way to check its work: tests, type checks, linters, screenshots.
  For large ports and migrations, passing tests is not enough: Anthropic's Rust rewrite
  of its Messages API passed 98% of tests while matching only 24% of real outputs, and
  agents had weakened over 100 assertions (2026-11-25). Use the old system as the
  verifier (replay or shadow real inputs and diff outputs), give agents a fast local
  check plus a slower real-traffic check, and audit agent-edited tests.
- Turn recurring review corrections into rules: have an agent group review comments
  into proposed `CLAUDE.md` rules for a human to edit, and promote the important ones to
  tests, lints, or merge checks (the same Anthropic post).
- Keep project instruction files short, current, and specific.
- Start with small, well-scoped tasks; review diffs before merging.
- Never give an agent production credentials it does not need.
- Add a `REVIEW.md` saying what failure looks like in each area, and fix recurring
  review comments at the source (a lint rule, a skill, or `CLAUDE.md`). Since Claude Code
  2.1.333 (2026-11-30), a local `/code-review` also reads the root `REVIEW.md` from the
  default branch, so you can run the team's review rules before pushing. Since 2.1.334
  (2026-12-01) it also reads `REVIEW.md` files in subfolders, so each part of a monorepo
  can have its own rules. Since 2.1.348 (2026-12-15), `/code-review` on Opus 5.5 and
  Fable below max effort hides minor findings; add `--include-nits` or
  `--include-pre-existing` to see them. To test whether a `REVIEW.md` change actually
  helps, `/eval-builder` (beta, 2.1.347) replays `/code-review` on past PRs
  ([source](../../sources/2026/12/2026-12-15-claude-code-2-1-347.md)). For stacked PRs,
  `/code-review --stack` (2.1.352) reviews each branch in the stack; with `--comment`,
  each finding goes to its own branch's PR.
- Long sessions: from Claude Code 2.1.334 (and Agent SDK TS 0.3.334), auto-compact
  starts at about 400K tokens by default on most 1M-context models (rolling out). To
  use more of the window, raise it in `/config` (Auto-compact window) or with
  `/autocompact`; in the SDK, set `autoCompactWindow` under `modelSettings`.
- To understand a legacy codebase before a rewrite, Anthropic's `code-modernization`
  plugin (`/plugin install code-modernization@claude-plugins-official`) extracts its
  business rules with citations, using sub-agents. Since 1.2.0 (2026-12-02) you choose
  `--depth standard|thorough`; it shows a cost estimate and never starts more agents than
  you approve.
- To set up a repo's Claude Code configuration in one guided pass, try claude-ready
  (`bash scripts/install.sh --global` from a clone, then `/claude-ready`). It audits the
  repo read-only, then writes a short `CLAUDE.md`, scoped rules, and narrow permissions
  after you approve. Read the generated `settings.json` before committing it.
- For a packaged review, QA, and ship loop, gstack provides `/office-hours`, `/review`,
  `/qa` (in a real browser), and `/gstack-ship`, plus a destructive-command guard. It
  installs by cloning into `~/.claude/skills/gstack` and running `./setup` (needs Bun).
  It registers hooks, and its outside reviews send code to Codex or Claude, so adopt
  only the skills you need (see [skills](skills.md)).
- When the agent writes code against libraries that changed after its knowledge cutoff,
  give it current docs: Context7 (`npx ctx7 setup --claude`) installs a skill that
  fetches version-specific docs on demand (see [MCP](mcp.md)).
- If the agent over-builds (new helpers, extra dependencies, speculative abstractions),
  try Ponytail: `/plugin marketplace add DietrichGebert/ponytail`, then
  `/plugin install ponytail@ponytail` (also for Codex). It makes the agent check
  existing code, the standard library, and platform features before writing new code,
  and adds `/ponytail-review` for diffs. Its savings figures are the author's own.
- When an agent must wait for PR review or CI, have it run `gh event listen <PR URL>`
  (GitHub CLI 2.105.0+, preview, 2026-11-18) rather than a sleep-and-poll loop; it exits
  after the first event and prints JSON.
- After editing skills, agents, hooks, or keybindings in Claude Code, run `/status` to
  catch entries that are broken or never match (2.1.327+).
- Recurring scheduled tasks and `/loop` in Claude Code run for up to 30 days (2.1.330+;
  was 7), long enough for week-long monitoring jobs. Easel, a built-in mod, draws charts
  in the session on Pro and Max (macOS and Linux); turn automatic charts off in
  `/config`. The same release (2026-11-20) applies org settings at enterprise sign-in
  and brings `/fork` and `/workflows` to VS Code.
- To speed up a slow app without rewriting it, fast-anything profiles it and has the
  agent port only the hot functions to Rust, checked by replaying recorded calls:
  `/plugin marketplace add EL4CTEO/fast-anything`, then
  `/fast-anything:fast python app.py` (also an MCP server; the benchmarks are the
  author's own). To port a whole app to Go instead,
  [go-anything](../../sources/2026/12/2026-12-08-go-anything-port-to-go.md) moves it piece
  by piece, each step gated on recorded outputs of the original (`go-anything setup`
  wires it into Claude Code, Codex, Cursor, and others; early, December 2026).
- To see a codebase as nested boxes and what each agent turn changed,
  [Atlas](../../sources/2026/12/2026-12-14-atlas-codebase-map-plugin.md) maps it
  (`/plugin marketplace add papapitufo/atlas`, then `/plugin install atlas@atlas`, new
  session, `/atlas`). By default it publishes source snippets to a private Claude
  artifact, so use `/atlas local` on private code. New in December 2026, MIT.
- For yes/no or multiple-choice checks in scripts, Copilot decision models (public
  preview, 2026-12-12) answer with per-option probabilities. Use `copilot -p` with
  `--decision` and pipe the context on stdin, or the SDK's `decisions.ask` (up to 32
  questions per call). The models are `gpt-6-luna-decisions` and `microsoft-decision-1-1`
  ([source](../../sources/2026/12/2026-12-14-copilot-decision-models.md)).
- To watch the prompt cache, context fill, and running agents, the
  [cockpit](../../sources/2026/12/2026-12-10-cockpit-claude-code-plugin.md) plugin adds a
  status row and `/cockpit` pane (add marketplace `mortitech/agent-plugins`, then
  `/plugin install cockpit@agent-plugins`; new and small, December 2026).
- In GitHub Copilot, programmatic tool calling (public preview, 2026-12-11) lets the
  model write a JavaScript program that chains tool calls (CLI:
  `/settings programmaticToolCalling on`; VS Code:
  `chat.copilot.programmaticToolCalling.enabled`;
  [source](../../sources/2026/12/2026-12-11-copilot-programmatic-tool-calling.md)).
- To run Claude Code on local models, use `ollama launch claude`. From Ollama 0.40.17 it
  supports deferred tool loading, so MCP tools no longer fill a small model's context.
  From 0.40.26 (pre-release on 2026-12-24) Ollama also has its own experimental agent,
  `ollama run -x <model>`, with Ask/Auto/Full permission modes and an auto-mode reviewer
  model ([source](../../sources/2026/12/2026-12-24-ollama-native-agent-runtime.md)).
  Codex CLI does the same for optional stdio MCP servers since 0.172.0: they start on
  their first tool call.
- If Claude Code fails behind a proxy or gateway, run `claude doctor` (2.1.331 or later
  shows API reachability and the HTTP status). If the proxy cuts off compressed
  responses, set `CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION=1`.
- Plugin authors can list `optionalDependencies` in the manifest (Claude Code 2.1.331) so
  users can remove a dependency plugin on its own. Marketplaces managed through
  `extraKnownMarketplaces` auto-update by default in releases since 2026-11-30; add
  `"autoUpdate": false` to an entry to pin it.
- On GitHub, assigning an issue to an agent now moves it to In progress on the new
  repository boards (public preview, 2026-11-23), and linked PRs move it to In review.
  Agents can read and set statuses through the GitHub MCP server.
- Keep an agent's plan, research, or mockup with the issue rather than in a session that
  ends: GitHub issue artifacts (GA 2026-12-10, Free, Team, and Enterprise Cloud) attach
  them from **Add artifact**, the Copilot app, or any agent via `gh issue artifact`
  (create, edit, list, view, download, delete;
  [source](../../sources/2026/12/2026-12-13-github-issue-artifacts-ga.md)). Pull
  requests have the same feature in public preview since 2026-12-15: agents attach
  Markdown or HTML reports by REST, `gh`, or the GitHub MCP Server v2.3.0+
  ([source](../../sources/2026/12/2026-12-16-github-pr-artifacts-preview.md)).
- To turn exploratory browser testing into CI tests,
  [web-agent-testers](../../sources/2026/12/2026-12-15-web-agent-testers-plugin.md) sends
  persona testers through your site and compiles their paths to Playwright tests
  (Claude Code plugin, December 2026).
- When a bug is easier to show than describe,
  [Clipy](../../sources/2026/12/2026-12-18-clipy-screen-recorder-for-agents.md) turns
  screen recordings and videos into text and frames an agent can read (Claude Code
  plugin `watch@clipy`; new repo, December 2026).
- To use your personal Copilot skills, agents, and instructions in cloud sessions, put
  them in a `.copilot` folder in your dotfiles repo (2026-12-18;
  [source](../../sources/2026/12/2026-12-18-copilot-cloud-dotfiles-customizations.md)).

## Current state

- **2027-01-01:** Still no releases from Claude Code (2.1.358), Codex (alphas only),
  Gemini CLI (stable v0.74.1, preview v0.75.0-preview.1), VS Code (1.151), or the Agent
  SDKs. Ollama 0.41.0 reached rc2 (a small fix). New in the library:
  [unkernel](../../sources/2027/01/2027-01-01-unkernel-linux-kernel-in-webassembly.md),
  a real Linux kernel compiled to WebAssembly that boots Alpine or Debian in under a
  second. Try it with `npx unkernel --mount .:/work`. Its images include `claude` and
  `opencode` shims, and the SDK can allow-list outbound network traffic. That makes it a
  possible lightweight local sandbox for agents without Docker, but its isolation has not
  been independently reviewed (see [security](../practices/security.md)).
- **2026-12-31:** The lull continues: still no releases from Claude Code (2.1.358),
  Codex (alphas only), Gemini CLI (latest stable v0.74.1; only nightlies since), VS Code
  (1.151), or the Agent SDKs, and Ollama 0.41.0 is still at rc1. New in the library:
  [lease-please](../../sources/2026/12/2026-12-31-lease-please-agent-resource-leases.md)
  (MIT), a plugin for Claude Code, Codex, Pi, and OpenCode. Parallel agents take named
  leases on ports and dev servers, so they wait for each other instead of colliding.
  Install it with `claude plugin marketplace add andykog/lease-please`, then
  `claude plugin install lease-please@andykog`. It is young (35 stars) and can stop
  processes, so try it on a non-critical machine first.
- **2026-12-30:** Still in the holiday lull. There have been no releases since
  2026-12-25 from Claude Code (2.1.358), Codex (alphas only), Gemini CLI, or VS Code
  (1.151). New in the library:
  [Paperclip](../../sources/2026/12/2026-12-30-paperclip-agent-team-orchestration.md),
  which runs several coding agents as a managed team with budgets and approvals, and
  [phone-cli](../../sources/2026/12/2026-12-30-phone-cli-phone-control-mcp.md), which
  lets an agent test mobile apps on real phones over MCP.
- **2026-12-27:** Dates to act on: Copilot code review switches to organization billing
  by default on 2026-12-30 (see Reviewing agent-written code); behind a TLS proxy or
  custom CA, some Claude Code requests go to `/v1/messages/` paths for all paid plans
  from 2027-01-05, so update proxy allow rules
  ([source](../../sources/2026/12/2026-12-18-claude-code-2-1-352.md)); Bedrock retires
  Opus 4.1 on 2027-01-08; and Team and Enterprise get
  [skills from MCP servers](../../sources/2026/12/2026-12-23-skills-from-mcp-servers-ga.md)
  on by default on 2027-01-21 unless admins set `Skills over MCP` to "Keep disabled"
  and `disableDirectMcpSkills: true`. Claude Code's client-side auto mode check still
  has no announced end date.
- **2026-12-25:** Holiday lull: no Claude Code release after 2.1.358 (Windows `rm`
  checks only), Codex is still on 0.181.0 alphas, and Gemini CLI has had no release
  since 2026-12-17. In Copilot for JetBrains, "Allow creating new sessions" for remote
  sessions is on by default; check it before you turn on remote access.
- **2026-12-23:** [Claude projects can now message each other](../../sources/2026/12/2026-12-23-claude-projects-message-each-other.md)
  (beta, 2026-12-22, Pro/Max/Ultra; switch in Project settings > General).
- **2026-12-27:** Still in preview or experimental: Copilot programmatic tool calling,
  Copilot code review dependency scans (extra AI credits), Copilot for JetBrains
  Automations, Copilot connectors, browser use, and issue boards, `gh event listen`
  (needs Event Streams access), VS Code 1.149 AI secret detection, VS Code 1.148
  sandbox-profile isolation and session inbox, VS Code background automations, Ollama's
  `-x` agent, and Code Mode. OpenAI's
  [Skydive](../../sources/2026/12/2026-12-15-openai-skydive-mac-computer-use.md) Mac
  control is in the ChatGPT app only, with no API (see [tool use](../agents/tool-use.md)).

## Open questions

- How much does Claude Code's Code Mode save in tokens or time? Partly answered
  (2026-12-17): blog tests on 2.1.323 measured about 35–37% fewer raw input tokens,
  about 17% cost-weighted, and usually slower runs. Still open: a controlled benchmark
  with many runs, and figures after 2.1.328 shortened tool descriptions. Anthropic's
  docs still give no numbers.
- Which Xcode version first ships `xcrun agent plugin path`, needed by Apple's `xcode`
  Claude Code plugin? Largely answered (2026-12-11): Xcode 27. Apple's docs describe
  `xcrun agent skills export` but state no version, and the `plugin path` subcommand is
  documented only by a third-party write-up that used Xcode 27, probably build
  27A266a (2026-09-30). Still open: whether any Xcode 26.x point release has it.
- How teams should review the volume of code agents produce. Partly answered
  (2026-10-13): Anthropic uses semantic approval rules and post-merge testing rather
  than reviewing every change equally. On 2026-10-15 the Claude Code team published
  outcome data (reverted share down over 40% while merged PRs doubled), but only for its
  own repositories; no independent or cross-company figures yet.
- Copilot Fusion's cost and score claims (2026-10-28) are GitHub's own. Are there
  independent results, and how does it compare with Claude Code at lower effort levels?
  The details of local-model selection in Fusion were not read.

## Sources

- [unkernel: a real Linux kernel compiled to WebAssembly](../../sources/2027/01/2027-01-01-unkernel-linux-kernel-in-webassembly.md)
- [lease-please: let coding agents take turns on shared resources](../../sources/2026/12/2026-12-31-lease-please-agent-resource-leases.md)
- [Paperclip: open-source orchestration for teams of AI agents](../../sources/2026/12/2026-12-30-paperclip-agent-team-orchestration.md)
- [Automations cron trigger and more in Copilot for JetBrains](../../sources/2026/12/2026-12-25-copilot-jetbrains-cron-automations.md)
- [Ollama 0.40.26-rc1: native coding agent in `ollama run -x`](../../sources/2026/12/2026-12-24-ollama-native-agent-runtime.md)
- [Skills from MCP servers are now generally available](../../sources/2026/12/2026-12-23-skills-from-mcp-servers-ga.md)
- [Projects can now message each other (beta)](../../sources/2026/12/2026-12-23-claude-projects-message-each-other.md)
- [OpenAI Codex 0.180.0](../../sources/2026/12/2026-12-23-codex-cli-0-180.md)
- [Claude Code release 2.1.354](../../sources/2026/12/2026-12-22-claude-code-2-1-354.md)
- [Claude Code release 2.1.353](../../sources/2026/12/2026-12-21-claude-code-2-1-353.md)
- [Claude Code release 2.1.352](../../sources/2026/12/2026-12-18-claude-code-2-1-352.md)
- [Customize GitHub Copilot in the cloud with dotfiles](../../sources/2026/12/2026-12-18-copilot-cloud-dotfiles-customizations.md)
- [Clipy: screen recordings that coding agents can read](../../sources/2026/12/2026-12-18-clipy-screen-recorder-for-agents.md)
- [Claude Code release 2.1.349](../../sources/2026/12/2026-12-17-claude-code-2-1-349.md)
- [Claude Code's Code Mode: does it actually save tokens?](../../sources/2026/12/2026-12-17-claude-code-mode-token-test.md)
- [GitHub Copilot is now generally available in Xcode](../../sources/2026/12/2026-12-17-copilot-xcode-ga.md)
- [MCP Apps in the GitHub Copilot app (public preview)](../../sources/2026/12/2026-12-17-mcp-apps-github-copilot-app.md)
- [Claude Code release 2.1.348](../../sources/2026/12/2026-12-16-claude-code-2-1-348.md)
- [OpenAI Codex 0.178.0](../../sources/2026/12/2026-12-16-codex-cli-0-178.md)
- [Visual Studio Code 1.151 release notes](../../sources/2026/12/2026-12-16-vscode-1-151-agent-features.md)
- [Pull request artifacts are now in public preview](../../sources/2026/12/2026-12-16-github-pr-artifacts-preview.md)
- [GitHub Copilot now supports computer use in cloud sessions](../../sources/2026/12/2026-12-16-copilot-computer-use-cloud.md)
- [Claude Code release 2.1.347](../../sources/2026/12/2026-12-15-claude-code-2-1-347.md)
- [web-agent-testers: Claude Code plugin that turns persona test runs into Playwright tests](../../sources/2026/12/2026-12-15-web-agent-testers-plugin.md)
- [Claude Code release 2.1.346](../../sources/2026/12/2026-12-14-claude-code-2-1-346.md)
- [Atlas: Claude Code plugin that maps a codebase as nested boxes](../../sources/2026/12/2026-12-14-atlas-codebase-map-plugin.md)
- [Decision models in GitHub Copilot (public preview)](../../sources/2026/12/2026-12-14-copilot-decision-models.md)
- [Issue artifacts are now generally available](../../sources/2026/12/2026-12-13-github-issue-artifacts-ga.md)
- [Claude Code release 2.1.345](../../sources/2026/12/2026-12-11-claude-code-2-1-345.md)
- [security-guidance plugin 2.0.24: post-quantum and weak-crypto warnings](../../sources/2026/12/2026-12-11-security-guidance-plugin-crypto-warnings.md)
- [Programmatic tool calling in GitHub Copilot (public preview)](../../sources/2026/12/2026-12-11-copilot-programmatic-tool-calling.md)
- [Codex CLI rust-v0.177.0](../../sources/2026/12/2026-12-11-codex-cli-0-177.md)
- [Xcode: Extending and customizing agents](../../sources/2026/12/2026-12-11-apple-xcode-extending-customizing-agents.md)
- [Claude Code release 2.1.341](../../sources/2026/12/2026-12-10-claude-code-2-1-341.md)
- [cockpit: prompt-cache and agent-run view for Claude Code](../../sources/2026/12/2026-12-10-cockpit-claude-code-plugin.md)
- [Filter comments by severity in Copilot code review (GA)](../../sources/2026/12/2026-12-10-copilot-code-review-severity-filter.md)
- [Claude Code release 2.1.340](../../sources/2026/12/2026-12-09-claude-code-2-1-340.md)
- [OpenAI Codex CLI 0.175.0](../../sources/2026/12/2026-12-09-codex-cli-0-175.md)
- [Claude Code release 2.1.339](../../sources/2026/12/2026-12-08-claude-code-2-1-339.md)
- [go-anything: port an app to Go, checked against the original](../../sources/2026/12/2026-12-08-go-anything-port-to-go.md)
- [Claude Code release 2.1.337](../../sources/2026/12/2026-12-07-claude-code-2-1-337.md)
- [cluede: lossless, searchable memory for Claude Code](../../sources/2026/12/2026-12-07-cluede-claude-code-session-search.md)
- [Claude Code release 2.1.336](../../sources/2026/12/2026-12-04-claude-code-2-1-336.md)
- [Codex CLI 0.174.0](../../sources/2026/12/2026-12-04-codex-cli-0-174.md)
- [Connect Azure DevOps, Trello, Cypress, and more to Copilot](../../sources/2026/12/2026-12-04-copilot-17-new-mcp-connectors.md)
- [Copilot code review: dependency scans](../../sources/2026/12/2026-12-04-copilot-code-review-dependency-scans.md)
- [Google Antigravity for Eclipse](../../sources/2026/12/2026-12-04-antigravity-eclipse-extension.md)
- [Claude Code release 2.1.335](../../sources/2026/12/2026-12-03-claude-code-2-1-335.md)
- [Visual Studio Code 1.149](../../sources/2026/12/2026-12-03-vscode-1-149-agent-features.md)
- [Claude Code release 2.1.334](../../sources/2026/12/2026-12-02-claude-code-2-1-334.md)
- [Codex CLI 0.173.0](../../sources/2026/12/2026-12-02-codex-cli-0-173.md)
- [code-modernization plugin 1.2.0](../../sources/2026/12/2026-12-02-code-modernization-plugin-1-2.md)
- [Claude Agent SDK (TypeScript) v0.3.334](../../sources/2026/12/2026-12-02-claude-agent-sdk-ts-0-3-334.md)
- [Agent Skills overview](../../sources/2026/10/2026-10-04-claude-agent-skills-overview.md)
- [Introducing GPT-6 Sol and Luna](../../sources/2026/10/2026-10-04-gpt-6-sol-and-luna.md)
- [How we contain Claude across products](../../sources/2026/10/2026-10-09-how-anthropic-contains-claude.md)
- [Claude Haiku 5.5](../../sources/2026/10/2026-10-08-claude-haiku-5-5.md)
- [Claude Code 2.1.292 to 2.1.296](../../sources/2026/10/2026-10-12-claude-code-2-1-292-296.md)
- [Redesigning source control at Anthropic](../../sources/2026/10/2026-10-14-anthropic-scion-source-control.md)
- [Claude Code releases 2.1.299 and 2.1.300](../../sources/2026/10/2026-10-15-claude-code-2-1-299-300.md)
- [Anthropic opens Singapore office](../../sources/2026/10/2026-10-15-anthropic-singapore-office.md)
- [Claude Code release 2.1.301](../../sources/2026/10/2026-10-16-claude-code-2-1-301.md)
- [How the Claude Code team does code review](../../sources/2026/10/2026-10-19-claude-code-team-code-review.md)
- [Claude Code releases 2.1.302 and 2.1.303](../../sources/2026/10/2026-10-19-claude-code-2-1-302-303.md)
- [Claude Code release 2.1.304](../../sources/2026/10/2026-10-20-claude-code-2-1-304.md)
- [Claude Code releases 2.1.305 and 2.1.306](../../sources/2026/10/2026-10-21-claude-code-2-1-305-306.md)
- [Claude Code release 2.1.307](../../sources/2026/10/2026-10-22-claude-code-2-1-307.md)
- [stalemap](../../sources/2026/10/2026-10-22-stalemap-post-cutoff-dependency-changes.md)
- [Claude Code releases 2.1.308 and 2.1.309](../../sources/2026/10/2026-10-23-claude-code-2-1-308-309.md)
- [Ribbon](../../sources/2026/10/2026-10-23-ribbon-claude-code-usage-band.md)
- [Ollama v0.40.9](../../sources/2026/10/2026-10-23-ollama-v0-40-9-phonon-d3.md)
- [Claude Code release 2.1.310](../../sources/2026/10/2026-10-26-claude-code-2-1-310.md)
- [Codex CLI 0.164.0](../../sources/2026/10/2026-10-26-codex-cli-0-164-presets.md)
- [VS Code 1.143](../../sources/2026/10/2026-10-26-vscode-1-143-compare-models.md)
- [Claude Code release 2.1.311](../../sources/2026/10/2026-10-27-claude-code-2-1-311.md)
- [GitHub Copilot assisted permissions GA](../../sources/2026/10/2026-10-27-copilot-assisted-permissions-ga.md)
- [Claude Code release 2.1.312](../../sources/2026/10/2026-10-28-claude-code-2-1-312.md)
- [Codex CLI 0.165.0](../../sources/2026/10/2026-10-28-codex-cli-0-165-vertex.md)
- [GitHub Agentic Workflows GA](../../sources/2026/10/2026-10-29-github-agentic-workflows-ga.md)
- [Copilot connectors](../../sources/2026/10/2026-10-29-copilot-connectors-verified-mcp.md)
- [Agent Merge](../../sources/2026/10/2026-10-29-copilot-agent-merge-pull-requests.md)
- [GitHub Copilot Fusion GA](../../sources/2026/10/2026-10-29-github-copilot-fusion-ga.md)
- [Shared Copilot Automations](../../sources/2026/10/2026-10-29-copilot-shared-automations.md)
- [Copilot in VS Code: Universe 2026](../../sources/2026/10/2026-10-29-copilot-vscode-universe-agent-host.md)
- [Claude Code release 2.1.314](../../sources/2026/10/2026-10-30-claude-code-2-1-314.md)
- [Codex CLI 0.166.0](../../sources/2026/10/2026-10-30-codex-cli-0-166-transcript-selection.md)
- [claude-mem](../../sources/2026/10/2026-10-30-claude-mem-persistent-agent-memory.md)
- [Claude Code release 2.1.316](../../sources/2026/11/2026-11-02-claude-code-2-1-316.md)
- [Claude Code release 2.1.317](../../sources/2026/11/2026-11-03-claude-code-2-1-317.md)
- [Elephant-Goldfish Model (EGM)](../../sources/2026/11/2026-11-03-elephant-goldfish-model-plugin.md)
- [Claude Code release 2.1.318](../../sources/2026/11/2026-11-04-claude-code-2-1-318.md)
- [VS Code 1.145](../../sources/2026/11/2026-11-05-vscode-1-145-agents-mcp.md)
- [GitHub Copilot in Xcode's coding assistant](../../sources/2026/11/2026-11-05-copilot-in-xcode-coding-assistant.md)
- [Codex docs: Import from another agent](../../sources/2026/11/2026-11-05-codex-import-from-another-agent.md)
- [Apple's Xcode plugin for Claude Code](../../sources/2026/11/2026-11-06-apple-xcode-plugin-claude-code.md)
- [Codex CLI 0.167.0](../../sources/2026/11/2026-11-06-codex-cli-0-167-agent-center.md)
- [Floorplan](../../sources/2026/11/2026-11-06-floorplan-codebase-map-plugin.md)
- [Claude Code release 2.1.319](../../sources/2026/11/2026-11-09-claude-code-2-1-319.md)
- [GitHub Copilot weekly releases: November 2](../../sources/2026/11/2026-11-09-copilot-weekly-releases-nov-2.md)
- [Ollama v0.40.15](../../sources/2026/11/2026-11-09-ollama-v0-40-15.md)
- [Introducing Claude Fable 5.2 and Claude Mythos 5.2](../../sources/2026/11/2026-11-10-claude-fable-mythos-5-2.md)
- [Claude Code releases 2.1.321 and 2.1.322](../../sources/2026/11/2026-11-10-claude-code-2-1-321.md)
- [Taste Skill](../../sources/2026/11/2026-11-10-taste-skill-frontend-design.md)
- [Context7: up-to-date library docs for coding agents](../../sources/2026/11/2026-11-11-context7-docs-for-coding-agents.md)
- [Ponytail](../../sources/2026/11/2026-11-12-ponytail-write-less-code-plugin.md)
- [Claude Code release 2.1.323](../../sources/2026/11/2026-11-13-claude-code-2-1-323.md)
- [lot-map](../../sources/2026/11/2026-11-13-lot-map-claude-code-plugin.md)
- [Codex CLI 0.168.0](../../sources/2026/11/2026-11-13-codex-cli-0-168.md)
- [Claude Code release 2.1.325](../../sources/2026/11/2026-11-16-claude-code-2-1-325.md)
- [Run tool calls from code with Code Mode](../../sources/2026/11/2026-11-16-claude-code-code-mode-docs.md)
- [Claude Code release 2.1.326](../../sources/2026/11/2026-11-17-claude-code-2-1-326.md)
- [VS Code retires the Local harness in February 2027](../../sources/2026/11/2026-11-17-vscode-retires-local-harness.md)
- [GitHub Copilot weekly releases: November 9](../../sources/2026/11/2026-11-17-copilot-weekly-releases-nov-9.md)
- [Open Code Review (Alibaba)](../../sources/2026/11/2026-11-17-open-code-review-alibaba.md)
- [Claude Code release 2.1.327](../../sources/2026/11/2026-11-18-claude-code-2-1-327.md)
- [Let GitHub Copilot interact with your browser](../../sources/2026/11/2026-11-18-copilot-browser-use.md)
- [Copilot code review: adaptive effort, secret detection, and more](../../sources/2026/11/2026-11-18-copilot-code-review-adaptive-effort.md)
- [External sandboxes for coding agents](../../sources/2026/11/2026-11-18-external-sandboxes-coding-agents.md)
- [Claude Code release 2.1.328](../../sources/2026/11/2026-11-19-claude-code-2-1-328.md)
- [Wait for pull request events with GitHub CLI](../../sources/2026/11/2026-11-19-gh-event-listen-pr-events.md)
- [Connect Supabase, Box, Calendly, and more to Copilot](../../sources/2026/11/2026-11-19-copilot-connectors-supabase-box-calendly.md)
- [Customize GitHub Copilot for your team](../../sources/2026/11/2026-11-19-copilot-team-plugin-defaults.md)
- [Claude Code release 2.1.329](../../sources/2026/11/2026-11-20-claude-code-2-1-329.md)
- [OpenAI Codex CLI 0.171.0](../../sources/2026/11/2026-11-20-codex-cli-0-171.md)
- [Gemini CLI v0.69.0 and its Gemini 4 model support](../../sources/2026/11/2026-11-20-gemini-cli-0-69-model-support.md)
- [rust-anything: incremental Rust rewrites](../../sources/2026/11/2026-11-20-rust-anything-incremental-rust-rewrites.md)
- [Claude Code release 2.1.330](../../sources/2026/11/2026-11-23-claude-code-2-1-330.md)
- [fast-anything: port only the slow functions to Rust](../../sources/2026/11/2026-11-23-fast-anything-port-hot-paths.md)
- [Ollama v0.40.17](../../sources/2026/11/2026-11-23-ollama-v0-40-17.md)
- [Claude Code release 2.1.331](../../sources/2026/11/2026-11-24-claude-code-2-1-331.md)
- [OpenAI Codex CLI 0.172.0](../../sources/2026/11/2026-11-24-codex-cli-0-172.md)
- [GitHub issue statuses and repository boards (public preview)](../../sources/2026/11/2026-11-24-github-issue-statuses-boards.md)
- [Claude Code release 2.1.332](../../sources/2026/11/2026-11-25-claude-code-2-1-332.md)
- [Migrating our Messages API to Rust](../../sources/2026/11/2026-11-26-anthropic-messages-api-rust-migration.md)
- [Copilot code review billing will default to the organization](../../sources/2026/11/2026-11-26-copilot-code-review-billing-org-default.md)
- [VS Code 1.148](../../sources/2026/11/2026-11-27-vs-code-1-148-agent-sessions.md)
- [Claude Code release 2.1.333](../../sources/2026/12/2026-12-01-claude-code-2-1-333.md)
- [gstack: review, QA, and ship skills](../../sources/2026/12/2026-12-01-gstack-review-qa-ship-skills.md)
- [claude-ready: repo setup skill](../../sources/2026/12/2026-12-01-claude-ready-repo-setup-skill.md)
- [Automation and more in GitHub Copilot for JetBrains](../../sources/2026/12/2026-12-01-copilot-jetbrains-automation.md)
