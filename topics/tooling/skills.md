---
title: "Agent skills"
tags: [skills, agents, anthropic]
related: [tooling/mcp, agents/tool-use, tooling/coding-agents]
last_reviewed: 2027-01-01
---

## Overview

A skill is a folder of instructions, scripts, and reference files that teaches an agent
how to do a specific job: fill in a PDF form, follow a company style guide, run a
deployment. The agent sees only each skill's name and description until a task needs it,
then loads the rest. Skills package *know-how*; [MCP](mcp.md) provides *connections*.

## Key concepts

- **`SKILL.md`:** the entry file, with frontmatter (`name`, `description`) and the
  instructions in Markdown.
- **Progressive disclosure:** metadata always loaded, body loaded when relevant, extra
  files and scripts read or run only when needed. Many skills can be installed at little
  context cost.
- **Scripts:** skills can include code the agent runs instead of generating it each time.
- **Where they run:** Claude apps, Claude Code (project, user, and plugin skills), the
  Claude API (with code execution, including through Google Cloud since 2026-10-22), and
  Managed Agents, plus the other agents that follow the open standard.
- **Open standard:** Agent Skills has been an open standard (spec at agentskills.io)
  since December 2025, and since 2026-10-22 the Agentic AI Foundation (Linux Foundation)
  governs it, as it does MCP. Anthropic counts over 70 platforms that load skills,
  including ChatGPT, Codex, Cursor, GitHub Copilot, and VS Code, so a skill is portable
  across agents.
- **Plugins:** bundles of skills, commands, hooks, agents, and MCP servers that can be
  shared through marketplaces (Claude Code plugins). Since Claude Code 2.1.323
  (2026-11-12) a plugin can declare the versions it supports with
  `engines["claude-code"]` in `plugin.json`; outside that range it is not installed,
  updated, or loaded. `claude plugin validate` type-checks TypeScript hook modules
  (`--strict` fails on findings), and a plugin's `agent` setting is deprecated. Authors
  who rely on recent hook or mod features should add an `engines` range. For
  organizations, the Claude Plugins API is GA since 2026-12-14: Claude Enterprise admins
  upload plugin versions from CI, pin or roll back the served version, and mark plugins
  `required`, `auto_install`, `available`, or `not_available` per organization or group.
  Without the beta header, `content_scan.reason` values use underscores instead of
  hyphens ([source](../../sources/2026/12/2026-12-15-claude-plugins-api-ga.md)).
- **Skills served by MCP servers:** an MCP server can serve skills, shown as
  `server:skill`, so a team ships skills with its tools from one server (SEP-2640).
  Claude Code added this as a beta in 2.1.332 (2026-11-25) and made it generally
  available in [2.1.353](../../sources/2026/12/2026-12-21-claude-code-2-1-353.md)
  (2026-12-18); nothing needs enabling beyond connecting the server. VS Code 1.148
  (2026-11-25) lets extensions show them too, and Microsoft Agent Framework .NET 1.29
  (2026-12-07) replaced its archive-based skill discovery with the MCP skills extension
  ([source](../../sources/2026/12/2026-12-21-microsoft-agent-framework-dotnet-1-29.md)).
  Pydantic AI 2.85 (2026-12-28) reads them with `MCP(..., include_skills=True)` and loads
  them as deferred capabilities
  ([source](../../sources/2026/12/2026-12-29-pydantic-ai-2-85.md)).
  Anthropic's [GA announcement](../../sources/2026/12/2026-12-23-skills-from-mcp-servers-ga.md)
  (2026-12-22) names them `/<server>:<skill>`, turns them on for Pro, Max, and Ultra, and
  changes the Team and Enterprise default on 2027-01-21: admins who want them off must
  set `Skills over MCP` and `disableDirectMcpSkills` before then. `/skill-doctor` shows
  what each loaded skill costs in context. The `PreSkillShellCommand` hook (2.1.332)
  fires before a skill runs a shell command, a control point for third-party skills.
- **Skills in unattended runs:** since Claude Code 2.1.325 (2026-11-13) scheduled tasks
  and `/loop` ask before running a skill that declares `allowed-tools` or hooks; add
  `Skill(name)` to `permissions.allow` for unattended use.
