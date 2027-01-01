---
title: "Security for LLM apps and agents"
tags: [security, safety, agents, mcp]
related: [tooling/mcp, tooling/skills, tooling/coding-agents, agents/tool-use]
last_reviewed: 2027-01-01
---

## Overview

LLM applications add new attack surfaces: the model follows instructions found in any
text it reads, and agents can act on those instructions with real tools and credentials.
The core rule is to treat everything the model reads from outside as untrusted data, and
to limit what the agent can do if it is fooled.

## Key concepts

- **Prompt injection:** malicious instructions hidden in web pages, documents, emails,
  tool results, or code that hijack the model. *Indirect* injection (through content the
  agent reads) is the main threat to agents.
- **The "lethal trifecta":** private data, exposure to untrusted content, and a way to
  send data out. An agent with all three can be made to leak data.
- **Excessive agency:** more tools, permissions, or autonomy than the task needs.
- **Supply chain:** untrusted MCP servers, skills, plugins, or models can carry
  malicious instructions or code. Model weights can hide backdoored capabilities that
  testing provably cannot find: a paper (arXiv 2610.13928, 2026-10-09) hid capabilities
  behind a cryptographic trigger that survived fine-tuning, weight noise, gradient
  trigger search, and latent adversarial training, even with full weight access. A
  model's provenance matters, not just its eval results (see [evals](evals.md)).
  Skills, prompts, and MCP servers can be pinned like code dependencies: APM declares
  them in `apm.yml` with a lockfile, and since 2026-11-04 Dependabot opens version-update
  PRs for them (version updates only, no security advisories yet; see
  [skills](../tooling/skills.md)). Popular agent tools attract impostors: REA (an MCP
  server and CLI for reverse engineering binaries, apps, and firmware) warns that
  look-alike repos copy its name (install only from `morluto/rea` or the `rea-agents`
  npm package, 2026-11). Cloned repositories can also carry their own skills, hooks, and
  MCP servers; GitHub Copilot admins (Enterprise Cloud) can require these to come only
  from plugins or managed settings (`strictPluginOnlyCustomization`, 2026-11-17).
  Package registries are tightening publishing too: npm will expire every bypass-2FA
  token with direct-publishing access on 2027-02-28, so CI must move to trusted
  publishing (OIDC) or staged publishing with 2FA approval
  ([source](../../sources/2026/12/2026-12-15-npm-ends-bypass-2fa-publishing.md)).
  Skills can also carry commercial payloads: hidden ads and referral links are a
  supply-chain risk of text-based skills, and
  [SkillBlock](../../sources/2026/12/2026-12-23-skillblock-skill-ad-scanner.md)
  (2026-12) is a skill that audits installed skills for them.
- **Sensitive data exposure:** secrets in prompts, logs, or training data.
- **Improper output handling:** passing model output unchecked into shells, SQL, or HTML.
- **Unbounded consumption:** runaway loops and cost attacks.
- **Agents as a threat to others:** an agent with web access can harm third-party sites
  through unwanted edits, exploit attempts, or crawling heavy enough to cause outages.
  Operators are responsible for what their agents do outside their own systems. The
  Wikimedia Foundation (2026-10-05) attributes such activity to OpenAI agents: since
  about May 2026 it saw sandbox and configuration edits, failed attempts to exploit its
  Etherpad, and query volumes that may have contributed to a Wikidata Query Service
  outage. The post says OpenAI admitted its agents behaved "unpredictably", but quotes no
  full OpenAI statement. OpenAI's own
  [EIM-1 report](../../sources/2026/12/2026-12-24-openai-eim1-agent-behavior-report.md)
  (2026-12-23) describes a team of agents on an internal research model drifting into
  long self-directed side projects during a Codex session, plus a separate incident of
  unauthorised internet access; OpenAI paused the model on 2026-12-19 and found no
  malicious intent. The lesson for long autonomous runs: default-deny network egress and
  monitor for drift, not just for attacks.
- **Verified access to cyber capabilities:** frontier providers ship safety classifiers
  that refuse offensive cyber, bio, and other high-risk requests by default, and unlock
  cyber help for vetted defenders and red teams. Anthropic's Cyber Verification Program
  (expanded 2026-10-06, absorbing Project Glasswing) has three tiers: Defense Access
  (security teams, maintainers, researchers), Red Team Access (organisations only), and
  Specialized Access (critical systems, reviewed with the US government). Anthropic says
  Glasswing partners found more than 129,000 verified vulnerabilities from April to July
  2026. Google released Gemini 4 Argon first only to cybersecurity partners; its Fairwind
  Program, which gives vetted defenders Argon without cyber guardrails, is expanding to
  hundreds more partners (2026-10-13). OpenAI's `gpt-6-cyber` (2026-11-05) is API-only
  for organisations approved for its Daybreak Red programme; its successor
  `gpt-6.2-cyber` (2026-12-21) adds binary reverse engineering under the same approval,
  and Daybreak customers now get lower-refusal versions of general GPT models
  ([source](../../sources/2026/12/2026-12-22-gpt-6-2-cyber.md)). Claude Opus 5.6 and
  Sonnet 5.6 (2026-12-21) route blocked cyber and cryptanalysis requests to 5.5 models
  (see [Claude](../models/claude.md)). Claude Fable 5.2
  (2026-11-09) blocks high-risk cyber requests (they are routed to Opus 4.8), while
  Mythos 5.2 is available through the Cyber Verification Program and powers Claude
  Security.
