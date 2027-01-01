---
title: "Model Context Protocol (MCP)"
tags: [mcp, tool-use, security]
related: [agents/tool-use, tooling/skills, practices/security]
last_reviewed: 2027-01-01
---

## Overview

MCP is an open protocol for connecting AI applications to tools and data. A service
builds one MCP server; any MCP-capable client (Claude, ChatGPT, IDEs, coding agents,
custom agents) can use it. Anthropic introduced it in November 2024; within a year it was
the de facto standard, with official SDKs in many languages.

## Key concepts

- **Host / client / server:** the host app (for example Claude Code) runs a client that
  connects to each server.
- **Primitives:** *tools* (functions the model can call), *resources* (data the app can
  read), *prompts* (reusable templates).
- **Stateless core:** since the 2026-07-28 spec there is no `initialize` handshake and
  no protocol session; each request stands alone, so remote servers can run behind
  ordinary load balancers (routing uses `Mcp-Method` and `Mcp-Name` headers). This was
  the largest revision since launch, so servers and clients built on earlier versions
  need changes.
- **Deprecated features:** the 2026-07-28 spec deprecated Roots, Sampling, and Logging
  with a 12-month removal window, so they may disappear from around July 2027.
- **Scale:** the maintainers reported SDK downloads approaching 500 million a month
  (2026-07-28).
- **Transports:** stdio for local servers; HTTP for remote ones.
- **Authorization:** OAuth-based for remote servers, aligned with OpenID Connect. Agents
  can increasingly authenticate as themselves instead of holding a client secret: Claude
  Managed Agents' workload authorization grants (beta, by request, 2026-12-08) let an
  agent call OAuth-protected MCP servers with its workload identity
  ([source](../../sources/2026/12/2026-12-09-claude-managed-agents-workload-grants.md)).
- **Extensions:** a formal extensions framework and deprecation policy. Tasks (for
  long-running operations) is an opt-in extension. Client support: Claude Code 2.1.319
  and the TypeScript Agent SDK 0.3.319 (2026-11-06) move a tool call that the server runs
  as a task to the background at once and report the result when it finishes, so the
  agent keeps working. In the SDK this needs `CLAUDE_AUTO_BACKGROUND_TASKS=1` and
  streaming input. Since Claude Code 2.1.347 (2026-12-14) MCP tasks are on by default
  (`CLAUDE_CODE_DISABLE_MCP_TASKS=1` opts out;
  [source](../../sources/2026/12/2026-12-15-claude-code-2-1-347.md)).
- **Events (beta):** a server on protocol 2026-07-28 can offer events, such as a
  finished build, that a client subscribes to. Claude Code 2.1.349 (2026-12-16) is the
  first client in the library to support them (`CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1`);
  an event starts Claude working without a prompt
  ([source](../../sources/2026/12/2026-12-17-claude-code-2-1-349.md)).
- **SDK tiers:** official SDKs are graded by conformance and maintenance. Swift became
  Tier 1 with 1.0.0 (2026-12-17): full 2026-07-28 support, Swift 6.2.3+ / macOS 15 /
  iOS 18, no Windows yet, and no validation of tool arguments against the schema, so
  servers must check inputs themselves
  ([source](../../sources/2026/12/2026-12-18-mcp-swift-sdk-tier-1.md)).
- **Files (experimental):** the proposed `io.modelcontextprotocol/files` extension
  (blog post 2026-11-10) moves file bytes outside the model. A tool argument marked
  `x-mcp-file` gets only metadata; the server answers `upload_required` with HTTPS upload
  targets and a `requestState`, the client uploads and retries the call; downloads come as
  targets in the result's `_meta`, checked by size and SHA-256 digest. Credentials go only
  to the server's own origin. No reference implementation or SDK support yet; the
  maintainers aim to stabilise it by the end of 2026.
- **MCP Apps:** servers can render interactive HTML UIs in a sandboxed iframe. Since VS
  Code 1.145 (2026-11-04), MCP apps can also register tools the model can call, and
  since 1.148 (2026-11-25) they can go fullscreen (editor area or Secondary Side Bar).
  The GitHub Copilot app renders MCP Apps inline or in a side panel (preview,
  2026-12-16; [source](../../sources/2026/12/2026-12-17-mcp-apps-github-copilot-app.md)).
- **Skills over MCP (SEP-2640):** servers can serve [skills](skills.md) as well as
  tools. Claude Code loads them as `server:skill` (beta in 2.1.332, 2026-11-25; GA in
  [2.1.353](../../sources/2026/12/2026-12-21-claude-code-2-1-353.md), 2026-12-18). It is
  on for Pro, Max, and Ultra; Team and Enterprise turn on by default on 2027-01-21 unless
  admins set `Skills over MCP` (Organization settings > Connectors) to "Keep disabled"
  and `disableDirectMcpSkills: true` in managed settings
  ([changelog](../../sources/2026/12/2026-12-23-skills-from-mcp-servers-ga.md); needs
  2.1.331+, or 2.1.347+ for claude.ai connector skills). VS Code 1.148's Agent Host Protocol 1.1.0 can represent them. Microsoft Agent
  Framework .NET 1.29 uses the MCP skills extension for skill discovery.