- **Skills API:** `/v1/skills` manages skills on the Claude API; it is generally
  available and no longer needs the beta header (as of 2026-10-04).
- **Long sessions in Claude Code:** since 2.1.304 (2026-10-19) the full skill list is
  resent after compaction, so skills stay discoverable; `/reload-skills` sends only new
  or changed skills, and one source can register at most 1,024 skill hooks per session.
  Since 2.1.309 a skill in an `--add-dir` folder whose name clashes with another is
  offered as `<folder>:<name>`, and since 2.1.312 `paths:` skills are found after a `cd`.
- **Example third-party skill:** Dashboard Design (MIT, 2026-10-21) builds and critiques
  analytics dashboards (web and SwiftUI) with a screenshot QA pass. Install it with
  `/plugin marketplace add abdiraimov-otabek/dashboard-design-skill`, then
  `/plugin install dashboard-design@dashboard-design-skill`. It adds a promotional
  sign-off once per conversation unless you turn it off.
- **Learning skill:** rederive (MIT) teaches you a codebase by having you work out its
  design decisions yourself, while a background agent maps the repo. It works with about
  25 agents: `npx skills add EricJujianZou/rederive` (add `-g` for all projects), then
  `/rederive`. In Claude Code you can also run
  `/plugin marketplace add EricJujianZou/rederive`.
- **Language skill pack:** BeautifulRust (MIT) has three Rust skills (write, review with
  cited findings, port from other languages tests-first) plus a matching clippy config
  for CI: `/plugin marketplace add morganlinton/BeautifulRust`, then
  `/plugin install beautiful-rust@beautiful-rust`; for Codex, copy `skills/rust-*` into
  `~/.agents/skills/`. Its author reports Codex CLI's pass rate on 85 Rust tasks rising
  from 53 to 76 with the skills (single run, graded by a Claude model).
- **Diagram skill:** Archify (Apache-2.0) turns a plan or codebase into an interactive,
  self-contained HTML diagram (architecture, sequence, ERD, timeline, and more) with PNG
  and PDF export: `npx skills add tt-a1i/archify -g`.
- **Process skill packs:** Addy Osmani's agent-skills (MIT, 25 skills) covers the whole
  lifecycle from spec to ship, with `/spec`, `/plan`, `/build`, `/test`, `/review`, and
  `/ship` commands: `/plugin marketplace add addyosmani/agent-skills`, then
  `/plugin install agent-skills@addy-agent-skills` (Codex:
  `codex plugin marketplace add addyosmani/agent-skills`; others:
  `npx skills add addyosmani/agent-skills`). MiniMax's mcode-stack (MIT, new in October
  2026) shares its coding-agent team's own skills for planning, context management, and
  long sessions: `/plugin marketplace add MiniMax-AI/mcode-stack`, then
  `/plugin install ronny@mcode-stack`. Google's Elephant-Goldfish Model (EGM,
  Apache-2.0, 2026-11) is a design-before-code pack: Brainstorm, Draft, Review (fresh
  subagents with no conversation history look for unstated assumptions), Resolve,
  Bootstrap, and Drift report (docs against code):
  `claude plugin marketplace add google/elephant-goldfish-model`, then
  `claude plugin install egm@egm` (Codex: `codex plugin marketplace add
  google/elephant-goldfish-model`, then `codex plugin add egm@egm`); commands start with
  `/egm:`.
- **Front-end design pack:** Impeccable (Apache-2.0, grown from Anthropic's
  frontend-design skill) gives agents 24 design commands, such as `critique`, `audit`,
  `polish`, `bolder`, and `live`, plus a 62-rule detector for generic "AI slop" styling
  that needs no LLM (`npx impeccable detect`). Install with `npx impeccable install`, then
  `/impeccable init`; in Claude Code, `/plugin marketplace add pbakaus/impeccable` also
  works. Use as `/impeccable critique the pricing cards`. For whole company websites,
  Taste Skill (MIT) runs a fixed workflow instead: classify the business, pick palette,
  fonts, and hero layout, then verify the page in headless Chrome
  (`/plugin marketplace add Leonxlnx/taste-skill`, then
  `/plugin install taste-skill@taste-skill`; Codex and `npx skills` also supported).
  For the design process rather than polish, craft (MIT, new in November 2026, early)
  writes a design brief to `DESIGN.md`, draws every screen state, explores three
  directions, and critiques the rendered result, targeting Paper, Figma, or HTML
  (`/plugin marketplace add diego3g/craft`, then `/plugin install craft@craft`; others:
  `npx skills add diego3g/craft -a codex`).