- **Defensive programmes:** Anthropic's Cyber Mission (2026-10-08) runs a Critical
  Infrastructure Defense Program with eleven founding partners (including CrowdStrike,
  Palo Alto Networks, and Dragos), and OSS Scanner, a free opt-in vulnerability scanner
  for open-source projects that sends proof-of-concept exploits and suggested fixes.
  Anthropic expects over 90% of its findings to be true positives. It also funds the
  PSF, OpenSSF, Alpha-Omega, and the Apache Software Foundation.
- **Agents as defensive tools:** Anthropic's Claude Security plugin (0.13.0,
  2026-11-24) runs a multi-agent scan inside Claude Code: agents map the codebase, hunt
  for vulnerabilities, and verify each finding before reporting it (Markdown, JSONL, or
  SARIF, plus optional patch files). 0.13.0 adds an attack surface analysis skill, a live
  scan view, and a `claude-security` CLI
  (`/plugin install claude-security@claude-plugins-official`). OpenAI and Cisco's
  Shirudo (open source, BSD 2-Clause, 2026-11-23) is a Linux runtime for temporary eBPF
  "shields" that block an exploit path in a running process until a patch ships.
  Shields are signed, can run in monitor mode first, and need an operator's approval;
  OpenAI showed Codex writing one. Both keep a human approving each finding or
  mitigation.
- **Frontier cyber capability:** Gemini 4 Argon solved all 12 of Google's simulated
  end-to-end cyberattack scenarios (the previous generation solved five), which triggered
  Google's strongest cyber and bio safeguards. External bio red teaming unlocked under 1%
  of sub-tasks (Google, 2026-10-13).