- **Images from tools via the Claude API:** with the beta header
  `mcp-client-2026-11-21`, the API's MCP connector passes images that a remote MCP tool
  returns to Claude and includes them in the `mcp_tool_result` block (2026-12-18;
  [source](../../sources/2026/12/2026-12-21-claude-mcp-tool-images-beta.md)).
- **Approval and session controls in SDKs:** OpenAI Agents SDK 0.28 (2026-12-18) adds
  `mcp_config={"tool_needs_approval": True}` to require approval for every MCP call and
  `renew_expired_session=True` on Streamable HTTP servers
  ([source](../../sources/2026/12/2026-12-21-openai-agents-sdk-0-28.md)).
- **Declaring servers as dependencies:** Microsoft's APM lists MCP servers by registry
  ID (for example `io.github.github/github-mcp-server`) in `apm.yml` next to skills,
  installs them into each supported agent, and checks them against an `apm-policy.yml`;
  Dependabot can update them (see [skills](skills.md)).
- **Admin allowlists:** in VS Code 1.145 an enterprise `allowedMcpServers` list overrides
  the registry-only restriction (`[]` blocks all; `deniedMcpServers` still wins).
- **MCP connector:** some APIs (including Claude's) can connect to remote MCP servers
  directly. Since 2026-12-15 Claude API tracing gives each `initialize`, `tools/list`,
  and `tools/call` it sends an MCP client span, and the `traceparent` your server
  receives points to it, so server traces join the Claude request
  ([source](../../sources/2026/12/2026-12-16-claude-api-tracing-mcp-sandboxes.md)). For
  servers on a private network, MCP tunnels (research preview, access by request) open
  an outbound-only tunnel so Managed Agents or the Messages API can reach them; the
  official `mcp-tunnels` Claude Code plugin sets one up with `/create-docker-mcp-tunnel`
  ([docs](../../sources/2026/12/2026-12-16-claude-mcp-tunnels-docs.md),
  [plugin](../../sources/2026/12/2026-12-15-mcp-tunnels-plugin.md)).
- **Hosted connectors:** clients increasingly offer a curated list of hosted servers you
  sign in to once, instead of installing servers yourself. Claude has connectors, and
  since 2026-10-28 GitHub Copilot has "connectors" (GitHub-verified MCP servers, public
  preview): 26 services such as Slack, Figma, Notion, Sentry, and Linear, shared across
  the Copilot app, Copilot CLI (`/mcp` → **Connectors**), VS Code, cloud sessions, and
  GitHub Mobile (all plans; Business and Enterprise need the `Editor preview features`
  policy). Eight more were added on 2026-11-18 (Box, Buildkite, Calendly, ClickUp,
  Mixpanel, Supabase, Webflow, Wix); enterprises that allowlist MCP servers one by one
  must add them. Seventeen more followed on 2026-12-03, including Azure DevOps, Semgrep,
  Cypress, PlanetScale, ClickHouse, Sanity, Trello, and Todoist (VS Code: Agents >
  Customizations). VS Code's customizations browser lists MCP servers next to skills and
  plugins. Copilot for JetBrains can use the IDE's built-in MCP server, GA for JetBrains
  IDEs 2026.1+ (2026-11-30), with nothing extra to install. In Claude Code 2.1.335
  (2026-12-03), `claude mcp add --web <name> <url>` registers a remote MCP server as a
  claude.ai connector from the terminal (paid plans), so one command makes it available
  on every Claude surface.
- **Adoption of the stateless spec:** Claude Code negotiates the 2026-07-28 protocol by
  default for local stdio servers since 2.1.292 (2026-10-06; opt out with
  `MCP_PROTOCOL_NEGOTIATION=legacy`, and servers that do not answer fall back to the old
  handshake), and for cloud session and Remote Control connectors since 2.1.299
  (2026-10-14). Google ADK for Python supports MCP SDK 2.x as an opt-in (2.11,
  2026-10-02), and Microsoft Agent Framework (Python) moved to MCP 2.x as a breaking
  change in 1.23.0 (2026-10-22): new transports, errors, and schemas, and separate
  caller-owned and framework-owned client lifecycles. Some servers on the new spec omit `resultType`, `ttlMs`,
  or `cacheScope`, so clients must tolerate their absence (Claude Code fixed this in
  2.1.302).
- **Client behaviour in Claude Code:** MCP permission rules match exact server names
  (`mcp__a` no longer matches `a__b`), and policy-blocked servers are not contacted
  (2.1.299). Since 2.1.352 a rule can also match one tool parameter, for example
  `mcp__github__create_pull_request(repo:acme*)`. Tool descriptions are capped at 4,096 characters by default. After a
  dropped connection, an HTTP tool call is retried only if the tool is read-only or
  idempotent (2.1.307). Cloud sessions do not wait for a plugin's stdio servers unless
  the server sets `alwaysLoad: true`, and tool search is on by default behind a custom
  `ANTHROPIC_BASE_URL` (2.1.304). Since 2.1.309 sandboxed commands cannot modify the
  `--mcp-config` file, and a disabled server is no longer reconnected by a later
  permission prompt. Headless runs recover servers after sleep (2.1.307) and do not
  repeat a call that timed out waiting for an unanswered elicitation (2.1.310). Since
  2.1.314 (2026-10-30), servers that also work signed out are used without sign-in when
  their stored sign-in breaks. For organizations: since 2.1.305, `allowedMcpServers` no
  longer filters `managed-mcp.json` stdio servers that use `${VAR}` only in `env`, so
  list servers you mean to block in `deniedMcpServers`. Since 2.1.323 (2026-11-12)
  Claude asks you to confirm before finishing an MCP server sign-in, even in auto and
  bypass modes, and project `.mcp.json` approvals must match the server's exact name.
  2.1.327 (2026-11-17) stopped project-scope `claude mcp add` and `remove` from deleting
  other top-level keys such as `$schema` from `.mcp.json`; 2.1.328 lets `mcp_tool` hooks
  fail closed with `"onFailure": "block"` (since 2.1.353, 2026-12-18, they may block when a
  server connection drops; set `"onFailure": "continue"` for the old behaviour;
  [source](../../sources/2026/12/2026-12-21-claude-code-2-1-353.md)); the Claude API's
  MCP connector passes tool images to Claude since 2026-12-18 (beta header
  `mcp-client-2026-11-21`); [Codex 0.180.0](../../sources/2026/12/2026-12-23-codex-cli-0-180.md)
  (2026-12-22) follows long-running MCP tasks to completion with live progress; and since 2.1.329 (2026-11-19) `/mcp` shows a
  remote HTTP server's JSON-RPC refusal error as a "Server message" row, which helps
  debug auth and connection failures. Since 2.1.335, in organizations managed in the
  Enterprise Admin Console, local MCP servers stop when "Allow local MCP servers" is off
  unless an admin allowlist names them. The TypeScript Agent SDK 0.3.333 (2026-11-30)
  delivers `mcpServers` config at `'initialize'` by default; apps on Claude Code older
  than 2.1.326 must upgrade it or set `mcpServersDelivery: 'argv'`.
- **Client behaviour in Codex:** since Codex CLI 0.164.0 (2026-10-23) MCP connections
  can sign in with Codex account grants or a dedicated sign-in, including OAuth clients
  that need a secret; tool-list changes apply within a turn, and coordinated OAuth
  refresh is on by default. [Codex CLI 0.170.0](https://github.com/openai/codex/releases/tag/rust-v0.170.0)
  (2026-11-18) adds experimental support for identically named MCP servers across
  environments. Since 0.172.0 (2026-11-24) optional stdio MCP servers start only on
  their first tool call, and app tools can be approved one by one. Since 0.173.0
  (2026-12-02) MCP server connections are shared by default (older local servers that
  need `initialize` still work), and MCP-tool hooks can block a call when they fail
  (`onFailure: "block"`), as in Claude Code.
- **In agent frameworks:** OpenAI Agents SDK 1.0.0-alpha.4 (2026-12-04) brings MCP
  servers, including stdio servers in sandboxes, to its Codex-based loop, and crewAI
  1.15.48 can sign each MCP HTTP request with an `httpx.Auth` (see
  [frameworks](../frameworks/landscape.md)). Google ADK 2.17 (2026-12-16) can export a
  whole ADK app as an MCP server
  ([source](../../sources/2026/12/2026-12-17-google-adk-2-17.md)).
- **Deferred loading:** the Gemini API's tool retrieval (preview, 2026-11-19) accepts
  `defer_loading` on remote MCP servers, so their schemas load only when needed (see
  [tool use](../agents/tool-use.md)). Ollama 0.40.17 (2026-11-21) brings deferred tool
  loading to `ollama launch claude`, so MCP tools do not fill a small local model's
  context (see [coding agents](coding-agents.md)).
- **Notable new servers (October 2026):** MCPtoCodeMode (MIT) puts all your MCP servers
  behind three tools (`search`, `describe`, `execute`); the model writes JavaScript that
  runs in a QuickJS sandbox with no network or filesystem, and the project claims about
  5.7× fewer input tokens (self-reported). Graphicle (pre-release) gives coding agents
  code-graph tools (`query_graph`, `get_neighbors`, `shortest_path`) and memory tools
  (see [memory](../agents/memory.md)). stalemap's `search_changes` tool reports
  dependency changes after a model's cutoff (`npx -y stalemap@latest mcp`; see
  [coding agents](coding-agents.md)). Context Mode (Elastic License 2.0, about 32,000
  stars) handles the output side. It runs large tool calls in a sandbox
  (`ctx_execute`, 12 runtimes) and returns only stdout. It indexes fetched pages for
  search and keeps session events in SQLite so work state survives compaction
  ([memory](../agents/memory.md)). It claims about 98% less output in one example
  (self-reported). codebase-memory-mcp (MIT, about 48K stars) is a local server with 17
  tools (`trace_path`, `detect_changes`, `get_architecture`, and others) over a
  persistent graph of code, docs, and infrastructure, with no API key. XERJ
  (Apache-2.0 engine, about 19K stars on 2026-11-16) is a single Rust binary that indexes
  code, docs, logs, CSV/JSONL, and PDFs locally and serves BM25, vector, and hybrid
  search through an Elasticsearch-compatible API and a stdio MCP server (`xerj_search`,
  `xerj_def`); its token-saving figures are self-reported, and its optional Query-1
  answer model is proprietary.
- **Notable new servers (November 2026):** REA (`npx rea-agents setup`) lets agents
  reverse engineer binaries, Electron apps, APKs, and firmware, using Ghidra, IDA, or
  Hopper for native code; install only from `morluto/rea`, as look-alike repos exist
  (see [security](../practices/security.md)). rust-anything
  (`cargo install rust-anything && rust-anything setup` registers it in Claude Code,
  Codex, Cursor, Gemini CLI, and OpenCode) gives agents record, replay, and diff tools
  for porting code to Rust (see [coding agents](coding-agents.md)). Scrapling (about
  101,000 stars) and Context7 (about 64,500) were rising in GitHub trends on 2026-11-11
  (see How to use it).
- **Notable new servers (December 2026):**
  [droidpod](../../sources/2026/12/2026-12-17-droidpod-android-mcp-server.md) turns a
  spare Android phone into a remote MCP server over Tailscale (early release; public by
  default, so lock it down). The GitHub MCP server adds
  [`list_code_quality_findings`](../../sources/2026/12/2026-12-18-github-mcp-code-quality-findings.md)
  (enable the `code_quality` toolset; Team and Enterprise Cloud) and, from v2.3.0, can
  publish [PR artifacts](../../sources/2026/12/2026-12-16-github-pr-artifacts-preview.md)
  with the `pull_request_artifacts` flag.

## How to use it

- Use existing servers for common services before writing your own.
- Install only servers you trust; a server's tool descriptions and outputs go straight
  into the model's context (see [security](../practices/security.md)).
- Keep tool lists small; prefer clients that load tools on demand. With many servers, a
  "code mode" proxy such as MCPtoCodeMode exposes only search/describe/execute tools and
  lets the model chain calls in sandboxed code. Add it to Claude Code with
  `claude mcp add codemode -- npx -y mcptocodemode serve`, or run
  `npx -y mcptocodemode setup` for other agents.
- If tool *results* (logs, test output, web pages) are what fill your context, try
  Context Mode: `claude mcp add context-mode -- npx -y context-mode`, or install it as a
  plugin (`/plugin marketplace add mksglu/context-mode`) to get its routing hooks.
- For front-end work, let the agent check pages itself with Google's Chrome DevTools MCP
  (`/plugin marketplace add ChromeDevTools/chrome-devtools-mcp`, or
  `claude mcp add chrome-devtools -- npx -y chrome-devtools-mcp@latest`): performance
  traces, console, network, screenshots. Add `--no-usage-statistics` to stop telemetry.
- For Apple-platform work on a Mac, install Apple's plugin
  (`claude plugin install xcode@claude-plugins-official`) rather than wiring
  `xcrun mcpbridge` by hand; it uses the MCP server of your installed Xcode. It is the
  first official marketplace entry whose source is a local command
  (`xcrun agent plugin path --plugin-format claude`) rather than a Git repo.
- To let an agent test Windows software on a clean, throwaway machine, try
  sandbox-mcp (MIT; Windows 11 Pro or Enterprise 24H2 and later only). Unzip the
  portable release, run `.\sbx.cmd doctor`, then add `src\server.js` as a stdio server.
  Its `sandbox_run` tool boots Windows Sandbox, deploys and drives the app, collects
  evidence, and destroys the machine.
- For scraping beyond what built-in web fetch handles (logins, blocking sites, a page's
  background API calls), use Scrapling's MCP server: `pip install "scrapling[ai]"`,
  `scrapling install`, then `claude mcp add ScraplingServer "$(which scrapling-mcp)"`.
  Keep `main_content_only` on: it strips hidden text and zero-width characters that are
  common prompt-injection carriers. For ready-made scrapers (search, maps, e-commerce,
  social sites) as a hosted service, use the official Apify MCP server (MIT, v0.23.0,
  2026-11-24): `claude mcp add apify "https://mcp.apify.com" -t http`, and limit its
  tools with `?tools=...`. Apify runs are paid.
- To give an agent current library docs, use Context7: `npx ctx7 setup --claude`
  installs a skill and CLI (no MCP needed), or add the remote MCP server
  `https://mcp.context7.com/mcp` with a bearer API key. Queries go to Upstash's hosted
  service.
- Keep reference servers up to date. Older `mcp-server-git` versions run code named by
  the repository they open: from `.git/config` on calls as harmless as `git_status`
  (fixed 2026.11.11), through a Git LFS filter (fixed 2026.11.27), and, until
  2026.12.5, through `gpg.program`, submodule filters, `core.worktree`, or a hidden
  `.git` (five Critical advisories, release v2.7.0, 2026-12-05), plus symlink and
  hard-link escapes from `--repository`. v2.7.0 also fixes `--read-only-dir` bypasses in
  server-filesystem and memory-exhaustion bugs in fetch. **This changed in v2.8.0
  (2026-12-11):** `mcp-server-git` 2026.12.11 removed that hardening and now trusts the
  repository the way Git does. Only argument-level protections remain. In exchange, LFS
  checkouts and partial clones work, and `git_merge` and `git_checkout` are marked
  destructive. Use it only on trusted repositories, or run it in a sandbox. Read the
  README "Security model" section first
  ([source](../../sources/2026/12/2026-12-14-mcp-reference-servers-v2-8.md)). The fetch
  server now simplifies at most 4 pages at once (`--max-concurrent-extractions`, 1–64).
  If you launch servers with
  `uvx`, pin `mcp-server-fetch>=2026.12.11` and choose a git server version on purpose
  (2026.12.5 is the last hardened one; 2026.12.11 and later trust the repository) so a
  cached old version is not reused. If you use the newer git server, take at least
  2026.12.25 ([v2.10.0](../../sources/2026/12/2026-12-28-mcp-reference-servers-v2-10.md)):
  earlier versions could leak a token embedded in a remote URL to the model through
  error messages. The git and time servers now need Python 3.11 or later; on 3.10, pip
  silently keeps the old unfixed versions. For npm, pin
  `@modelcontextprotocol/server-filesystem@2.6.0` and
  `@modelcontextprotocol/server-memory@2.2.4` (or later) explicitly: npm ranks the
  new 2.x versions below the old date-based ones. server-filesystem 2.6.0 caps
  whole-file reads at 4 MiB and adds `--compact-tree`. Note that server-memory 2.2.3+
  errors if the directory of `MEMORY_FILE_PATH` does not exist.
- For local search over a big repo plus its logs and docs, try XERJ: install the binary
  (`curl -fsSL https://xerj.org/get | sh`; read the script first), start a node with
  `xerj --insecure --data-dir ~/xerj-data &` (localhost, single user only), run
  `xerj autoindex ~/my-project`, then `claude mcp add xerj -- /absolute/path/to/xerj mcp`.
- When a server needs a token in its config, add it in Claude Code with
  `claude mcp add-json <name> -` and paste the JSON on stdin (2.1.327 and later), so the
  token stays out of shell history.
- Build a server when you want one integration usable from many AI clients.
- To keep a company MCP server private, follow Google's Cloud Run pattern (2026-11-20):
  internal-only ingress, IAM that admits only the agent platform's service identity,
  private DNS for the one hostname, and a second check of the user's OAuth token inside
  the server. The same split works on other clouds.
- Spec releases now follow a fixed six-month schedule (last Tuesday of March and
  September; next `2027-03-30`). Test the Tier 1 SDK betas about six weeks before each
  release.

## Current state

- **2027-01-01:** [picgrep](../../sources/2027/01/2027-01-01-picgrep-local-image-search-mcp.md)
  (MIT, Rust, a few days old) searches local image folders by objects, OCR text, CLIP
  similarity, and near-duplicates, and serves 9 MCP tools. Install the binary with brew
  or `cargo binstall picgrep-cli`, then add
  `{"mcpServers": {"picgrep": {"command": "picgrep", "args": ["mcp"]}}}`, or use the
  Claude Code plugin (`/plugin install picgrep --marketplace sunmodza/picgrep`). Its
  `picgrep_install` and `picgrep_add_pack` tools download models, so consider denying
  them. Also seen but not added: NHTanvir/awesome-remote-mcp-servers, a CC0 list of 138
  hosted MCP endpoints with transport and auth for each (vendor-submitted, a few days
  old). No releases from the MCP spec, reference servers, or blog since 2026-12-25.
- **2026-12-30:** [phone-cli](../../sources/2026/12/2026-12-30-phone-cli-phone-control-mcp.md)
  (MIT, a few days old) is a stdio MCP server that drives real iPhones and Android
  phones. Add it with `claude mcp add phone-cli -- npx -y phone-cli mcp`. It is young and
  has no releases yet, and one of its commands uninstalls the Claude app from the
  connected phone, so review commands before an agent runs them.
- **2026-12-28:** Reference servers
  [v2.10.0](../../sources/2026/12/2026-12-28-mcp-reference-servers-v2-10.md)
  (2026-12-25) fix a token leak through `mcp-server-git` error messages
  (GHSA-wmqp-mjqx-wrvr), harden filesystem and git tools, and raise the Python floor to
  3.11 for git and time. Upgrade pins (see How to use it).
- **2026-12-23:** Anthropic's [changelog entry for MCP skills GA](../../sources/2026/12/2026-12-23-skills-from-mcp-servers-ga.md)
  sets a deadline: Team and Enterprise members get MCP skills on by default from
  2027-01-21 unless admins change two settings (see Key concepts). MCP-served skills have
  been GA in Claude Code since 2.1.353 (2026-12-18).
- **2026-12-17:** Still behind flags: MCP events (Claude Code beta), MCP Apps in the
  Copilot app (preview), and MCP tool images in the Claude API (beta). See Key concepts.
- **2026-12-16:** MCP tunnels remain a research preview with no GA date, although the
  plugin README dropped its "preview" label on 2026-12-14 (see Open questions).
- **2026-12-14:** The reference servers keep changing course on `mcp-server-git`: three
  security batches in under four weeks (v2.7.0 fixed 32 advisories, 5 Critical), then
  [v2.8.0](../../sources/2026/12/2026-12-14-mcp-reference-servers-v2-8.md) (2026-12-11)
  removed the hostile-repository hardening and dropped the conformance suite from CI.
  Pin versions and re-read release notes (see How to use it).
- **2026-12-09:** The TypeScript Claude Agent SDK 0.3.340 deprecates its MCP SDK v1 peer
  dependency and will switch to `@modelcontextprotocol/server` `^2.3.0` no sooner than
  2026-12-15; no source in the library records the switch yet (see Open questions).
- **2026-12-04:** GitHub Copilot has 51 GitHub-verified MCP connectors (26 at launch, 8 on
  2026-11-18, 17 on 2026-12-03), all still in public preview (see Hosted connectors).
- **2026-11-13:** The file upload and download extension is a draft (2026-11-10; see Key
  concepts); the maintainers aim to stabilise it by the end of 2026. The next spec
  version is `2027-03-30` under the six-month cycle (SEP-3398).

## Open questions

- Are Anthropic's MCP tunnels generally available? Answered 2026-12-16: no. The
  [docs page](../../sources/2026/12/2026-12-16-claude-mcp-tunnels-docs.md) still calls
  them a research preview, with no uptime commitment, no ZDR or HIPAA eligibility, and
  access by request. The plugin README's missing "preview" wording is not a GA signal.
  Still open: a GA date, which no Anthropic page gives.
- How quickly clients and servers migrate to the stateless spec. Partly answered: Google
  ADK supports MCP SDK 2.x only as an opt-in (2026-10-02), while Claude Code has used the
  new protocol by default for local servers since 2026-10-06 and for its cloud and
  Remote Control connectors since 2026-10-14. Microsoft Agent Framework (Python) moved to
  MCP 2.x in 1.23.0 (2026-10-22). Checked 2026-10-26: the Codex 0.164 and ADK 2.13
  release notes do not mention the 2026-07-28 protocol, and modelcontextprotocol.io has
  no client support matrix. Updated 2026-12-09: the TypeScript Claude Agent SDK
  (0.3.340, 2026-12-08) is the first SDK in the library to set a dated move off MCP SDK
  v1: `@modelcontextprotocol/sdk` is deprecated as a peer dependency and replaced by
  `@modelcontextprotocol/server` `^2.3.0` no sooner than 2026-12-15. Apps embedding MCP
  servers through it should declare the v1 package themselves or migrate. Codex 0.175
  and Gemini CLI 0.73 notes still do not mention the new protocol. Still unknown: other
  major clients, and how many servers support it.

## Sources

- [picgrep: grep for local images, with an MCP server and agent skill](../../sources/2027/01/2027-01-01-picgrep-local-image-search-mcp.md)
- [phone-cli: control real iPhones and Android phones from the CLI or MCP](../../sources/2026/12/2026-12-30-phone-cli-phone-control-mcp.md)
- [MCP reference servers v2.10.0: git token leak fix, filesystem limits](../../sources/2026/12/2026-12-28-mcp-reference-servers-v2-10.md)
- [Skills from MCP servers are now generally available](../../sources/2026/12/2026-12-23-skills-from-mcp-servers-ga.md)
- [Claude Code release 2.1.353](../../sources/2026/12/2026-12-21-claude-code-2-1-353.md)
- [Claude Platform release notes: MCP tool images beta, TLS P-384, plugin update scanning (2026-12-18)](../../sources/2026/12/2026-12-21-claude-mcp-tool-images-beta.md)
- [OpenAI Agents SDK (Python) v0.28.0](../../sources/2026/12/2026-12-21-openai-agents-sdk-0-28.md)
- [The Official Swift SDK for MCP Reaches Tier 1](../../sources/2026/12/2026-12-18-mcp-swift-sdk-tier-1.md)
- [Claude Code release 2.1.352](../../sources/2026/12/2026-12-18-claude-code-2-1-352.md)
- [List GitHub Code Quality findings with the GitHub MCP server](../../sources/2026/12/2026-12-18-github-mcp-code-quality-findings.md)
- [Claude Code release 2.1.349](../../sources/2026/12/2026-12-17-claude-code-2-1-349.md)
- [MCP Apps in the GitHub Copilot app (public preview)](../../sources/2026/12/2026-12-17-mcp-apps-github-copilot-app.md)
- [Google ADK (Python) v2.17.0](../../sources/2026/12/2026-12-17-google-adk-2-17.md)
- [droidpod: turn a spare Android phone into a remote MCP server](../../sources/2026/12/2026-12-17-droidpod-android-mcp-server.md)
- [Claude Platform release notes: API tracing for MCP and more, limited sandboxes (2026-12-15/16)](../../sources/2026/12/2026-12-16-claude-api-tracing-mcp-sandboxes.md)
- [MCP tunnels (Claude Platform docs)](../../sources/2026/12/2026-12-16-claude-mcp-tunnels-docs.md)
- [Pull request artifacts are now in public preview](../../sources/2026/12/2026-12-16-github-pr-artifacts-preview.md)
- [MCP tunnels plugin for Claude Code (claude-plugins-official)](../../sources/2026/12/2026-12-15-mcp-tunnels-plugin.md)
- [Claude Code release 2.1.347](../../sources/2026/12/2026-12-15-claude-code-2-1-347.md)
- [MCP reference servers v2.8.0: git server trusts repositories, fetch concurrency cap](../../sources/2026/12/2026-12-14-mcp-reference-servers-v2-8.md)
- [Claude Platform release notes: workload authorization grants](../../sources/2026/12/2026-12-09-claude-managed-agents-workload-grants.md)
- [Claude Agent SDK (TypeScript) v0.3.340](../../sources/2026/12/2026-12-09-claude-agent-sdk-ts-0-3-340.md)
- [MCP reference servers v2.7.0: 32 security fixes](../../sources/2026/12/2026-12-07-mcp-reference-servers-v2-7-security.md)
- [Connect Azure DevOps, Trello, Cypress, and more to Copilot](../../sources/2026/12/2026-12-04-copilot-17-new-mcp-connectors.md)
- [Claude Code release 2.1.335](../../sources/2026/12/2026-12-03-claude-code-2-1-335.md)
- [Codex CLI 0.173.0](../../sources/2026/12/2026-12-02-codex-cli-0-173.md)
- [The 2026-07-28 MCP specification](../../sources/2026/10/2026-10-04-mcp-spec-2026-07-28.md)
- [Google ADK (Python) v2.11.0](../../sources/2026/10/2026-10-04-google-adk-python-v2-11.md)
- [Claude Code 2.1.292 to 2.1.296](../../sources/2026/10/2026-10-12-claude-code-2-1-292-296.md)
- [Claude Code releases 2.1.299 and 2.1.300](../../sources/2026/10/2026-10-15-claude-code-2-1-299-300.md)
- [Claude Code releases 2.1.302 and 2.1.303](../../sources/2026/10/2026-10-19-claude-code-2-1-302-303.md)
- [Claude Code release 2.1.304](../../sources/2026/10/2026-10-20-claude-code-2-1-304.md)
- [Graphicle: code graph and memory for coding agents](../../sources/2026/10/2026-10-20-graphicle-code-graph-memory-mcp.md)
- [Claude Code releases 2.1.305 and 2.1.306](../../sources/2026/10/2026-10-21-claude-code-2-1-305-306.md)
- [Claude Code release 2.1.307](../../sources/2026/10/2026-10-22-claude-code-2-1-307.md)
- [stalemap](../../sources/2026/10/2026-10-22-stalemap-post-cutoff-dependency-changes.md)
- [MCPtoCodeMode](../../sources/2026/10/2026-10-23-mcptocodemode-mcp-code-mode-proxy.md)
- [Microsoft Agent Framework (Python) 1.23.0](../../sources/2026/10/2026-10-23-microsoft-agent-framework-python-1-23.md)
- [Claude Code releases 2.1.308 and 2.1.309](../../sources/2026/10/2026-10-23-claude-code-2-1-308-309.md)
- [Codex CLI 0.164.0](../../sources/2026/10/2026-10-26-codex-cli-0-164-presets.md)
- [Context Mode](../../sources/2026/10/2026-10-26-context-mode-tool-output-sandbox.md)
- [Google ADK (Python) v2.13.0](../../sources/2026/10/2026-10-26-google-adk-python-v2-13.md)
- [Copilot connectors](../../sources/2026/10/2026-10-29-copilot-connectors-verified-mcp.md)
- [Copilot in VS Code: Universe 2026](../../sources/2026/10/2026-10-29-copilot-vscode-universe-agent-host.md)
- [codebase-memory-mcp](../../sources/2026/10/2026-10-30-codebase-memory-mcp-code-graph.md)
- [APM: Agent Package Manager](../../sources/2026/11/2026-11-04-apm-agent-package-manager.md)
- [VS Code 1.145](../../sources/2026/11/2026-11-05-vscode-1-145-agents-mcp.md)
- [Chrome DevTools MCP](../../sources/2026/11/2026-11-05-chrome-devtools-mcp.md)
- [Apple's Xcode plugin for Claude Code](../../sources/2026/11/2026-11-06-apple-xcode-plugin-claude-code.md)
- [Claude Code release 2.1.319](../../sources/2026/11/2026-11-09-claude-code-2-1-319.md)
- [Claude Agent SDK (TypeScript) v0.3.319](../../sources/2026/11/2026-11-09-claude-agent-sdk-ts-0-3-319.md)
- [sandbox-mcp](../../sources/2026/11/2026-11-09-sandbox-mcp-windows-sandbox.md)
- [Scrapling: web scraping framework with an MCP server and agent skill](../../sources/2026/11/2026-11-11-scrapling-mcp-server-and-skill.md)
- [Context7: up-to-date library docs for coding agents](../../sources/2026/11/2026-11-11-context7-docs-for-coding-agents.md)
- [MCP reference servers 2026.11.11: security fixes](../../sources/2026/11/2026-11-12-mcp-git-filesystem-servers-security-fixes.md)
- [A More Predictable Release Cycle for MCP](../../sources/2026/11/2026-11-12-mcp-six-month-release-cycle.md)
- [MCP reference servers v2.6.0: eight security fixes](../../sources/2026/11/2026-11-30-mcp-reference-servers-v2-6-security.md)
- [Automation and more in GitHub Copilot for JetBrains](../../sources/2026/12/2026-12-01-copilot-jetbrains-automation.md)
- [Claude Agent SDK (TypeScript) v0.3.333](../../sources/2026/12/2026-12-01-claude-agent-sdk-ts-0-3-333.md)
- [Exploring File Uploads and Downloads in MCP](../../sources/2026/11/2026-11-13-mcp-file-uploads-extension.md)
- [XERJ: local search engine and MCP server for agents](../../sources/2026/11/2026-11-16-xerj-local-search-mcp-server.md)
- [Claude Code release 2.1.327](../../sources/2026/11/2026-11-18-claude-code-2-1-327.md)
- [GitHub Copilot Evals is now in public preview](../../sources/2026/11/2026-11-18-github-copilot-evals-preview.md)
- [Claude Code release 2.1.328](../../sources/2026/11/2026-11-19-claude-code-2-1-328.md)
- [Connect Supabase, Box, Calendly, and more to Copilot](../../sources/2026/11/2026-11-19-copilot-connectors-supabase-box-calendly.md)
- [REA: reverse engineering with agents](../../sources/2026/11/2026-11-19-rea-reverse-engineering-agents.md)
- [Claude Code release 2.1.329](../../sources/2026/11/2026-11-20-claude-code-2-1-329.md)
- [rust-anything: incremental Rust rewrites](../../sources/2026/11/2026-11-20-rust-anything-incremental-rust-rewrites.md)
- [How to securely connect internal Cloud Run MCP servers to Gemini Enterprise](../../sources/2026/11/2026-11-23-private-cloud-run-mcp-gemini-enterprise.md)
- [Claude Code release 2.1.332](../../sources/2026/11/2026-11-25-claude-code-2-1-332.md)
- [Apify MCP server](../../sources/2026/11/2026-11-25-apify-mcp-server.md)
- [VS Code 1.148](../../sources/2026/11/2026-11-27-vs-code-1-148-agent-sessions.md)