- **Office documents:** Anthropic's docx, pptx, xlsx, and pdf skills
  (`/plugin marketplace add anthropics/skills`, then
  `/plugin install document-skills@anthropic-agent-skills`) were updated on 2026-11-14
  with stricter validation and tracked-changes checks, new pptx helpers
  (`slide_text.py`, `apply_theme.js`), and an xlsx `recalc.py` that writes back only
  computed values.
- **Writing skill:** Humanizer (MIT) rewrites AI-sounding prose against 26 patterns from
  Wikipedia's "Signs of AI writing", edits only prose when pointed at a file, and asks
  rather than inventing facts: `/plugin marketplace add blader/humanizer`, then
  `/plugin install humanizer@humanizer` (others:
  `npx skills add blader/humanizer --global --agent '*'`).
- **Skills as project dependencies:** Microsoft's APM (Agent Package Manager) declares
  skills, prompts, instructions, plugins, and MCP servers in `apm.yml`; `apm install`
  deploys them to Claude Code, Codex, Copilot, Cursor, Gemini, and others, and
  `apm.lock.yaml` pins content hashes. Installs scan for hidden Unicode and can enforce
  an `apm-policy.yml`. Since 2026-11-03 Dependabot opens update PRs for `apm.yml`
  dependencies (version updates only, all GitHub plans).
- **Team adoption kit:** Anthropic's Champion Kit plugin (2026-11-06,
  `claude plugin install champion-kit@claude-plugins-official`) adds seven skills for
  spreading Claude Code in a team (hackathons, office hours, a maturity report).
  `/champion-kit:patterns` finds repeated work worth turning into skills or `CLAUDE.md`
  rules, which also helps a solo user. Its design is a useful model: reading goes
  through a read-only subagent with no shell or edit tools, and the plugin adds no hooks
  or MCP servers.
- **Governance of the standard:** since the donation to the AAIF (2026-10-22),
  maintainers from Anthropic, Google, OpenAI, and others steer the spec. Anthropic
  reports about 1 million skills published and nearly 280 million installs.
- **Bundled skills:** Claude Code ships some skills itself; since 2.1.309 its
  `/claude-api` skill builds Managed Agents teams on `multiagent_20261001`, and dataviz
  checks APCA contrast. Since 2.1.321 (2026-11-09), `.claude/skills` folders inside
  `~/.claude/plugins` no longer load when Claude works on files there, and headless
  sessions reload mods in `.claude/skills` when their files change.
- **Discovery in Copilot:** VS Code's customizations browser (preview, 2026-10-28)
  lists skills, MCP servers, and plugins from available sources in one place, and a repo
  can suggest default plugins in `.github/copilot/settings.json`. Since 2026-11-16,
  GitHub Enterprise Cloud admins can set `strictPluginOnlyCustomization` so Copilot
  skills, custom agents, hooks, MCP servers, and executable extensions load only from
  plugins or managed settings, not from user or project files (pair with
  `strictKnownMarketplaces` to limit marketplaces; Copilot Business and Enterprise).
  Since 2026-11-18 (GA, Business and Enterprise), a team maintainer can pick Agent
  Plugins from built-in, enterprise, or repository-hosted marketplaces that are on by
  default for the team's members in VS Code, the Copilot app, and Copilot CLI
  (team → **Customize Copilot**); organization and enterprise policy still wins. Since
  2026-12-18, personal skills, custom agents, and instructions in a `.copilot` folder of
  your dotfiles repo sync to Copilot cloud sessions (turn on "Sync your customizations to
  the cloud" in Copilot coding agent settings; github.com and GHE Cloud;
  [source](../../sources/2026/12/2026-12-18-copilot-cloud-dotfiles-customizations.md)).