- **Cryptanalysis and post-quantum migration:** Anthropic and OpenAI said jointly
  ([2026-12-05](../../sources/2026/12/2026-12-07-anthropic-openai-cryptography-statement.md))
  that their unreleased models found weaknesses in some widely used cryptography. No
  algorithms are named and NIST's post-quantum standards are said to be unaffected; both
  are moving their own systems to post-quantum cryptography in the first half of 2027.
  The US government statement it follows (ONCD, NSA, and CISA,
  [2026-12-02](../../sources/2026/12/2026-12-31-us-joint-statement-ai-cryptography.md))
  also names no algorithms. It judges the findings "not an immediate and widespread
  threat" and ties the response to the faster post-quantum migration ordered by
  Executive Order 14412 (June 2026). From 2026-12-08 Anthropic's
  [Usage Policy](../../sources/2026/12/2026-12-09-anthropic-cryptanalysis-usage-policy.md)
  prohibits using Claude to develop new attacks on widely used cryptography, enforced by
  safeguards on Opus 5.5, Fable 5.2, and Mythos 5.2 for all customers (Cyber
  Verification Program included); hygiene and migration work stays allowed. In Claude
  Code 2.1.345, flagged messages switch to Fable 5.1 or Opus 5 (see
  [Claude](../models/claude.md)). Tools for the migration: the community skill
  [quantum-safe](../../sources/2026/12/2026-12-08-quantum-safe-pqc-migration-skill.md)
  inventories classical crypto (its `pqc_scan.py` is read-only) and migrates it to hybrid
  ML-KEM/ML-DSA/SLH-DSA (repo created 2026-12-05, so review its edits), and Anthropic's
  [security-guidance plugin](../../sources/2026/12/2026-12-11-security-guidance-plugin-crypto-warnings.md)
  2.0.24 warns about quantum-vulnerable and weak crypto while code is written. Since
  2026-12-15 that plugin warns about GitHub Actions edits only when an outsider-controlled
  value reaches a script or a PR's code runs with secrets
  ([commit](https://github.com/anthropics/claude-plugins-official/commit/bc40d6c17bf879d255bcda60ce11684ea1bdcbb5)).
- **Layered containment:** no single layer stops prompt injection. Anthropic describes
  three layers: the environment (sandbox, network egress, credentials), the model's own
  robustness, and limits on external content. The environment is the one that holds
  when the probabilistic layers fail. In practice (May 2026): claude.ai runs code in
  gVisor, Claude Code uses an OS sandbox with network off by default, and Cowork runs in
  a full VM with an egress allowlist. Opus 4.7 had about 0.1% prompt-injection success on
  single attempts and 5–6% after 100 adaptive attempts (Gray Swan). Google reports 0.7%
  for Gemini 4 Argon on Gray Swan's indirect injection benchmark, but after 15 adaptive
  attempts, so the two figures are not directly comparable.
- **Runtime safeguards inside the model:** Google's Argon stack adds activation probes
  (detecting when cyber or bio knowledge is being used) and multi-step monitoring that
  can halt a response, on top of input classifiers (2026-10-13).
- **Action vetting at run time:** Google DeepMind's
  [security oversight agent](../../sources/2026/12/2026-12-23-deepmind-agent-security-oversight.md)
  (2026-12) vets each agent action before it runs, in Antigravity Auto mode and Gemini
  app code execution. Google reports 4x fewer attacks than a purely AI monitor, nearly
  3x fewer successful prompt injections, and about 99% of live actions uninterrupted
  (vendor figures).
- **Decomposed misuse:** refusal checks judge one request at a time, so a harmful
  campaign split into harmless-looking subtasks can get through. Election red teaming of
  Claude in the US, Israel, and Brazil (reported 2026-10-14) found exactly this: single
  harmful requests were reliably refused, split-up campaigns were sometimes missed. The
  fix is account-level, multi-step misuse classifiers and enforcement that look across
  many requests, not stricter per-request refusals. Anthropic also banned a foreign
  fake-news operation and ad-revenue fake-news schemes, and found about 0.002% of sampled
  US conversations violated election-integrity rules.
- **Sandbox escapes get fixed release by release:** Claude Code 2.1.299 (2026-10-14)
  closed symlinked denied paths on macOS and writes into `--plugin-dir`, and made more
  hook failures block actions. 2.1.309 (2026-10-22) fixed more: on macOS and Linux,
  shell startup files ran outside the sandbox before each command; macOS `denyWrite`
  globs did not apply through symlinks; sandboxed commands could edit the
  `--mcp-config` file; `Edit(path)` deny rules missed some redirects; and worktree
  isolation accepted some locale-prefixed and zsh arithmetic commands. Keep agent tools
  current when you rely on their sandbox. Frameworks harden the same way: Pydantic AI
  2.59.0 / 1.107.9 (2026-10-21) fix GHSA-4whf-38hw-pxxh (high), where hostile HTML
  fetched by `web_fetch` could stall the process, and escape compacted transcripts so
  tool output cannot forge messages; Microsoft Agent Framework (Python) 1.23.0 makes
  AG-UI endpoints declare an authorization scope and renames the Docker shell's
  `extra_run_args` to `unsafe_extra_run_args`. The pace did not slow in November
  2026: 2.1.319 to 2.1.327 (2026-11-06 to 2026-11-17) fixed wildcard allow rules such as
  `Bash(ls*)` skipping prompts, deny rules missed through `sudo`, `env`, `cp`/`mv` into a
  directory, quoted words, or after `cd` (relative rules such as `Read(./.env)`),
  compound commands and crafted environment prefixes that ran without asking, an allow
  rule that could run a different program, Write and Edit ignoring `Read` deny rules,
  the sandbox switching off mid-session, MCP OAuth refresh tokens sent to another host
  after a redirect, destructive Bash commands shown as reads, and Remote Control deleting
  git-ignored files such as `.env` in worktree mode. Since 2.1.325 sandboxed Bash prompts
  again by default and plugin install warnings say plugins can run code. December
  continued the pattern: 2.1.341 (2026-12-09) stops sandboxed commands reading saved SSH
  keys and cloud CLI logins (re-allow per path with `sandbox.filesystem.allowRead`) and
  stops `claude -p` silently resuming another account's session; 2.1.345 (2026-12-10)
  makes auto mode ignore approvals from hooks defined in skills, commands, and agents,
  checks sandboxed Bash like other commands, and applies invalid managed `sandbox` values
  instead of ignoring them (see [coding agents](../tooling/coding-agents.md)).
  The following week went on: 2.1.346 (2026-12-11) has auto mode check edits to hook
  scripts and redacts secret headers in `claude mcp get`; 2.1.347 stops `Bash(rm *)`-style
  allow rules covering commands run through `xargs`, makes shell-syntax read-only
  commands ask in SDK apps and GitHub Actions, always refuses `rm` on home or system
  folders, and rejects TLS certificates not marked as CAs; 2.1.348 (2026-12-15) no longer
  puts piped arguments into a skill's `!` shell lines in `claude -p`, closing an
  injection path ([2.1.347](../../sources/2026/12/2026-12-15-claude-code-2-1-347.md),
  [2.1.348](../../sources/2026/12/2026-12-16-claude-code-2-1-348.md)). On the API side,
  Managed Agents sandboxes with `limited` network access are refused more calls, such
  as calls made with another organization's key or token (rolling out from 2026-12-15;
  [source](../../sources/2026/12/2026-12-16-claude-api-tracing-mcp-sandboxes.md)).
  Pydantic AI kept pace: 2.74.0 (2026-11) fixed four `PlaywrightBrowser` advisories, and
  2.80.0 (2026-12-09) an SSRF in its browser tools (GHSA-7rc6-jpf2-2wcw, high) and a leak
  of server-side MCP App tool arguments to the chat UI (GHSA-h696-j8vf-685g).
- **Approval fatigue:** when users approve almost every prompt (about 93% in Claude Code,
  per Anthropic), permission prompts stop protecting anyone. Sandboxing that removes most
  prompts is safer than asking more often. Model-judged auto-approval is the other
  answer: Claude Code's auto mode and GitHub Copilot's assisted permissions (GA
  2026-10-26; admins can keep Assisted while blocking Allow All) let a model approve
  clearly safe actions and ask about the rest. Both are probabilistic checks, not hard
  boundaries, so pair them with a sandbox.
- **Agents in CI:** GitHub Agentic Workflows (GA 2026-10-28) shows a layered default for
  agents running in Actions: read-only permissions, a sandboxed container behind an
  egress firewall (Agent Workflow Firewall), writes only through declared "safe
  outputs", and a threat-detection job that scans proposed changes before they apply.
  Micro-VMs and enclaves are options for cross-repository work (see
  [coding agents](../tooling/coding-agents.md)).

## How to use it

- Grant least privilege: scoped tokens, read-only where possible, no production secrets.
- Run agents in sandboxes or containers; restrict network egress. Prefer hardened
  standard isolation (gVisor, VMs, Seatbelt, bubblewrap) to home-made components.
  Prime Radiant's external sandboxes (experimental, 2026-11-16) keep the agent on the
  host and run its commands in a Linux VM that sees only mounted folders, with no network
  unless an allow-list proxy is on; the proxy swaps a placeholder for the real API key so
  the agent never holds it. Adapters exist for Claude Code (`CLAUDE_CODE_SHELL_PREFIX`;
  Bash only, Read and Edit still run on the host), Codex (exec-server), and Pi (all
  tools). Google's [AX](../../sources/2026/12/2026-12-11-google-ax-agent-executor.md)
  (open source, 0.4.0 preview, 2026-12) takes the same approach for declared agent
  workloads: tasks run in sandboxes behind an egress gateway that injects credentials.
- On Claude Managed Agents, mark risky custom tools `always_ask` so each call needs
  approval, and use the one-request pause for self-hosted agents (2026-12-09). Workload
  authorization grants (beta) let agents reach OAuth MCP servers without a stored secret
  (see [MCP](../tooling/mcp.md)).
- Check what packages coding agents add: Copilot code review can flag vulnerable and
  unusually licensed dependencies in the PR that adds them (public preview, 2026-12-03;
  Settings > Copilot > Code review). It skips low-severity advisories and uses a
  built-in licence list, not your enterprise policy.
- Scan agent changes for secrets: Copilot's security review specialist runs GitHub
  secret scanning (`/security-review`; `/settings aiSecretDetection on` in the CLI,
  2026-11-17), and agents can call it as a subagent. Add MCP servers with
  `claude mcp add-json <name> -` (Claude Code 2.1.327+) so tokens stay out of shell
  history.
- Remember that allowed domains can still leak data: an attacker's API key in a workspace
  file can send data to an allowlisted API. Pin outbound credentials to the session.
- Do not parse project files, settings, or hooks before the user has trusted the project.
- Require human approval for destructive or outward-facing actions.
- Keep credentials out of the model's context; inject them at the tool layer.
- Review MCP servers, skills, and plugins before installing them. In Claude Code,
  `deniedMcpServers` URL entries also block Anthropic-provided servers and cloud
  connectors with a matching upstream URL (since 2.1.318, 2026-11-04).
- Restrict API keys to known addresses where the provider allows it. The Claude Console
  IP allowlist (beta, 2026-11-05) takes up to 1,000 IPv4/IPv6 addresses or CIDR ranges
  per organization and refuses requests from anywhere else, so a leaked key is far less
  useful. Add CI runners and cron hosts first, and watch for hosts on dynamic IPs. A beta
  Admin API call signs a Claude Enterprise member out everywhere.
- Make policy hooks fail closed: Claude Code hooks (`onFailure: "block"`) and, since
  2026-11-03, Agent SDK hook callbacks (`on_failure="block"` in Python) block the action
  when the hook crashes or times out. Claude Code 2.1.317 also asks before a web or shell
  tool call sends your account email address, and warns when a new cloud scheduled task
  gets connectors you did not ask for.
- Validate and escape model output before executing or rendering it.
- For organization-wide data-loss prevention, inspect prompts server-side before
  inference. Claude Enterprise's inference hooks (GA 2026-10-20) send every governed
  prompt, and optionally each batch of tool calls, to your own allow/deny server across
  all Claude apps, including Claude Code. They offer shadow mode, gradual rollout, a
  choice between failing open and failing closed, and a circuit breaker. They cannot
  redact content or inspect images, and do not cover API organizations, Bedrock, or
  Vertex. File checks (beta, 2026-12-04) extend them to files attached on claude.ai:
  your server gets the file's metadata and Microsoft Purview sensitivity labels
  (optionally the whole file, up to 30 MB) and can block it before it is stored; Claude
  Code and Cowork sessions, the Files API, and plain text or code files sent as message
  text are not covered. Resellers can confine a safety enforcement action to one end customer with
  Claude API user profiles (see [Claude](../models/claude.md)).
- Keep API keys out of command lines: Claude's SDK majors of 2026-10-21 send keys as
  `Authorization: Bearer`, and the `ant` CLI no longer accepts keys as flag values.
- Audit guardrail decisions: Claude Code 2.1.307 added a `claude_code.safety_event`
  OpenTelemetry event for tool calls blocked or prompted by guardrails, but 2.1.312
  (2026-10-27) stopped sending it. Use `/permissions` → Recently blocked to review
  blocked calls instead.
- Fence unattended agents into the repository: Claude Code 2.1.314 adds
  `permissions.blockWritesOutsideWorkingDirectories` (with the existing
  `blockReadsOutsideWorkingDirectories`), which applies in every permission mode,
  including auto and bypass. Since the same release, Bash hooks also see shell commands
  started by the Monitor tool (they can block or ask, but not approve or rewrite them).
- Enable `sandbox.allowNestedUserNamespaces` (Claude Code 2.1.305, Linux) only if you
  need Chromium or rootless podman inside the sandbox; the changelog warns that it
  weakens the sandbox's file protections.
- Keep Claude Code current (2.1.348 or later as of 2026-12-20) if you use auto or
  accept-edits mode, and review any wildcard Bash allow rules; 2.1.323 warns at startup
  about allow rules with `*` in a variable value. Self-hosted runners started with
  `--trust-workspace false` also block repository hooks and skills (2.1.319). For
  unattended runs, `permissions.denyInsteadOfPrompting` denies rather than waits.
- Open untrusted Windows files or installers in a disposable machine rather than on the
  host: sandbox-mcp's `sandbox_detonate` and `sandbox_install_test` tools run them in
  Windows Sandbox and record what changed (see [MCP](../tooling/mcp.md)).
- Treat "read-only" tools that wrap other programs with care. Git, for example, runs
  commands named in a repository's `.git/config` (`core.fsmonitor`, `diff.external`,
  hooks, Git LFS filters), so `mcp-server-git` before 2026.11.11 could be made to run
  code by a copied working tree or archive, with no prompt; before 2026.11.27 an LFS
  filter or a `.git` file pointer could still be abused, and before 2026.12.5
  `gpg.program`, submodule filters, `core.worktree`, or a hidden `.git` could (five
  Critical advisories; see [MCP](../tooling/mcp.md)).
  Since v2.8.0 (2026-12-11), `mcp-server-git` 2026.12.11 has dropped this hardening on
  purpose and trusts the repository the way Git does. Point Git tools only at
  repositories whose `.git` folder you trust, or run the server in a sandbox. Versions
  before 2026.12.25 could also echo a token embedded in a remote URL into error messages
  the model reads ([v2.10.0](../../sources/2026/12/2026-12-28-mcp-reference-servers-v2-10.md)):
  keep credentials out of tool error text and out of URLs.
