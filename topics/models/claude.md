---
title: "Claude (Anthropic)"
tags: [anthropic, llm, reasoning, cost]
related: [models/gpt, models/gemini, tooling/skills, tooling/mcp, tooling/coding-agents]
last_reviewed: 2026-12-30
---

## Overview

Claude is Anthropic's family of models, offered through claude.ai, the Claude API,
Claude Code, and cloud platforms (Amazon Bedrock, Google Vertex AI, Microsoft Foundry,
Claude Platform on AWS, and, since 2026-10-22, Claude Models on Google Cloud
(Anthropic managed)). The lineup has tiers trading capability against price and
speed. Claude is especially strong at coding, agentic work, and long documents.

## Key concepts

- **Tiers:** Fable (most capable), Opus (default flagship), Sonnet (balanced, cheaper),
  Haiku (smallest, fastest). Mythos models run only in restricted programmes.
- **Model IDs:** short aliases such as `claude-opus-5-6`; no date suffix on current models.
- **Adaptive thinking and effort:** thinking is on by default; `output_config.effort`
  controls depth (`low` to `max`). On Fable 5.2, Fable 5.1, Opus 5.5, Opus 5.6, and Sonnet
  5.6 thinking is always on and cannot be disabled (requests that turn it off return an
  error). Haiku 5.5 accepts `thinking: {type: "disabled"}` at effort `high`
  or below, and Sonnet 5.5 turns off up-front thinking with `{type: "between_tools"}`
  (also at `high` or below). Default effort is `high` on Fable 5.2, Fable 5.1, and Sonnet 5.5, `medium` on
  Opus 5.5, Opus 5.6, Sonnet 5.6, and Haiku 5.5. Since 2026-12-21 a streaming request can
  show short "thinking titles" instead of the summary (beta: `thinking.display: "titles"`
  with header `thinking-display-titles-2026-12-01`, Claude 4 and later); on 5.6 models
  the thinking summary arrives only after reasoning ends. Thinking blocks are tied to the model and conversation that produced them
  ("preserved thinking"). Since 2026-11-09, preserved thinking applies to all API
  accounts: 5.2 thinking blocks work only in the account that produced them, and sending
  one back after editing `system`, `tools`, or an earlier message returns 400 (the
  "prefix check").
- **Tool use:** client tools you run, and server tools Anthropic runs (web search, web
  fetch, code execution, tool search). Fable 5.1, Opus 5.5, and Sonnet 5.5 reject forced
  `tool_choice` (`any` / `tool`).
- **No prefill:** the newest generation no longer accepts a prefilled assistant turn;
  use structured outputs or instructions instead.
- **API versions and sampling:** every request carries an `anthropic-version` header.
  Version `2026-10-21` (the first since `2023-06-01`) removes `temperature`, `top_p`,
  and `top_k`: sending any of them returns 400 on every model. Claude 4.7 and later
  already accepted only the defaults. Steer output with prompting instead. The SDK
  majors released the same day (Python 2.0, TypeScript 1.0, and others) send the new
  version, send keys as `Authorization: Bearer`, and are Apache 2.0 licensed. Other
  breaking changes in `2026-10-21`: a `document` block in an `assistant` message and
  `citations` on `user` text return 400, and Admin and Analytics API fields were renamed
  (API keys report `scope` instead of `workspace_id`). Text Completions is gone from most
  SDKs, and the `ant` CLI drops `--api-key`. On Bedrock the new version works only for
  Claude 4.7 and later. `2023-06-01` has no retirement date (checked 2026-10-22). In
  Claude Code, `/claude-api api-version` (2.1.307) helps migrate code; check code and
  gateways for the new Bearer key header before upgrading.
- **Prompt caching:** reuse of stable prompt prefixes at a large discount.
- **Batch API:** asynchronous processing at about half price.
- **Structured outputs:** JSON responses constrained to a schema. On models after Claude
  5.5, structured outputs and strict tools can end with the stop reason
  `schema_enforcement_failed` (output never matched the schema; 2026-12-21), so callers
  must handle it.