- **Research skill pack:** ARIS (Auto-claude-code-research-in-sleep, about 19.5k stars
  on 2026-11-20) bundles about 83 Markdown skills for ML research (literature,
  experiments, review, rebuttals, slides) with a loop where one model does the work and
  another reviews it: `claude plugin marketplace add
  wanshuiyin/Auto-claude-code-research-in-sleep`, then `claude plugin install aris@aris`
  and `/aris:setup`.
- **Writing less code:** Ponytail (plugin and skill, 2026-11) makes agents write the
  smallest change that works and adds review and audit commands (see
  [coding agents](coding-agents.md)). Its star count (about 189,000 but only 449
  watchers) looks inflated, so judge it by its `SKILL.md`.
- **Code review as skills:** Alibaba's Open Code Review installs as skills
  (`npx skills add alibaba/open-code-review`). Its `open-code-review-delegate` skill
  lets the host agent run the review with OCR's file selection and rules, without a
  separate API key (see [coding agents](coding-agents.md)). For security review,
  Anthropic's Claude Security plugin (v0.13.0, 2026-11-24) adds an
  `attack-surface-analysis` skill to its multi-agent scans
  (`/plugin install claude-security@claude-plugins-official`; see
  [security](../practices/security.md)).
- **CI and framework packs:** joggernaut (MIT, 2026-11) has seven skills that diagnose
  slow or flaky GitHub Actions CI, apply a fix, and measure it
  (`/plugin marketplace add usejog/joggernaut`, then `/plugin install jog@joggernaut`).
  The NestJS team ships six official skills for NestJS 12
  (`npx @nestjs/skills add --agent claude`, or the `nestjs@nestjs` plugin), an example
  of framework vendors publishing their own skills.
- **Research and media packs:** last30days (MIT, v4.8.1 on 2026-11-28) researches a
  topic over the past 30 days on Reddit, X, YouTube, Hacker News, Polymarket, GitHub,
  and the web, and writes a cited brief (`/plugin marketplace add
  mvanhorn/last30days-skill`, then `/plugin install last30days`; needs Python 3.12+ and
  Node). It can use browser cookies and any provider keys in your environment, so run
  `--preflight` and enable only the sources you need. HyperFrames (HeyGen, Apache-2.0,
  v0.10.0 on 2026-11-30) lets an agent write video as HTML and render MP4 locally with
  headless Chrome and FFmpeg (`npx skills add heygen-com/hyperframes`, or
  `claude plugin marketplace add heygen-com/hyperframes` then
  `claude plugin install hyperframes@hyperframes`; needs Node 22.19+).
- **Workflow packs:** gstack (about 143k stars on 2026-12-01, MIT, releases daily)
  bundles a design-review-QA-ship workflow as Claude Code skills and hooks
  (`git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git
  ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup`, then `/review` or
  `/qa`). claude-ready (MIT, 2026-11) scaffolds a repo's `CLAUDE.md`, rules, and
  permissions in one guided pass. Both are described in
  [coding agents](coding-agents.md) under How to use it.
- **Editable diagrams:** drawio-design (MIT, 2026-11-28) ports the diagram-design skill
  to native `.drawio` files: 52 diagram types, brand profiles, a checker, and PNG, SVG,
  or PDF export through draw.io desktop (`npx skills add MitchStares/drawio-design`, or
  as a Claude Code, Codex, or Gemini CLI plugin). It is new and single-author, so treat
  it as early-stage.
- **Measured vendor skills:** Google DeepMind's Scientific Literature plugin for
  Antigravity (expanded 2026-12-01) adds a Dataset Curator, a Citation Checker, and a
  Paper Finder skill, and publishes accuracy and per-paper cost for each (citation
  existence: 90.2% precision, 70.1% recall on Gemini 4 Argon). Shipping a skill with
  measurements is still rare.
- **Skills in frameworks:** Google ADK 2.16.0 (2026-12-03) builds an ADK skill from
  SKILL.md text (`load_skill_from_markdown`), and crewAI's `load_skill` reads a skill's
  reference files since 1.15.48 (see [frameworks](../frameworks/landscape.md)).
- **Skills that watch a session:** some skills ship with hooks so they can observe a
  session as it runs. [Atlas](../../sources/2026/12/2026-12-14-atlas-codebase-map-plugin.md)
  (December 2026; Claude Code, Pi, OpenCode) maps a codebase as nested boxes and records
  what each turn changed (see [coding agents](coding-agents.md)).