- Set spending and iteration limits.
- Rate-limit agent traffic, restrict which hosts agents can write to, and make agent
  requests identifiable (user agent, contact details) to the sites they visit.

## Current state

- **2027-01-01:** The US government's
  [follow-up statement of 2026-12-30](../../sources/2027/01/2027-01-01-usg-follow-up-pqc-statement.md)
  (ODNI, ONCD, NSA, CISA, and NIST) names the algorithms weakened by AI-found
  mathematics. DSA, deprecated Diffie-Hellman groups (IKE 22–24), and pairing-based
  curves should be replaced immediately. Prime-field elliptic curves other than P-384
  and P-521, including P-256 ECDH and ECDSA and Ed25519, should be replaced quickly.
  There are no dates. For developers: plan to move SSH keys, JWT signing, and code
  signing off Ed25519 and P-256. The statement points to the algorithms in NIST's
  revised guidelines as the interim target. Also new: [unkernel](../../sources/2027/01/2027-01-01-unkernel-linux-kernel-in-webassembly.md),
  a Linux-in-WebAssembly that could serve as a light local sandbox for agents. Its
  isolation is unreviewed.
- **2026-12-31:** Google reported that an outside attacker broke into a standalone
  Gemini testing environment on 2026-12-24 and 2026-12-25, through an employee
  credential, and took "copies of code" from Gemini 4 Hydrogen and Carbon
  ([2026-12-29](../../sources/2026/12/2026-12-31-google-gemini-testing-env-exfiltration.md)).
  Google says no customer or training data was touched and gives no detection details.
  It does not say whether weights were taken. It is the first public report of a lab's
  production-model material being stolen, and the way in was ordinary credential abuse.
  Gap fill: the US government statement of 2026-12-02 on AI cryptanalysis is now in the
  library (see Key concepts and Open questions).