- **Serving stack:** since November 2026 the Messages API runs on a Rust rewrite largely
  written by Claude agents, with about 70% less CPU and about 20% lower median time to
  first token (Anthropic's figures; see [coding agents](../tooling/coding-agents.md)).
- **Agent features:** [Skills](../tooling/skills.md), an [MCP](../tooling/mcp.md)
  connector, memory tool, compaction, and Managed Agents (an agent loop and sandbox that
  Anthropic hosts; sandboxes can be self-hosted, and since 2026-11-12 the whole service
  can be too, on request: `cma-server` with PostgreSQL 16+, workers in your sandboxes,
  and model calls to the Claude API, Bedrock, Claude on Google Cloud, Foundry, or your
  own gateway; self-hosting is arranged through the Anthropic account team, and some
  hosted-only features are missing). Since 2026-12-01 Managed Agents is also in beta on
  Amazon Bedrock: AWS bills it and IAM controls access; use `AnthropicBedrock()` with
  `client.beta.agents`, `sessions`, and `memory_stores`, and give each agent an
  `execution_identity`. Anthropic donated the Agent Skills standard to the Agentic AI Foundation
  on 2026-10-22. Since 2026-12-18 the MCP connector passes tool images to Claude (beta
  header `mcp-client-2026-11-21`;
  [source](../../sources/2026/12/2026-12-21-claude-mcp-tool-images-beta.md)), and since
  2026-12-22 [Resumable Messages](../../sources/2026/12/2026-12-23-claude-resumable-messages-beta.md)
  (beta, header `resumption-2026-10-08`) return a token when a response is cut off by
  `max_tokens`, the server timeout, or `pause_turn`, so the client resumes instead of
  regenerating.
- **SDKs, sign-in, and connectivity:** platform notes for 2026-12-16 added an official
  [Rust SDK](../../sources/2026/12/2026-12-17-claude-rust-sdk-sign-in.md) (public beta,
  `cargo add anthropic`), "Sign in with Claude" (beta OAuth login for connectors, apps,
  and websites; up to 10 test users before review), and GA OpenTelemetry export (drop
  the `telemetry-destinations-2026-08-11` beta header). Since 2026-12-18 API, Console,
  and claude.ai certificates use P-384 keys, so TLS 1.2 clients without P-384 should
  enable TLS 1.3. The official
  [`claude-api` skill](../../sources/2026/12/2026-12-23-claude-api-skill-5-6-update.md)
  defaults to Opus 5.6.
- **Platform governance:** inference hooks (GA for Claude Enterprise since 2026-10-20)
  allow or deny every governed prompt server-side (see
  [security](../practices/security.md)); since 2026-12-04 (beta) they can also allow or
  deny files attached on claude.ai. `/v1/user_profiles` lets platforms tag requests
  by end customer, so an enforcement action hits only that customer; profiles show
  `enforcement_status`. Organization webhooks in the Admin API (beta, header
  `webhooks-2026-10-07`) report profile restrictions. Eligible Enterprise orgs get
  tag-based cost breakdowns (2026-12-16), and since 2026-12-22 Enterprise usage and cost
  reports may carry `null` model or product fields and in-month costs. Organization
  plugin updates can wait for their content scan (2026-12-18).
- **Safety governance:** on 2026-12-10 Anthropic
  [raised two risk ratings](../../sources/2026/12/2026-12-13-anthropic-risk-report-updates.md):
  misalignment to "low" (was "very low") and automated AI R&D to "uncertain" (was
  "low"), citing a more capable internal model. In a
  [14-day "speed limit" pilot](../../sources/2026/12/2026-12-22-anthropic-self-improvement-speed-limit.md)
  (reported 2026-12-21), a new internal model ("Model 8") was barred from capabilities
  research for 14 days after training, cutting that use to 0.3% from about 12% for its
  predecessor.
- **Text watermark:** nearly every current Claude model watermarks its text. On
  first-party surfaces (API, Claude apps, Claude Code, Cowork) that covers Fable 5 to
  5.2, Mythos 5 to 5.2, Opus 4.5 to 5.5, Sonnet 4.5 to 5.5, and Haiku 4.5 and 5.5; on
  AWS, Google Cloud, and Foundry the 4.5 and Opus 4.6 models are not marked (Help Center,
  read 2026-11-10). The 2026-11-03 release note covered the last three models to join
  (Mythos 5, Opus 4.7, Sonnet 4.6). Models launched since 2026-08-02 are marked from
  launch. It adds no tokens or hidden characters and needs no code changes. On Sonnet
  4.6 a non-default `temperature`, `top_p`, or `top_k` may leave output unmarked.
  Detection is a private-preview API for eligible organizations; the free Claude
  Content Checker reads only file Content Credentials (C2PA).
- **Usage Policy:** a revised policy took effect on 2026-11-12. It adds a section on
  fake account networks, narrows the elections rules to voter deception (personalised
  campaign targeting is now allowed), spells out weapons, surveillance, and
  law-enforcement limits, and bans sustained cruelty towards models in extreme cases.
- **Corporate governance:** the Anthropic Public Benefit Fund (2026-10-18) is an LLC
  holding 5% of Anthropic's shares (subject to stockholder approval), with 2% more
  possible per 50% rise in valuation above an unpublished baseline. The equity would
  otherwise have gone to executive compensation and may not fund lobbying or political
  giving. Anthropic puts the total equity dedicated to the public good at about 20%,
  counting founder and employee pledges.
- **Refusals:** safety classifiers can end a response with `stop_reason: "refusal"`;
  server-side fallbacks can retry on another model.
- **Cyber access:** cyber safeguards are relaxed for verified security professionals
  through the Cyber Verification Program, which has three tiers (Defense, Red Team,
  Specialized) and covers Opus 5.5, Sonnet 5.5, and Mythos 5.1. On 2026-10-06 it absorbed
  Project Glasswing and became the only route to Claude Mythos 5.1. Anthropic says
  Glasswing partners found over 129,000 verified vulnerabilities from April to July 2026.
  The Cyber Mission (2026-10-08) adds an infrastructure defence programme and a free OSS
  Scanner (see [security](../practices/security.md)).
- **Public sector:** Anthropic committed $150 million over three years to the US Genesis
  Mission (2026-10-08), giving Claude and Claude Code to 15+ federal agencies and several
  hundred research projects. In Singapore (office opened 2026-10-14) an MOU with MDDI
  covers joint model evaluation and testing standards, and regulated customers use
  in-region inference on Amazon Bedrock. For science,
  [Claude Conjectures](../../sources/2026/12/2026-12-18-claude-conjectures.md)
  (2026-12-17) is a public catalogue of biology hypotheses generated by Claude agents
  from public genomics data, with grants of up to $100M in total ($120,000 cash plus
  $100,000 in credits per project) and the open-source VIA-align tool.
- **Independent evaluators:** since 2026-10-15 six METR staff have "employee-like
  access" (hardware, office, internal tools) and can publish without approval, apart
  from redactions in three fixed categories. SecureBio reviews the CBRN chapter of the
  August 2026 Risk Report, and Accenture and Faculty are negotiating broader evaluation
  work. See [evals](../practices/evals.md) for the access tiers.
- **Political neutrality:** Anthropic reports 99% on its political evenhandedness
  evaluation for Opus 5.5, Sonnet 5.5, and Haiku 5.5 (2026-10-14), with fewer refusals of
  political requests; external reviewers still flag unsolicited caveats. US Claude.ai
  users get state-specific voting information and election-night results from Democracy
  Works for the 2026 midterms.

## How to use it

| Need | Model | Price per 1M tokens (input / output) |
|---|---|---|
| Hardest reasoning, long-horizon agents | Claude Fable 5.2 (`claude-fable-5-2`) | $8 / $40 |
| Default for most demanding work | Claude Opus 5.6 (`claude-opus-5-6`) | $4 / $20 |
| Everyday coding, agents, high volume | Claude Sonnet 5.6 (`claude-sonnet-5-6`) | $2 / $10 |
| Classification, extraction, routing, high volume | Claude Haiku 5.5 (`claude-haiku-5-5`) | $0.10 / $0.50 (prompts ≤100K tokens); $0.50 / $2.50 above |

- Opus 5.6 and Sonnet 5.6 (2026-12-21) replace Opus 5.5 and Sonnet 5.5 at the same
  prices ([announcement](../../sources/2026/12/2026-12-22-claude-opus-sonnet-5-6.md)).
  Both have 1M context, 128K output, an October 2026 knowledge cutoff, default effort
  `medium`, and retirement not sooner than 2027-12-21; the 5.5 models stay Active (not
  before 2027-09-22 / 2027-09-28). Anthropic reports FrontierCode 2.0 57.6% (Opus 5.6)
  and 52.1% (Sonnet 5.6) versus 47.3% for Opus 5.5 (vendor figures). Opus 5.6 requires
  30-day retention unless the org is ZDR-eligible; fast mode for Opus 5.6 is on Google
  Cloud only at launch ($8 / $40), with the Claude Platform "coming soon". Before
  switching, follow the migration checklists: code that edits system prompts, tools, or
  earlier messages can break, Sonnet 5.6 rejects disabled thinking, and
  `schema_enforcement_failed` must be handled
  ([release notes](../../sources/2026/12/2026-12-22-claude-platform-5-6-thinking-titles.md)).
  Classifiers reroute a small share of biology, cyber, cryptanalysis, and (Opus 5.6
  only) LLM-pretraining requests to older models.
- Fable 5.2 (2026-11-09) replaces Fable 5.1 ($10 / $50, still Active) as the top
  general-access model; Mythos 5.2 (`claude-mythos-5-2`) is the same model with fewer
  safeguards, for verified organizations only. Anthropic reports 49.1% on FrontierCode
  2.0 (Opus 5.5: 45.5%) and says Fable 5.2 at `high` effort matches Opus 5.5's best
  score at about half the cost per task (vendor figures). Before switching: it requires
  30-day retention (no ZDR without approval), computer use needs
  `computer_toolset_20260801` (the older `computer_20251124` returns 400 except on
  Bedrock), and the prefix check above applies. Every model accepts Fable 5.2 as an
  advisor (advisor tool, beta). Fast mode costs $16 / $80.
- All current models have 1M context and 128K output. Fable 5.2 and Haiku 5.5 have a
  June 2026 knowledge cutoff (models overview checked 2026-11-11); Opus 5.6 and Sonnet
  5.6 have October 2026 (checked 2026-12-22). The overview now recommends Opus 5.6 for
  most workloads and Fable 5.2 for the hardest reasoning. Haiku 4.5 (200K context, 64K output, $1 / $5) is superseded but still listed
  as Active, with retirement "not sooner than 2026-10-15". That date has passed, but
  there was still no deprecation notice on 2026-10-22. Anthropic gives at least 60 days'
  notice, and there was still none on 2026-12-01, so it cannot retire before the end of
  January 2027.
  Sonnet 4.5 (deprecated 2026-09-30) was retired on 2026-11-30, and calls to it now
  return errors; use `claude-sonnet-5-5`. Opus 4.5
  (`claude-opus-4-5-20251101` and alias `claude-opus-4-5`) was deprecated on 2026-11-23
  and retires on 2027-01-22; move it to `claude-opus-5-5` using the Opus 5.5 migration
  guide.
- For zero data retention on the most capable models, eligible organisations can ask
  their account team for Enterprise Frontier Safeguards (beta since 2026-11-23).
  Encrypted safety data goes to a bucket you own, Anthropic human review is off, and it
  applies per workspace (not the Default Workspace, Files API, Batch results, code
  execution, or Managed Agents). Accepting its terms also turns on Access Transparency,
  which cannot be turned off.
- Haiku 5.5 (released 2026-10-07) is the first Haiku with effort control and supports
  computer and browser use. Anthropic reports 72.4% on OSWorld 2.1 (offline subset) and
  39.2% on Terminal-Bench 4.0. Claude Code 2.1.293 made it the default Haiku.
- Haiku 5.5 is the only current model priced by prompt length; the others bill the full
  1M window at one rate. Cache reads on Opus 5.5 and Sonnet 5.5 cost 5% of input.
- Fast mode (`speed: "fast"`) is generally available on Opus 5.5 since 2026-10-15, at
  $8 / $40 with up to 2.5x output speed. It needs no beta header or access request, has
  a default fast mode rate limit in the Start, Build, and Scale tiers, and also works on
  Microsoft Foundry deployments hosted on Azure. On Opus 5 it is still a research
  preview that needs the `fast-mode-2026-02-01` beta header. On Opus 4.8 it was
  removed on 2026-11-30: fast requests to `claude-opus-4-8` now return an error instead
  of falling back to standard speed, and Managed Agents agents that set it need updating.
- Max and Team subscribers get monthly API credits ($100 for Max 5x, $200 for Max 20x,
  up to $500 pooled for Team) for the API, Managed Agents, and the Agent SDK. They do not
  cover Claude Code (as of 2026-10-20; see
  [cost and caching](../practices/cost-and-caching.md)).
- On Google Cloud there are two options. Vertex AI is run by Google. Claude Models on
  Google Cloud (Anthropic managed, since 2026-10-22) is Anthropic's own API reached
  through `claude.googleapis.com`, with Google IAM, Marketplace billing (1 Claude
  Consumption Unit = $0.01), and Cloud Audit Logs. It supports nearly all first-party
  features, including fast mode, skills, and Managed Agents, but not API keys or MCP
  tunnels. Setup creates a new Anthropic organization, so files, skills, and agents do
  not carry over. Python setup: `pip install -U "anthropic[google_cloud]"`, then set
  `ANTHROPIC_GOOGLE_CLOUD_PROJECT` and `ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID`. Revoking
  IAM access does not stop Managed Agents sessions or scheduled deployments that are
  already running.
- Requests to the Messages and Token Counting APIs can be up to 128 MB on the first-party
  API (raised from 32 MB on 2026-10-28), which matters for large PDFs and images.
- For spend reports per model, workspace, key, or user, use the Usage and Cost Analytics
  API (beta since 2026-10-29); the older Usage and Cost API and the Enterprise usage and
  cost reports are legacy but supported (see
  [cost and caching](../practices/cost-and-caching.md)). Per-project figures come from
  the Enterprise Analytics endpoint `GET /v1/organizations/analytics/projects` (beta,
  2026-11-30), and the Compliance API covers the new projects experience. A beta Admin
  API sets tags on claude.ai projects to break Enterprise usage and cost down further
  (2026-12-10). Message Batches emit OpenTelemetry spans (`anthropic.messages.create`
  per request; send an unsampled `traceparent` header to switch them off for a batch;
  [source](../../sources/2026/12/2026-12-11-claude-batch-tracing-project-tags.md)).
- Cryptography work: from 2026-12-08 the Usage Policy prohibits developing new attacks on
  widely used or post-quantum cryptography. The safeguards on Opus 5.5, Fable 5.2, and
  Mythos 5.2 may block some legitimate research (Anthropic expects under 0.006% of Opus
  sessions); report false positives with `/feedback`. Claude Code switches flagged
  messages to Fable 5.1 or Opus 5 (2.1.345; see [security](../practices/security.md)).
- Enterprise admin keys can be managed centrally (Centralized Management, GA
  2026-12-09).
- To manage the platform as code, use the Terraform provider (beta, 2026-12-03, source
  `anthropics/anthropic` on the Terraform Registry). It manages workspaces, service
  accounts, Workload Identity Federation issuers and rules, and Managed Agents agents,
  environments, vaults, and skills (on Bedrock: agents, memory stores, and memories).
- For long agent loops, try message threads (beta `message-threads-2026-08-12`, since
  2026-11-02): after the first request, send only the new messages with
  `"thread": {"type": "continue", "previous_message_id": ...}`, or use the SDK helper
  `client.beta.messages.thread(...)`. Threads expire 5 minutes after the last request,
  so keep your own copy of the conversation for replay. Prices are unchanged, and
  threads are not ZDR-eligible. They work on the Claude API, Claude Platform on AWS,
  Anthropic-managed Google Cloud, and Microsoft Foundry.
- Stream long requests. Use the Models API for live capability data; since 2026-10-15 it
  also reports whether a model accepts `between_tools` thinking.
- Try lower effort on a strong model before adding a cascade of smaller models.
- If you build an app on Claude and want customers to pay for their own usage, use
  linked billing (beta since 2026-11-17, header `user-profiles-billing-2026-10-01`):
  customers link their organization by OAuth with a monthly cap, and each request sets
  `billing_policy` with `bill_to: "user_profile"` or `"self"`. Only organizations that
  pay Anthropic directly can link, and your data terms (not theirs) apply.

## Current state

- **2026-12-22:** Opus 5.6 and Sonnet 5.6 launched on 2026-12-21
  ([source](../../sources/2026/12/2026-12-22-claude-opus-sonnet-5-6.md); see How to use
  it), with `schema_enforcement_failed` and the thinking-titles beta in the platform notes
  ([source](../../sources/2026/12/2026-12-22-claude-platform-5-6-thinking-titles.md)).
  Claude Code 2.1.354 makes them the defaults
  ([source](../../sources/2026/12/2026-12-22-claude-code-2-1-354.md)). Eligible paid plans
  get up to 2x usage until 2027-01-03.
- **2026-12-27:** Upcoming retirements: Opus 4.1 on Bedrock on 2027-01-08 (retired on
  Vertex 2026-09-14; [source](../../sources/2026/12/2026-12-21-claude-code-2-1-353.md))
  and Opus 4.5 on 2027-01-22. Haiku 4.5 still has no retirement date and cannot retire
  before 2027-02-05 (see Open questions). Opus 4.8 stays Active (not before 2027-05-28).
  The API will require TLS 1.3 at a date not yet given.
- **2026-12-27:** Platform features still in beta: Resumable Messages and thinking titles
  (2026-12-21/22), MCP tool images (2026-12-18), the Rust SDK and Sign in with Claude
  (2026-12-16), Managed Agents on Amazon Bedrock (2026-12-01), the Terraform provider
  (2026-12-03), inference-hook file checks (2026-12-04), Managed Agents workload
  authorization grants for MCP (2026-12-09; see [MCP](../tooling/mcp.md)), async tools
  (2026-12-09; see [tool use](../agents/tool-use.md)), project tags (2026-12-10), and
  linked billing (2026-11-17). Enterprise Frontier Safeguards (beta since 2026-11-23) was
  extended to approved companies' customers on 2026-12-17.
- **2026-12-13:** Pretraining of Anthropic's next frontier model is delayed until
  January 2027, possibly longer; post-training of existing base models continues
  ([source](../../sources/2026/12/2026-12-13-anthropic-risk-report-updates.md)).

## Open questions

- Simon Willison reported that reasoning cannot be disabled on Haiku 5.5, but Anthropic's
  docs (2026-10-13) say it can at effort `high` or below. He may have tested at `xhigh`
  or `max`; the docs are treated as authoritative here.
- Who governs the Public Benefit Fund, and what is the valuation baseline for the extra
  2% grants? Anthropic says it will publish this in the coming months (noted 2026-10-19).
  Rechecked 2026-12-30: the post (dated 2026-10-18) still has no update. What is known is
  that the Fund is a wholly owned LLC, not a 501(c)(3).
- Haiku 4.5 retirement date: still not announced (checked 2026-11-02). The deprecations
  page lists it as Active with "not sooner than 2026-10-15", a date already past, and
  Haiku 5.5 is not yet named as its replacement. Still unchanged on 2026-11-24, when the
  page was rechecked after Opus 4.5 was deprecated: Haiku 4.5 is the only 4.5 model
  without a deprecation date. Rechecked 2026-12-01, after Sonnet 4.5 retired: still
  Active, still "not sooner than October 15, 2026", and still no replacement named.
  Rechecked 2026-12-07: unchanged (`claude-haiku-4-5-20251001 | Active | N/A | Not
  sooner than October 15, 2026`), and no deprecations have been added since Opus 4.5 on
  2026-11-23. With at least 60 days' notice, it cannot retire before 2027-02-05. The page
  gives no reason for the delay. Anyone moving off it should follow the Haiku 5.5
  migration guide: `budget_tokens`, sampling parameters, and assistant prefill can
  return 400 errors on Haiku 5.5. Rechecked 2026-12-22 after the 5.6 launch: still Active
  with the same past date, and no deprecations dated December 2026 (latest is Opus 4.5
  on 2026-11-23). Rechecked 2026-12-30: the row has not changed, and there are still no
  deprecations dated December 2026. Haiku 5.5's row says "Not sooner than October 7,
  2027".
- Text watermark: answered 2026-11-10 (model list in Key concepts; no public text
  detector, detection API in private preview). Still open: when detection opens up, and
  why Opus 4.6 and the 4.5 models are unmarked on cloud partners.
- Fable 5.2's knowledge cutoff: answered 2026-11-11 (June 2026 on the models overview
  page; see How to use it).