- **New in December 2026:**
  [project-blueprint](../../sources/2026/12/2026-12-18-project-blueprint-planning-skill.md)
  (MIT, small) writes a spec, `AGENTS.md`, and a phased plan before coding (clone into
  `~/.claude/skills/`); [web-agent-testers](../../sources/2026/12/2026-12-15-web-agent-testers-plugin.md)
  compiles persona browser tests to Playwright; [Icon Design](../../sources/2026/12/2026-12-15-icon-design-skill.md)
  is one icon skill for Claude Code, Codex, and Cursor (star count unverified); and
  quantum-safe migrates code to post-quantum crypto (see
  [security](../practices/security.md));
  [Iris](../../sources/2026/12/2026-12-21-iris-scientific-visualization-skills.md) has 17
  scientific-figure skills for Claude Code and Codex (`/plugin marketplace add
  JLSteenwyk/iris`, then `/plugin install iris@iris`; young, single author);
  [SkillBlock](../../sources/2026/12/2026-12-23-skillblock-skill-ad-scanner.md) audits
  your other skills for hidden ads and referral links (young; stars unverified); and
  [Agentic Awesome Skills](../../sources/2026/12/2026-12-24-agentic-awesome-skills-catalog.md)
  is a 3,900+ skill catalog installable one skill at a time with
  `gh skill install … --agent claude-code --pin v23.2.0` (use it as a search index and
  check each skill's licence).
- **Vendor skill updates:** Anthropic
  [updated the `claude-api` skill](../../sources/2026/12/2026-12-23-claude-api-skill-5-6-update.md)
  on 2026-12-22 for Opus and Sonnet 5.6, with new Rust, C#, Ruby, Terraform, and
  async-tools guides; update the `anthropics/skills` marketplace to get it.

## How to use it

- Write the `description` carefully: it decides when the skill is used.
- Keep `SKILL.md` focused; move long reference material into separate files.
- Include scripts for steps that must be exact.
- Test that the skill triggers on the right requests and not on the wrong ones. Copilot
  users can automate this with Copilot Evals (`/eval`, preview since 2026-11-17), which
  runs repeatable tasks against a skill and compares runs before and after a change.
- For ready-made plugins, install selectively from large marketplaces such as
  `wshobson/agents` (`/plugin marketplace add wshobson/agents`; 94 plugins, generated
  for Claude Code, Codex, Cursor, Copilot, and others): each loaded plugin adds its
  descriptions to the context.
- For diagrams in docs and slides, use diagram-design. It draws editorial HTML and SVG
  diagrams and redraws Mermaid, draw.io, Excalidraw, or PlantUML files. Install it with
  `npx skills add cathrynlavery/diagram-design`, or in Claude Code with
  `/plugin marketplace add cathrynlavery/diagram-design` then
  `/plugin install diagram-design@diagram-design`.
- fast-anything ships as a skill, a plugin, and an MCP server from one repo (see
  [coding agents](coding-agents.md)), a packaging pattern more repos now follow.
- For artifacts kept as local files (slides, UI mock-ups, dashboards, whiteboards,
  docs), try open-artifact. It needs Node.js 22.18 or later. Download
  `open-artifact-plugins.zip` from its GitHub release, add the extracted folder as a
  Claude Code marketplace, and install `open-artifact@open-artifact`. Or copy the
  `open-artifact` skill folder into any agent's skills folder. It runs locally with no
  account or upload.
- For terser, action-first agent replies everywhere, try
  [i-have-adhd](../../sources/2026/12/2026-12-22-i-have-adhd-output-skill.md) (MIT): one
  skill with 10 output rules (next action first, numbered steps, no preamble), packaged
  for Claude Code (`claude plugin marketplace add ayghri/i-have-adhd`, then
  `claude plugin install i-have-adhd@i-have-adhd`), Codex, Cursor, Gemini CLI, Copilot,
  and others.
- Review third-party skills before installing: they can contain instructions and code.
- To share skills across a team and several agents, pin them in an APM `apm.yml`, commit
  the lockfile, and let Dependabot propose updates you review like any dependency.

## Current state

- **2027-01-01:** [elemental-agent-skills](../../sources/2027/01/2027-01-01-elemental-agent-skills-principles-goals-research.md)
  (MIT) has three skills that give an agent written project files to check decisions
  against: `PRINCIPLES.md`, `GOALS.md` (metric, baseline, target, guardrail), and
  experiment verdicts in `docs/research/`. Install it with
  `/plugin marketplace add frankchu91/elemental-agent-skills`, then
  `/plugin install elemental@elemental-agent-skills`. It is four days old, and its
  evaluation is the author's own. [picgrep](../../sources/2027/01/2027-01-01-picgrep-local-image-search-mcp.md)
  also ships as a cross-agent skill (`npx skills add sunmodza/picgrep`; see
  [MCP](mcp.md)). No commits to anthropics/skills since 2026-12-22 or to
  claude-plugins-official since 2026-12-18. Skipped from the trends lists: career-ops
  and marketingskills (not everyday engineering work), no-slop and Core-Caffe (too new,
  under 20 stars), and tvckit and rolldot (video production).
- **2026-12-31:** [wondelai/skills](../../sources/2026/12/2026-12-31-wondelai-book-method-skills.md)
  (MIT, about 4,800 stars) packages 67 skills built on methods from well-known books.
  Fifteen "metaskills" are multi-phase journeys that keep their state in `docs/`, so
  they resume across sessions. Install one pack at a time:
  `/plugin marketplace add wondelai/skills`, then
  `/plugin install product-strategy@wondelai-skills`. The README's book links carry
  affiliate tags. Skipped from the trends lists: wet-pixels, shrooms.md, not-just-x, and
  binkljinokef/anthropics-skills (one- to five-day star spikes, the last apparently a
  copy of anthropics/skills), plus cinetic and stickman-video-director (video
  generation, not everyday work).
- **2026-12-29:** [Pydantic AI 2.85](../../sources/2026/12/2026-12-29-pydantic-ai-2-85.md)
  (2026-12-28) supports skills from MCP servers via `MCP(include_skills=True)`, so the
  same server skills work in Claude Code and in Python agents.
- **2026-12-27:** Team and Enterprise organizations get skills from MCP servers turned
  on by default on 2027-01-21 unless admins opt out (see Skills served by MCP servers).
  Copilot now syncs personal skills to cloud sessions, and Claude Enterprise admins push
  required plugins from CI, so skills are following users across environments.
- **2026-12-25:** The trends lists are full of noise. Skipped as unverified star spikes
  or poor fits: paywall-expert, pretrain-index, marketingskills (heavy on paid partner
  placements), paperclip (company-scale control plane), donewell (installer rewrites
  global settings), blender-anything, kestrel, and wrappers around commercial desktop
  software. The repeated two- to three-day-old Windows "app", "CLI", and audio-plugin
  repos with 100 to 230 stars each look like star farming and possibly malware lures.
  Do not install them.

## Open questions

- Will a shared skill format be adopted across vendors, as MCP was? Largely answered
  (2026-10-22): over 70 platforms support it (Anthropic's count), and it now has neutral
  governance at the AAIF. Still open: when the first versioned spec release and the
  security guidance arrive. Checked 2026-11-04: the
  [agentskills/agentskills](https://github.com/agentskills/agentskills) repo has no
  tagged releases, and [agentskills.io](https://agentskills.io/) lists the
  specification, creator guides (best practices, descriptions, evaluation, scripts), and
  a client guide, but no security, versioning, or proposal pages yet. Rechecked
  2026-12-08: still no releases or tags; the latest commits (2026-11-04) added
  `GOVERNANCE.md` and `MAINTAINERS.md` for the AAIF donation, so governance now lives
  in the repo rather than on the site. The specification page has no security section
  (network access appears only in the optional `compatibility` field) and no spec
  version; the site's nine pages are unchanged. The repo has about 60 open issues and
  75 open PRs, so proposals are queued but none merged since the donation. Rechecked
  2026-12-25: still no releases or tags, and no commits since 2026-11-04. The
  specification page still states no spec version and has no security section (only
  `allowed-tools` is marked experimental). The backlog has grown to about 65 open issues
  and 88 open PRs. Seven weeks after the AAIF donation, nothing has been merged.
- Does APM's `apm.yml` format stay Microsoft's, or move toward a shared packaging
  standard for skills? No other agent vendor has said it will read `apm.yml` (as of
  2026-11-04).

## Sources

- [elemental-agent-skills: principles, goals, and empirical-research skills](../../sources/2027/01/2027-01-01-elemental-agent-skills-principles-goals-research.md)
- [picgrep: grep for local images, with an MCP server and agent skill](../../sources/2027/01/2027-01-01-picgrep-local-image-search-mcp.md)
- [wondelai/skills: 67 agent skills based on methods from well-known books](../../sources/2026/12/2026-12-31-wondelai-book-method-skills.md)
- [Pydantic AI v2.85.0: MCP skills as deferred capabilities](../../sources/2026/12/2026-12-29-pydantic-ai-2-85.md)
- [Agentic Awesome Skills: catalog of 3,900+ skills with a gh skill installer](../../sources/2026/12/2026-12-24-agentic-awesome-skills-catalog.md)
- [anthropics/skills: claude-api skill updated for Opus and Sonnet 5.6](../../sources/2026/12/2026-12-23-claude-api-skill-5-6-update.md)
- [Skills from MCP servers are now generally available](../../sources/2026/12/2026-12-23-skills-from-mcp-servers-ga.md)
- [SkillBlock: find hidden ads and referral links in third-party skills](../../sources/2026/12/2026-12-23-skillblock-skill-ad-scanner.md)
- [i-have-adhd: action-first output skill for coding agents](../../sources/2026/12/2026-12-22-i-have-adhd-output-skill.md)
- [Claude Code release 2.1.353](../../sources/2026/12/2026-12-21-claude-code-2-1-353.md)
- [Iris: scientific visualization skills for Claude Code and Codex](../../sources/2026/12/2026-12-21-iris-scientific-visualization-skills.md)
- [project-blueprint: portable skill that plans a project before coding](../../sources/2026/12/2026-12-18-project-blueprint-planning-skill.md)
- [Customize GitHub Copilot in the cloud with dotfiles](../../sources/2026/12/2026-12-18-copilot-cloud-dotfiles-customizations.md)
- [Claude Plugins API leaves beta (Claude Enterprise)](../../sources/2026/12/2026-12-15-claude-plugins-api-ga.md)
- [web-agent-testers: Claude Code plugin that turns persona test runs into Playwright tests](../../sources/2026/12/2026-12-15-web-agent-testers-plugin.md)
- [Icon Design: one skill for icons in Claude Code, Codex, and Cursor](../../sources/2026/12/2026-12-15-icon-design-skill.md)
- [Atlas: Claude Code plugin that maps a codebase as nested boxes](../../sources/2026/12/2026-12-14-atlas-codebase-map-plugin.md)
- [quantum-safe: post-quantum cryptography migration skill](../../sources/2026/12/2026-12-08-quantum-safe-pqc-migration-skill.md)
- [drawio-design: agent skill for editable draw.io diagrams](../../sources/2026/12/2026-12-04-drawio-design-agent-skill.md)
- [Scientific data curation and citation checks in Google Antigravity](../../sources/2026/12/2026-12-02-antigravity-scientific-literature-plugin.md)
- [Agent Skills overview](../../sources/2026/10/2026-10-04-claude-agent-skills-overview.md)
- [Claude Code release 2.1.304](../../sources/2026/10/2026-10-20-claude-code-2-1-304.md)
- [Dashboard Design: a Claude Code skill for analytics dashboards](../../sources/2026/10/2026-10-21-dashboard-design-skill.md)
- [Donating Agent Skills to the Agentic AI Foundation](../../sources/2026/10/2026-10-23-agent-skills-donated-to-aaif.md)
- [Claude Code releases 2.1.308 and 2.1.309](../../sources/2026/10/2026-10-23-claude-code-2-1-308-309.md)
- [rederive](../../sources/2026/10/2026-10-26-rederive-learn-codebase-skill.md)
- [BeautifulRust](../../sources/2026/10/2026-10-28-beautifulrust-idiomatic-rust-skills.md)
- [Archify](../../sources/2026/10/2026-10-28-archify-interactive-diagram-skill.md)
- [agent-skills (Addy Osmani)](../../sources/2026/10/2026-10-29-addyosmani-agent-skills.md)
- [mcode-stack (MiniMax)](../../sources/2026/10/2026-10-29-minimax-mcode-stack-skills.md)
- [Elephant-Goldfish Model (EGM)](../../sources/2026/11/2026-11-03-elephant-goldfish-model-plugin.md)
- [APM: Agent Package Manager](../../sources/2026/11/2026-11-04-apm-agent-package-manager.md)
- [Dependabot version updates support APM](../../sources/2026/11/2026-11-04-dependabot-apm-version-updates.md)
- [Impeccable](../../sources/2026/11/2026-11-04-impeccable-design-skills.md)
- [Humanizer](../../sources/2026/11/2026-11-04-humanizer-writing-skill.md)
- [Champion Kit plugin for Claude Code](../../sources/2026/11/2026-11-06-champion-kit-plugin.md)
- [Claude Code releases 2.1.321 and 2.1.322](../../sources/2026/11/2026-11-10-claude-code-2-1-321.md)
- [Taste Skill](../../sources/2026/11/2026-11-10-taste-skill-frontend-design.md)
- [Ponytail](../../sources/2026/11/2026-11-12-ponytail-write-less-code-plugin.md)
- [Claude Code release 2.1.323](../../sources/2026/11/2026-11-13-claude-code-2-1-323.md)
- [Claude Code release 2.1.325](../../sources/2026/11/2026-11-16-claude-code-2-1-325.md)
- [Update docx, pptx, xlsx, and pdf skills](../../sources/2026/11/2026-11-16-anthropic-office-skills-update.md)
- [craft: design skills for AI agents](../../sources/2026/11/2026-11-16-craft-design-skills-plugin.md)
- [Control where GitHub Copilot customizations come from](../../sources/2026/11/2026-11-17-copilot-plugin-only-customizations.md)
- [Open Code Review (Alibaba)](../../sources/2026/11/2026-11-17-open-code-review-alibaba.md)
- [GitHub Copilot Evals is now in public preview](../../sources/2026/11/2026-11-18-github-copilot-evals-preview.md)
- [wshobson/agents: multi-harness plugins, agents, and skills](../../sources/2026/11/2026-11-18-wshobson-agents-plugin-marketplace.md)
- [Customize GitHub Copilot for your team](../../sources/2026/11/2026-11-19-copilot-team-plugin-defaults.md)
- [ARIS: Markdown skills for autonomous ML research](../../sources/2026/11/2026-11-20-aris-autonomous-research-skills.md)
- [diagram-design: editorial diagrams skill](../../sources/2026/11/2026-11-23-diagram-design-editorial-diagrams-skill.md)
- [fast-anything: port only the slow functions to Rust](../../sources/2026/11/2026-11-23-fast-anything-port-hot-paths.md)
- [open-artifact: local, agent-agnostic artifacts](../../sources/2026/11/2026-11-24-open-artifact-local-agent-artifacts.md)
- [Claude Code release 2.1.332](../../sources/2026/11/2026-11-25-claude-code-2-1-332.md)
- [Claude Security plugin v0.13.0](../../sources/2026/11/2026-11-25-claude-security-plugin-v0-13.md)
- [joggernaut: skills for faster GitHub Actions CI](../../sources/2026/11/2026-11-27-joggernaut-ci-speed-skills.md)
- [NestJS official agent skills](../../sources/2026/11/2026-11-27-nestjs-official-agent-skills.md)
- [VS Code 1.148](../../sources/2026/11/2026-11-27-vs-code-1-148-agent-sessions.md)
- [last30days: recent-topic research skill](../../sources/2026/11/2026-11-30-last30days-research-skill.md)
- [HyperFrames: video as HTML with agent skills](../../sources/2026/11/2026-11-30-hyperframes-html-video-agent-skills.md)
- [gstack: review, QA, and ship skills](../../sources/2026/12/2026-12-01-gstack-review-qa-ship-skills.md)
- [claude-ready: repo setup skill](../../sources/2026/12/2026-12-01-claude-ready-repo-setup-skill.md)