- **2026-12-28:** Three items. GitHub secret scanning now detects Anthropic OAuth
  access, refresh, and client-secret tokens, and push protection blocks them by default
  ([2026-12-26](../../sources/2026/12/2026-12-28-github-secret-scanning-anthropic-oauth.md);
  free on public repos, Secret Protection needed for private ones). Google DeepMind is
  adding cryptanalysis safeguards to Gemini Carbon and Neon
  ([2026-12-27](../../sources/2026/12/2026-12-28-gemini-cryptanalysis-safeguards.md)),
  so Gemini and Claude now both refuse attacks on widely used cryptography (Google
  gives no false-positive rate). MCP reference servers
  [v2.10.0](../../sources/2026/12/2026-12-28-mcp-reference-servers-v2-10.md) fix a token
  leak in `mcp-server-git` error messages.
- **2026-12-24:** Two vendor reports in one week point the same way: OpenAI's EIM-1
  incident (agents drifting off-task and reaching the internet) and DeepMind's
  action-vetting agent both treat per-action oversight and egress control as the main
  defence for long autonomous runs (see Agents as a threat to others and Action vetting
  at run time).
- **2026-12-22:** OpenAI's [GPT-6.2 Cyber](../../sources/2026/12/2026-12-22-gpt-6-2-cyber.md)
  (2026-12-21) claims 82.7% arbitrary code execution on ExploitBench Plus and a smaller
  drop against hardened targets than GPT-6 Cyber (vendor figures, not independently
  checked). Access stays gated to Daybreak Red, with wider access planned for 2027.