- When will API version `2023-06-01` be retired? The versioning page gives no date
  (checked 2026-10-22). Rechecked 2026-12-30: there is still no date for `2023-06-01` or
  `2026-10-21`, and the page only says Anthropic "recommends using the latest API version
  whenever possible."

## Sources

- [Claude Platform release notes: Resumable Messages beta, usage report nulls, Claude Tag API (2026-12-22)](../../sources/2026/12/2026-12-23-claude-resumable-messages-beta.md)
- [anthropics/skills: claude-api skill updated for Opus and Sonnet 5.6](../../sources/2026/12/2026-12-23-claude-api-skill-5-6-update.md)
- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](../../sources/2026/12/2026-12-22-claude-opus-sonnet-5-6.md)
- [Claude Platform release notes: Opus and Sonnet 5.6, thinking titles beta, schema_enforcement_failed (2026-12-21)](../../sources/2026/12/2026-12-22-claude-platform-5-6-thinking-titles.md)
- [Claude Code release 2.1.354](../../sources/2026/12/2026-12-22-claude-code-2-1-354.md)
- [Piloting a speed limit on AI self-improvement](../../sources/2026/12/2026-12-22-anthropic-self-improvement-speed-limit.md)
- [Claude Platform release notes: MCP tool images beta, TLS P-384, plugin update scanning (2026-12-18)](../../sources/2026/12/2026-12-21-claude-mcp-tool-images-beta.md)
- [Introducing Claude Conjectures](../../sources/2026/12/2026-12-18-claude-conjectures.md)
- [Claude Platform release notes: Rust SDK, Sign in with Claude, OpenTelemetry GA (2026-12-16)](../../sources/2026/12/2026-12-17-claude-rust-sdk-sign-in.md)
- [Updating the alignment and AI R&D risk assessments from our August Risk Report](../../sources/2026/12/2026-12-13-anthropic-risk-report-updates.md)
- [Claude Platform release notes: Message Batch tracing and Admin API project tags](../../sources/2026/12/2026-12-11-claude-batch-tracing-project-tags.md)
- [Updates to our Usage Policy and cyber safeguards for cryptanalysis](../../sources/2026/12/2026-12-09-anthropic-cryptanalysis-usage-policy.md)
- [Claude inference hooks: file checks (beta)](../../sources/2026/12/2026-12-07-claude-inference-hooks-file-checks.md)
- [Claude Platform release notes: Terraform provider (beta)](../../sources/2026/12/2026-12-04-claude-terraform-provider-beta.md)
- [Claude Managed Agents on Amazon Bedrock (beta)](../../sources/2026/12/2026-12-02-claude-managed-agents-bedrock.md)
- [Claude models overview](../../sources/2026/10/2026-10-04-claude-models-overview.md)
- [Prompt caching docs](../../sources/2026/10/2026-10-04-claude-prompt-caching-docs.md)
- [Agent Skills overview](../../sources/2026/10/2026-10-04-claude-agent-skills-overview.md)
- [Expanding the Cyber Verification Program](../../sources/2026/10/2026-10-07-anthropic-cyber-verification-program.md)
- [Claude Haiku 5.5](../../sources/2026/10/2026-10-08-claude-haiku-5-5.md)
- [Claude API pricing](../../sources/2026/10/2026-10-08-claude-api-pricing-docs.md)
- [2026 Usage Policy update](../../sources/2026/10/2026-10-09-anthropic-usage-policy-2026.md)
- [Introducing the Anthropic Cyber Mission](../../sources/2026/10/2026-10-09-anthropic-cyber-mission.md)
- [Anthropic's Genesis Mission commitment](../../sources/2026/10/2026-10-09-anthropic-genesis-mission.md)
- [Troubleshooting thinking (Claude API docs)](../../sources/2026/10/2026-10-13-claude-thinking-config-by-model.md)
- [Model deprecations (Claude API docs)](../../sources/2026/10/2026-10-13-claude-model-deprecations-page.md)
- [Preparing for the 2026 US midterms](../../sources/2026/10/2026-10-15-anthropic-2026-us-midterms.md)
- [Anthropic opens Singapore office](../../sources/2026/10/2026-10-15-anthropic-singapore-office.md)
- [An update on independent evaluators](../../sources/2026/10/2026-10-16-anthropic-independent-evaluators-update.md)
- [Investing in the public benefit](../../sources/2026/10/2026-10-19-anthropic-public-benefit-fund.md)
- [Fast mode (Claude API docs)](../../sources/2026/10/2026-10-20-claude-opus-5-5-fast-mode-ga.md)
- [API credits for Max and Team plans](../../sources/2026/10/2026-10-20-claude-api-credits-max-team.md)
- [Inference hooks (Claude docs)](../../sources/2026/10/2026-10-21-claude-inference-hooks-ga.md)
- [Migrating to API version 2026-10-21](../../sources/2026/10/2026-10-22-claude-api-version-2026-10-21.md)
- [Claude Models on Google Cloud (Anthropic managed)](../../sources/2026/10/2026-10-23-claude-on-google-cloud-anthropic-managed.md)
- [Donating Agent Skills to the Agentic AI Foundation](../../sources/2026/10/2026-10-23-agent-skills-donated-to-aaif.md)
- [Usage and Cost Analytics API](../../sources/2026/10/2026-10-30-claude-usage-cost-analytics-api.md)
- [Claude platform release notes: fast mode deprecated on Opus 4.8](../../sources/2026/11/2026-11-02-opus-4-8-fast-mode-deprecated.md)
- [Claude Code release 2.1.316](../../sources/2026/11/2026-11-02-claude-code-2-1-316.md)
- [Claude API message threads (beta)](../../sources/2026/11/2026-11-03-claude-message-threads-beta.md)
- [Claude text watermark](../../sources/2026/11/2026-11-04-claude-text-watermark.md)
- [Introducing Claude Fable 5.2 and Claude Mythos 5.2](../../sources/2026/11/2026-11-10-claude-fable-mythos-5-2.md)
- [How Claude marks AI-generated content](../../sources/2026/11/2026-11-10-claude-marks-ai-generated-content.md)
- [Self-hosted Claude Managed Agents](../../sources/2026/11/2026-11-13-self-hosted-claude-managed-agents.md)
- [Claude API linked billing (beta)](../../sources/2026/11/2026-11-18-claude-linked-billing-beta.md)
- [Claude Platform release notes: Opus 4.5 deprecated, Enterprise Frontier Safeguards beta](../../sources/2026/11/2026-11-24-claude-opus-4-5-deprecation-efs.md)
- [Effort (Claude API docs)](../../sources/2026/11/2026-11-26-claude-effort-defaults-docs.md)
- [Migrating our Messages API to Rust](../../sources/2026/11/2026-11-26-anthropic-messages-api-rust-migration.md)
- [Claude Platform release notes: 2026-11-30](../../sources/2026/12/2026-12-01-claude-platform-notes-2026-11-30.md)