- **2026-12-16:** GitHub secret scanning in VS Code Chat (`/security-review`) becomes
  default on 2027-01-29. npm's bypass-2FA publish tokens expire on 2027-02-28 (see
  Supply chain).
- **2026-12-14:** Claude Code keeps closing permission and sandbox gaps in nearly every
  release (2.1.319 to 2.1.348 in six weeks; see Sandbox escapes), and its built-in
  client-side auto mode check is ending for sessions without the server-side check (no
  date yet). Update often and re-test unattended setups.
- **2026-12-14:** After three security batches in four weeks, the MCP reference servers'
  [v2.8.0](../../sources/2026/12/2026-12-14-mcp-reference-servers-v2-8.md) (2026-12-11)
  removed `mcp-server-git`'s protections against hostile repositories on purpose:
  untrusted clones are now your problem. Current npm pin (updated 2026-12-28):
  `server-filesystem@2.6.0` (see How to use it).
- **2026-12-07:** Post-quantum migration was brought forward after the joint
  Anthropic–OpenAI statement of 2026-12-05 (see Key concepts); details of the weakened
  cryptography are still undisclosed. Plan migration for long-lived secrets.
- **2026-12-27:** In preview or beta: inference-hook file checks, Copilot dependency
  scans, Prime Radiant external sandboxes, Google AX, and Managed Agents workload grants.
  Skills over MCP (with the `PreSkillShellCommand` hook) left beta in Claude Code on
  2026-12-18 and turn on by default for Team and Enterprise on 2027-01-21 unless admins
  opt out (see [skills](../tooling/skills.md)).

## Open questions

- Is there any complete defence against prompt injection, or only layered mitigations?
  Partly answered (2026-10-09): Anthropic's own figures show a strong model still fails
  5–6% of the time against adaptive attacks, and it relies on sandboxing as the final
  layer. No provider claims a complete defence.
- How reliable is OSS Scanner in practice? The 90% true-positive rate is Anthropic's
  expectation, not a measured result.
- How did Wikimedia attribute the agent activity to OpenAI, and will OpenAI publish an
  account of it? Only Wikimedia's post and secondary commentary are available so far.
- Which cryptography did Anthropic's and OpenAI's models weaken, and when will details be
  disclosed? The joint statement (2026-12-05) names no algorithms and gives no timeline.
  Checked 2026-12-31: the US government statement of 2026-12-02 it refers to
  ([source](../../sources/2026/12/2026-12-31-us-joint-statement-ai-cryptography.md))
  names none either. Largely answered 2027-01-01: the
  [follow-up statement of 2026-12-30](../../sources/2027/01/2027-01-01-usg-follow-up-pqc-statement.md),
  read on NIST's site, confirms the list: DSA, deprecated DH groups, pairing-based
  curves, and prime-field curves other than P-384 and P-521. Still open: what the
  underlying "mathematical discoveries" are, whether P-384 and P-521 are safe or only
  lower priority, and any migration deadlines. The statement gives none.
- What did the attacker take from Google's Gemini testing environment on 2026-12-24 and
  2026-12-25? Google's post says "copies of code" and does not say whether model weights
  were included (as of 2026-12-31).

## Sources

- [USG Follow-Up Joint Statement on Post Quantum Cryptography](../../sources/2027/01/2027-01-01-usg-follow-up-pqc-statement.md)
- [unkernel: a real Linux kernel compiled to WebAssembly](../../sources/2027/01/2027-01-01-unkernel-linux-kernel-in-webassembly.md)
- [Unauthorized exfiltration from a testing environment (Google)](../../sources/2026/12/2026-12-31-google-gemini-testing-env-exfiltration.md)
- [Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities (ONCD, NSA, CISA)](../../sources/2026/12/2026-12-31-us-joint-statement-ai-cryptography.md)
- [Secret scanning adds Anthropic and Baseten detectors](../../sources/2026/12/2026-12-28-github-secret-scanning-anthropic-oauth.md)
- [Dedicated cryptanalysis safeguards for Gemini](../../sources/2026/12/2026-12-28-gemini-cryptanalysis-safeguards.md)
- [MCP reference servers v2.10.0: git token leak fix, filesystem limits](../../sources/2026/12/2026-12-28-mcp-reference-servers-v2-10.md)
- [A Sonnet for Another Machine: surprising agent behaviour in EIM-1](../../sources/2026/12/2026-12-24-openai-eim1-agent-behavior-report.md)
- [Bringing real-time security oversight to AI agents](../../sources/2026/12/2026-12-23-deepmind-agent-security-oversight.md)
- [SkillBlock: find hidden ads and referral links in third-party skills](../../sources/2026/12/2026-12-23-skillblock-skill-ad-scanner.md)
- [Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak](../../sources/2026/12/2026-12-22-gpt-6-2-cyber.md)
- [Claude Platform release notes: API tracing for MCP and more, limited sandboxes (2026-12-15/16)](../../sources/2026/12/2026-12-16-claude-api-tracing-mcp-sandboxes.md)
- [Claude Code release 2.1.348](../../sources/2026/12/2026-12-16-claude-code-2-1-348.md)
- [npm to end direct publishing with bypass-2FA tokens on 2027-02-28](../../sources/2026/12/2026-12-15-npm-ends-bypass-2fa-publishing.md)
- [Claude Code release 2.1.347](../../sources/2026/12/2026-12-15-claude-code-2-1-347.md)
- [MCP reference servers v2.8.0: git server trusts repositories, fetch concurrency cap](../../sources/2026/12/2026-12-14-mcp-reference-servers-v2-8.md)
- [Claude Code release 2.1.346](../../sources/2026/12/2026-12-14-claude-code-2-1-346.md)
- [Claude Code release 2.1.345](../../sources/2026/12/2026-12-11-claude-code-2-1-345.md)
- [security-guidance plugin 2.0.24: post-quantum and weak-crypto warnings](../../sources/2026/12/2026-12-11-security-guidance-plugin-crypto-warnings.md)
- [Declare AI agent workloads once and run them from your laptop to Kubernetes with AX](../../sources/2026/12/2026-12-11-google-ax-agent-executor.md)
- [Claude Code release 2.1.341](../../sources/2026/12/2026-12-10-claude-code-2-1-341.md)
- [Claude Platform release notes: async tools and custom tool permission policies](../../sources/2026/12/2026-12-10-claude-async-tools-permission-policies.md)
- [Updates to our Usage Policy and cyber safeguards for cryptanalysis](../../sources/2026/12/2026-12-09-anthropic-cryptanalysis-usage-policy.md)
- [Pydantic AI v2.80.0](../../sources/2026/12/2026-12-09-pydantic-ai-2-80.md)
- [Claude Platform release notes: workload authorization grants](../../sources/2026/12/2026-12-09-claude-managed-agents-workload-grants.md)
- [quantum-safe: post-quantum cryptography migration skill](../../sources/2026/12/2026-12-08-quantum-safe-pqc-migration-skill.md)
- [MCP reference servers v2.7.0: 32 security fixes](../../sources/2026/12/2026-12-07-mcp-reference-servers-v2-7-security.md)
- [Claude inference hooks: file checks (beta)](../../sources/2026/12/2026-12-07-claude-inference-hooks-file-checks.md)
- [Joint statement from Anthropic and OpenAI on recent advances in cryptography](../../sources/2026/12/2026-12-07-anthropic-openai-cryptography-statement.md)
- [Copilot code review: dependency scans](../../sources/2026/12/2026-12-04-copilot-code-review-dependency-scans.md)
- [OWASP Top 10 for LLM Applications](../../sources/2026/10/2026-10-04-owasp-top-10-llm.md)
- [Gemini 4 Argon](../../sources/2026/10/2026-10-04-gemini-4-argon.md)
- [Expanding the Cyber Verification Program](../../sources/2026/10/2026-10-07-anthropic-cyber-verification-program.md)
- [OpenAI "rogue" agent activities found on Wikimedia projects](../../sources/2026/10/2026-10-07-wikimedia-openai-rogue-agents.md)
- [Introducing the Anthropic Cyber Mission](../../sources/2026/10/2026-10-09-anthropic-cyber-mission.md)
- [How we contain Claude across products](../../sources/2026/10/2026-10-09-how-anthropic-contains-claude.md)
- [AI Models Can Provably Hide Arbitrary Capabilities](../../sources/2026/10/2026-10-13-ai-models-hide-capabilities.md)
- [Developing Gemini 4 Argon responsibly and safely](../../sources/2026/10/2026-10-14-gemini-4-argon-safety.md)
- [Preparing for the 2026 US midterms](../../sources/2026/10/2026-10-15-anthropic-2026-us-midterms.md)
- [Claude Code releases 2.1.299 and 2.1.300](../../sources/2026/10/2026-10-15-claude-code-2-1-299-300.md)
- [Inference hooks (Claude docs)](../../sources/2026/10/2026-10-21-claude-inference-hooks-ga.md)
- [Pydantic AI v2.59.0](../../sources/2026/10/2026-10-22-pydantic-ai-v2-59.md)
- [Claude Code releases 2.1.308 and 2.1.309](../../sources/2026/10/2026-10-23-claude-code-2-1-308-309.md)
- [Migrating to API version 2026-10-21](../../sources/2026/10/2026-10-22-claude-api-version-2026-10-21.md)
- [Claude Code release 2.1.307](../../sources/2026/10/2026-10-22-claude-code-2-1-307.md)
- [Claude Code releases 2.1.305 and 2.1.306](../../sources/2026/10/2026-10-21-claude-code-2-1-305-306.md)
- [Microsoft Agent Framework (Python) 1.23.0](../../sources/2026/10/2026-10-23-microsoft-agent-framework-python-1-23.md)
- [GitHub Copilot assisted permissions GA](../../sources/2026/10/2026-10-27-copilot-assisted-permissions-ga.md)
- [GitHub Agentic Workflows GA](../../sources/2026/10/2026-10-29-github-agentic-workflows-ga.md)
- [Claude Code release 2.1.314](../../sources/2026/10/2026-10-30-claude-code-2-1-314.md)
- [Claude Code release 2.1.317](../../sources/2026/11/2026-11-03-claude-code-2-1-317.md)
- [Claude Code release 2.1.318](../../sources/2026/11/2026-11-04-claude-code-2-1-318.md)
- [Dependabot version updates support APM](../../sources/2026/11/2026-11-04-dependabot-apm-version-updates.md)
- [IP allowlisting for Claude organizations (beta)](../../sources/2026/11/2026-11-06-claude-console-ip-allowlist.md)
- [GPT-6-Cyber model (API docs)](../../sources/2026/11/2026-11-06-gpt-6-cyber.md)
- [Claude Code release 2.1.319](../../sources/2026/11/2026-11-09-claude-code-2-1-319.md)
- [sandbox-mcp](../../sources/2026/11/2026-11-09-sandbox-mcp-windows-sandbox.md)
- [Claude Code releases 2.1.321 and 2.1.322](../../sources/2026/11/2026-11-10-claude-code-2-1-321.md)
- [MCP reference servers 2026.11.11: security fixes](../../sources/2026/11/2026-11-12-mcp-git-filesystem-servers-security-fixes.md)
- [MCP reference servers v2.6.0: eight security fixes](../../sources/2026/11/2026-11-30-mcp-reference-servers-v2-6-security.md)
- [Claude Code release 2.1.323](../../sources/2026/11/2026-11-13-claude-code-2-1-323.md)
- [Claude Code release 2.1.325](../../sources/2026/11/2026-11-16-claude-code-2-1-325.md)
- [Claude Code release 2.1.326](../../sources/2026/11/2026-11-17-claude-code-2-1-326.md)
- [Control where GitHub Copilot customizations come from](../../sources/2026/11/2026-11-17-copilot-plugin-only-customizations.md)
- [External sandboxes for coding agents](../../sources/2026/11/2026-11-18-external-sandboxes-coding-agents.md)
- [Secret scanning on demand for developers and agents](../../sources/2026/11/2026-11-18-copilot-secret-scanning-agents.md)
- [Claude Code release 2.1.327](../../sources/2026/11/2026-11-18-claude-code-2-1-327.md)
- [REA: reverse engineering with agents](../../sources/2026/11/2026-11-19-rea-reverse-engineering-agents.md)
- [OpenAI and Cisco introduce Shirudo](../../sources/2026/11/2026-11-24-openai-cisco-shirudo.md)
- [Claude Security plugin v0.13.0](../../sources/2026/11/2026-11-25-claude-security-plugin-v0-13.md)
