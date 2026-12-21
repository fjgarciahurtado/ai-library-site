---
title: "Gemini (Google)"
tags: [google, llm, multimodal]
related: [models/claude, models/gpt, models/open-weight]
last_reviewed: 2026-12-21
---

## Overview

Gemini is Google DeepMind's model family, used in the Gemini app, Google products, and
through the Gemini API and Vertex AI. Gemini is natively multimodal (text, images, audio,
video) and known for long context. Its most capable model is Gemini 4 Carbon (GA since
2026-11-10). Gemini 4 Neon (GA 2026-11-18) sits below it for frequent complex work,
Gemini 4 Argon (public since 2026-10-13) remains available, and Gemini Helium (GA
2026-12-18) is the cheap, fast model, succeeding Gemini 4 Hydrogen (GA 2026-11-12),
which Google had called the default for everyday coding and agent work (Neon guide,
2026-11-18). Google also publishes the open-weight Gemma models (see
[open-weight models](open-weight.md)).

## Key concepts

- **Tiers:** Pro (most capable), Flash (fast workhorse), Flash-Lite (cheapest), plus
  specialised variants such as Flash Cyber.
- **Gemma:** Google's open-weight family, separate from Gemini. A fine-tuned Gemma
  powers an on-device scam detector built with Singapore's government (2026-10-14, not
  released; see [open-weight models](open-weight.md)).
- **Current lineup (as of 2026-11-19):**
  - *Gemini 4 Neon* (`gemini-4-neon`, GA 2026-11-18, paid tier only) sits between
    Hydrogen and Carbon for high-frequency complex tasks in software engineering,
    knowledge work, and science. 1M shared context, 64K synchronous output (long decode
    to 1M), thinking low/medium/high (default)/xhigh, implicit caching only, no sampling
    parameters. Function calling, structured outputs, Search grounding, and the
    Antigravity agent in Managed Agents; computer use is not listed. Google gives no
    benchmark figures. Also in GitHub Copilot. Not on Gemini Enterprise Agent Platform
    as of 2026-11-19.
  - *Gemini 4 Carbon* (`gemini-4-carbon`, Stable, GA 2026-11-10) is the strongest model,
    for long multi-step coding, debugging, and research. It uses more tokens than Argon
    to explore and verify, so the Carbon launch (2026-11-10) recommended Argon for most
    everyday work; the Neon guide (2026-11-18) instead names Hydrogen as the everyday
    default. The two Google pages disagree; the newer one is likely current.
    Same limits as Argon (1M shared context, 64K default output, up to 1M with long
    decode, thinking low/medium/high, implicit caching only) plus computer use, code
    execution, file search, and Search/Maps grounding; Batch, Flex, and Priority
    inference; no Live API. Cyber defenders got it through the Fairwind Program about two
    weeks earlier; a restricted "Carbon for cyber" stays there. Also in Antigravity
    (with the `/swarm` multi-agent preview), the Gemini app for Ultra subscribers, and
    GitHub Copilot. Safety figures (Google): 0% on Gray Swan's indirect prompt-injection
    benchmark and a 0.8% per-attempt breach rate against an adaptive red-team agent
    (Argon 3.1%). Google also reports first place on CursorBench 4.0, WANDR, and
    AutomationBench (vendor claims). Pydantic AI supports it since 2.67. GA on Gemini
    Enterprise Agent Platform (Vertex AI) since 2026-11-10, with "Carbon for cyber"
    there too, and supported by the Deferred tier on the global endpoint (2026-11-16).
  - *Gemini 4 Argon* (`gemini-4-argon`) is the everyday frontier model (see below).
  - *Gemini 4 Live* (`gemini-4-live`, 2026-12-02) is the Live API model for real-time
    voice agents. Leaving out `thinking_level` (or using `MINIMAL`) gives over 3x faster
    time to first audio than Gemini 3.8 Live; `LOW` to `HIGH` add multi-step reasoning
    and asynchronous tool calls. It offers 2,000+ preset voices, voice replication on
    Tier 3, Proactive Video, and mid-session instruction and tool changes via
    `send_context_update`. *Gemini 4 Live Translate* (`gemini-4-live-translate`)
    translates speech in 70+ languages, starting in under two seconds. Both keep the
    token prices of the models they replace (3.8 Live and 3.5 Live Translate), with
    higher rate limits (Google's figures; no context window given).
  - *Gemini Live 1* (`gemini-live-1`, GA 2026-12-16 on Free and Paid tiers) serves the
    new Live Interactions API (WebRTC and WebSocket, with ephemeral `auth_tokens` for
    browsers) and `BidiGenerateContent`, with 70+ languages and 2,000+ voices.
    `gemini-4-live` stays available with no shutdown date. *Gemini Live Duplex 1*
    (`gemini-live-duplex-1`, v1beta) is full-duplex with barge-in and live 1 FPS camera
    or screen video, but not for always-on use. Prices were not given in the changelog
    ([source](../../sources/2026/12/2026-12-17-gemini-live-1-ga-duplex.md)).
  - *Gemini Helium* (`gemini-helium`, GA 2026-12-18) succeeds Hydrogen at the same
    standard price ($1.50 / $7.50 per 1M, $0.075 cached; Batch and Flex half that),
    with stronger agentic coding and multimodal reasoning. 1M-token unified context,
    65,536 output tokens per request by default, thinking levels `minimal` to `xhigh`
    (default `high`), computer use and tool retrieval (preview); no Live API and only
    implicit caching. Free tier included. Launched with four robotics plugins for
    Antigravity ([source](../../sources/2026/12/2026-12-21-gemini-helium-ga.md)).
  - *Gemini 4 Hydrogen* (`gemini-4-hydrogen`, GA 2026-11-12; superseded by Helium on
    2026-12-18, no deprecation date seen) was the lowest-cost Gemini 4 model, built for fast execution: 1M input and up to 1M output tokens, thinking
    levels low/medium/high (default) plus a new `xhigh`, free tier included. Google
    positions it as the upgrade from 3.8 Flash (about 2.5x faster, Terminal-Bench 4.1 57%
    vs 18.2%, over 5x fewer fabricated claims) and as a worker or verifier under Carbon;
    in Antigravity's Orchestrator, mixing Carbon and Hydrogen came close to Carbon alone
    with about 24% less quota (Google's figures). It is the default model of the
    Antigravity agent in Gemini Managed Agents, and GA on Gemini Enterprise Agent
    Platform since 2026-11-12. No "Flash" name is used for Gemini 4.
  - *Gemini 3.8 Flash* (GA 2026-09-02) was the newest Flash model before Hydrogen,
    aimed at long-horizon coding, agents, and enterprise workflows: 1M input and 64K
    output tokens, text, image, video, audio, and PDF input, thinking levels, and
    computer use (GA since 2026-10-30).
  - *Gemini 3.1 Pro Preview* is the newest 3.x Pro model on the pricing page
    (2026-10-07).
  - The July 2026 release added 3.6 Flash, 3.5 Flash-Lite, and 3.5 Flash Cyber, with no
    3.5 Pro.
  - *Deprecated on 2026-10-08:* Gemini 3.7 Flash (released 2026-08-13) and 3.5 Flash
    (2026-05-19). Their requests are now routed to 3.8 Flash and 3.6 Flash, and no
    shutdown dates are set. The Deep Research agent
    `deep-research-pro-preview-12-2025` shut down on 2026-10-23; use
    `deep-research-preview-04-2026` or `deep-research-max-preview-04-2026`.
    `gemini-embedding-2-preview` was deprecated on 2026-11-06; its requests go to
    `gemini-embedding-2` at that model's rates, and the two share an embedding space, so
    stored vectors stay valid (see [embeddings](../fundamentals/embeddings.md)).
  - *Gemini 2.5:* since 2026-09-18, only existing active users can use it. 2.5 Pro and
    2.5 Flash were deprecated on 2026-11-02. Since 2026-12-01 their requests are routed
    to 3.8 Flash and 3.5 Flash-Lite and billed at those models' rates (confirmed in the
    changelog, checked 2026-12-13). Breaking changes: `thinking_level` replaces
    `thinking_budget`, sampling parameters are removed, and prefilled model turns are not
    accepted.
  - *Gemini Omni 1.2 Flash* (`gemini-omni-1.2-flash`, GA 2026-11-05) is the current
    Omni model: 15-second video, 30% cheaper video output than 1.1, and doubled paid
    rate limits. Calls to `gemini-omni-1.1-flash` route to it at 1.2 Flash rates; the
    earlier notice gave 2026-12-03, but the changelog entry of 2026-12-10 dates the switch
    to 2026-12-10, when 1.1 was also removed from AI Studio
    ([changelog](../../sources/2026/12/2026-12-11-gemini-transcribe-1.md)).
  - *Gemini Transcribe 1* (`gemini-transcribe-1`, 2026-12-10) is the dedicated
    speech-to-text model: up to 8 hours of audio, word timestamps, 8-speaker diarization,
    1,000-term vocabulary, 93 languages, at $1.25 audio in / $7.50 text out per 1M
    tokens (about $0.19 per hour). `gemini-transcribe-live-1` is the streaming version
    on the Live API ($2.50 / $15.00). Both replace the `gemini-3.5-transcribe` models
    with a model-ID change.
  - *Nano Banana 3* (`gemini-nano-banana-3`, GA on the paid tier 2026-12-08) is the
    image model: object-level edits, 3–6 editable layers, transparent PNG, layered SVG,
    upscaling to 8K, and `minimal`/`medium`/`high` thinking (prices on Google's pricing
    page, not recorded here).
  - *Lyria 4* (`lyria-4`, GA on the paid tier 2026-12-15, $0.10 per request) generates
    48 kHz songs of up to 5 minutes with section and stem editing
    ([source](../../sources/2026/12/2026-12-16-lyria-4-music-generation.md)). Lyria
    RealTime and the Live Music API shut down on 2026-12-15 with no real-time
    replacement.
- **Gemini 4 Argon:** first released to cybersecurity partners in the Fairwind Program on
  2026-09-30, then publicly on 2026-10-13 (paid API tier, Gemini app for Pro and Ultra
  subscribers, Antigravity). On the Gemini API it is a Stable, GA model (model page
  checked 2026-10-15). It is also GA on the Gemini Enterprise Agent Platform (Vertex AI)
  since 2026-10-13, in `global`, `us`, `eu`, `europe-west2`, and `asia-southeast1`, with
  retirement there "October 13, 2027 or later". Input and output
  share a 1M-token limit. Output defaults to 64K tokens per synchronous request and goes
  up to 1M with "long decode". Thinking levels are low, medium, and high. It supports
  implicit caching only (no explicit caching). Computer use was a preview feature at
  launch and is GA since 2026-10-30 (not on the Cyber Permissive variant). Google claims
  #1 on the Vals Index (a vendor claim, not independently checked).
- **Gemini 4 Argon safety:** Google applied its strongest Frontier Safety Framework
  safeguards for cyber and biology (input screening, activation probes, multi-step
  monitoring), and reports 0.7% attack success on Gray Swan's indirect prompt injection
  benchmark. See [security](../practices/security.md).
- **Robotics:** Google pitches Argon itself as a physical reasoning model for robotics
  (87% on ERQA), not a separate robotics model.
- **Voice and speech:** Gemini 3.8 Live (and a Live Extended Thinking variant) from
  2026-09-15; 3.8 Flash TTS and Flash-Lite TTS GA on 2026-09-22. Since 2026-11-04,
  voice remixing changes a prebuilt or designed voice with natural-language instructions
  (`POST /v1beta/voices` with `gemini-3.8-flash-tts`, or in AI Studio) and returns a
  reusable `voice_...` ID for both TTS models.
- **Image models ("Nano Banana"):** Flash-class image generation and editing models.
  The current one is `gemini-nano-banana-2.1` (GA 2026-10-06): panoramic ratios up to
  8:1, 1K–4K output at every ratio, up to 14 reference images. Its predecessor
  `gemini-3.1-flash-image` is deprecated, with no shutdown date yet.
- **Antigravity:** Google's agent preview (`antigravity-preview-09-2026` since
  2026-09-17) uses PascalCase tool parameters and line-range file edits. Gemini CLI has
  no Gemini 4 model (checked 2026-11-20 up to the v0.71.0 nightly); Google points to
  Antigravity for Gemini 4 coding work.
- **World model:** Genie 4 (`models/genie-4`), a real-time interactive world model, is
  GA on the Interactions API (2026-11-19) at $1.50 input, $9 text output, and $17.50
  video output per 1M tokens (about $0.10 per second of video).
- **Documents and media input:** since 2026-11-18 the API accepts Office and
  OpenDocument files and can slice documents, spreadsheets, video, and audio (page
  ranges, tabs, cell ranges, time intervals) so only the part you need is sent and
  billed.
- **Changelog location:** the Gemini API changelog now lives at
  aistudio.google.com/docs/changelog (the ai.google.dev URL redirects, noted
  2026-11-20).

## How to use it

- Moving between Gemini 4 models needs only a new model ID. Moving from 3.8 Flash or
  older to Gemini 4: drop sampling parameters and `cached_content`, and raise output caps
  and timeouts; the `gemini-api-dev` skill can automate this (Neon guide, 2026-11-18).

- The Gemini API docs moved from ai.google.dev to aistudio.google.com/docs, and the
  Vertex AI docs now live under "Gemini Enterprise Agent Platform" on
  docs.cloud.google.com (old addresses redirect; noticed 2026-11-02 and 2026-11-08). The
  API changelog is at aistudio.google.com/docs/changelog.
- Flash models are the usual starting point for high-volume work.
- Watch the deprecations page: deprecated Flash models may be routed to a newer model
  automatically, so pinning a model name does not guarantee the same model.
- Use Gemini for heavy video and audio input, where it has long been strong.
- Prices per 1M tokens (input / output, paid tier, as of 2026-10-07; Argon as of
  2026-10-14; Carbon as of 2026-11-10): 4 Carbon and 4 Argon both $2 / $10 until
  2026-11-30, then $4 / $20; 4 Neon $3 / $15 ($0.15 cached input, flat, as of
  2026-11-18); 4 Hydrogen $1.50 / $7.50 ($0.075 cached input, flat
  across the context window, as of 2026-11-12); 3.8 Flash
  $0.75 / $3.75 (doubling on 2027-01-01; 3.7 Flash was priced the same), 3.5 Flash
  $1.50 / $9.00 (deprecated; no longer on the pricing page on 2026-11-03), 3.1 Pro
  Preview $2 / $12 ($4 / $18 above 200K), 2.5 Pro $1.25 / $10 (routed to and billed as
  3.8 Flash since 2026-12-01), 2.5 Flash-Lite $0.10 / $0.40. Added on 2026-10-26 from the page updated
  2026-10-22: 3.6 Flash $0.75 / $3.75 (the same as 3.8 Flash, including the doubling),
  3.5 Flash-Lite $0.30 / $2.50, and 3.1 Flash-Lite $0.25 / $1.50. See
  [cost and caching](../practices/cost-and-caching.md).
- Data retention: new paid-tier projects created on or after 2026-10-26 log Generate
  Content API requests by default (`store=true`), and keep them for 55 days unless you
  choose 7, 14, or 28. Send `store=false` per request, or turn logging off in the Logs
  and Datasets settings, for sensitive data. Older projects keep their setting.
- From the shell or a coding agent: the `gemini-api` CLI (open-source beta since
  2026-10-27) wraps the Interactions API. `gemini-api configure --api-key ...`, then
  for example `gemini-api analyze -i report.pdf "Summarise"` or `gemini-api agent run
  "..." --agent deep-research-preview-04-2026 --background --stream=false`. Use
  `-o json` and `--dry-run` from agents, and pin a version in CI. It is separate from
  Gemini CLI, the coding agent, which since 0.66.0 (2026-10-27) warns that it is not yet
  optimised for Gemini 4. As of 2026-11-20 (v0.71.0 nightly) its model list has no
  Gemini 4 model at all (newest: 3.8 Flash), and its docs point Gemini 4 users to
  Antigravity.
- Function calling: since 2026-11-05, function responses can carry Office and
  OpenDocument files, audio, and video (inline or as file URIs) in GenerateContent and
  the Interactions API. PPT, ODP, and ODS inputs are accepted (ODS: the first sheet's
  data and formulas).
- Computer use: add a `computer_use` tool with an `environment` (browser, desktop, or
  mobile) in the Interactions or GenerateContent API (`google-genai` 2.7.0+). Your
  client runs the actions and must handle `safety_decision` confirmations. Google
  recommends 3.8 Flash; 3.5 Flash-Lite is the cheap, low-latency option. It is billed
  as regular tokens at the model's price and is not on the free tier (pricing page,
  2026-11-03). Turn on `enable_prompt_injection_detection` (off by default). See
  [tool use](../agents/tool-use.md).
- Classification, routing, and grading: use the Decisions API instead of parsing
  generated text. The newest model is Gemini Decision 2 (`gemini-decision-2`,
  2026-12-15): same $0.10 per 1M input price and no output charge, same inputs and 256K
  limit, and Google claims a tied top score (79) on the Artificial Analysis Decision Index
  with 120–170 ms latency
  ([source](../../sources/2026/12/2026-12-16-gemini-decision-2.md)). Decision 2's rate
  limits were not checked. Gemini Decision 1 (`gemini-decision-1`, 2026-11-11) answers
  yes/no (`noul`), multiple-choice (2–255 options), and rubric-score questions with
  probabilities and a confidence value, over text, images, audio, video, or PDFs (up to
  256K tokens and 1,000 questions per request). Price $0.10 per 1M input tokens, no
  output charge, free tier in AI Studio. Rate limits run from 200 RPM (free) to
  90,000 RPM (Tier 3), and there is no Batch API (checked 2026-12-14). In Python:
  `client.decisions.create(model="gemini-decision-1", ...)` on the `v1beta` API.
  Vertex AI support is "coming soon". Google claims 150–250 ms latency and the lowest
  calibration error on its own, unnamed benchmark suite. OpenAI's equivalent is covered in
  [GPT](gpt.md).

## Current state

- **2026-12-21:** [Gemini Helium](../../sources/2026/12/2026-12-21-gemini-helium-ga.md)
  (`gemini-helium`) is GA since 2026-12-18 on free and paid tiers, replacing Hydrogen
  as the low-cost model at the same price. Antigravity gets a "Robotics & Hardware
  Engineering" plugin shelf (planning and control, MuJoCo simulation, CAD, human-robot
  interaction). Google's figures (not independently checked): up to 55% faster and 58%
  fewer tokens than Hydrogen on robotics control tasks.
- **2026-12-17:** [gemini-live-1 is GA and gemini-live-duplex-1 is out](../../sources/2026/12/2026-12-17-gemini-live-1-ga-duplex.md)
  (2026-12-16), with WebRTC and WebSocket transports for the Live Interactions API.
  ADK 2.17 now defaults its classifiers to Gemini Decision 2 (see
  [frameworks](../frameworks/landscape.md)).
- **2026-12-16:** [Gemini Decision 2](../../sources/2026/12/2026-12-16-gemini-decision-2.md)
  (`gemini-decision-2`, 2026-12-15) joins Decision 1 on the Decisions API at $0.10 per
  1M input, with no output charge (see How to use it). On the same day
  [Lyria 4](../../sources/2026/12/2026-12-16-lyria-4-music-generation.md) went GA,
  Lyria RealTime shut down, and Gemini 4 Argon began routing to Carbon (see Key
  concepts).
- **2026-12-14:** [Gemini 4 caching changes](../../sources/2026/12/2026-12-14-gemini-4-cache-write-pricing.md)
  (announced 2026-12-11, in effect 2027-01-12). Cache writes on all Gemini 4 models will
  cost 1.25x base input (Carbon and Argon $5.00, Neon $3.75, Hydrogen $1.875 per 1M).
  Reads stay at 0.05x, and a minimum 5-minute TTL becomes the default. To opt out per
  request, use `cache_control={"mode": "off"}`. Batch and Gemini 3.x are unchanged.
  Gap fill: Decision 1 rate limits are now published (see Open questions).
- **2026-12-11:** [Gemini Transcribe 1 and Transcribe Live 1](../../sources/2026/12/2026-12-11-gemini-transcribe-1.md)
  (2026-12-10) replace the 3.5 transcription models, with the batch model 37% cheaper.
  `gemini-omni-1.1-flash` left AI Studio and its API calls now route to Omni 1.2 Flash.
  The API changelog moved from `ai.google.dev` to `aistudio.google.com/docs/changelog`
  (the old URL redirects).
- **2026-12-09:** AI Studio adds a Managed Agents dashboard (triggers, workspace files,
  allowlists, credentials). Nano Banana 3 went GA the day before (see Key concepts).
- **2026-12-02:** DeepMind's Antigravity science tools (2026-12-01) give a rare published
  cost comparison between tiers. On data curation, Gemini 4 Neon reached 0.63 F1 at
  about $0.38 per paper, against 0.65 F1 at about $1.05 for Carbon (prices as of
  2026-12-01, excluding harness costs). For bulk extraction, the cheaper tier loses
  little accuracy.
- **2026-11-19:** Gemini 4 Neon (GA 2026-11-18) is not yet on Gemini Enterprise Agent
  Platform; Carbon (2026-11-10) and Hydrogen (2026-11-12) are GA there. Neon defaults
  to `high` thinking (Carbon and Argon: `medium`), so check output costs when switching.
- **Coming dates:** 3.8 Flash and 3.6 Flash prices double on 2027-01-01, and Gemini 4
  cache writes cost 1.25x input from 2027-01-12 (see 2026-12-14). Already in effect:
  Carbon and Argon at $4 / $20 since 2026-12-01, Gemini 2.5 Pro and 2.5 Flash routed to
  3.8 Flash and 3.5 Flash-Lite since 2026-12-01, Omni 1.1 Flash routed to 1.2 since
  2026-12-10, and Argon routed to Carbon since 2026-12-15 (see Key concepts).

## Open questions

- Smaller Gemini 4 models: answered 2026-11-13. Gemini 4 Hydrogen (2026-11-12) is the
  small, cheap Gemini 4 model. Still open: whether a Flash-Lite-class model will follow.
  Hydrogen on Vertex AI: answered 2026-11-19 (GA on Gemini Enterprise Agent Platform
  since 2026-11-12).
- Gemini 4 on Gemini Enterprise Agent Platform and Gemini CLI: partly answered
  2026-11-19. Carbon is GA there since 2026-11-10 (release notes). Still open: when Neon
  arrives there. Gemini CLI: answered 2026-11-20, no Gemini 4 model (Carbon, Neon,
  Hydrogen, or Argon) is in its model list, release notes up to the v0.71.0 nightly, or
  docs; Google points to Antigravity instead.
- Gemini 4 Neon has no Google blog post or benchmark figures; only the changelog and the
  "What's new" guide describe it (checked 2026-11-19).
- Computer Use GA (2026-10-30): pricing answered on 2026-11-03 (regular tokens at the
  model's price, no free tier). Still open: rate limits, and the docs page still does
  not say GA.
- Is traffic routed from deprecated 3.5 Flash to 3.6 Flash billed at the 3.6 Flash
  price? The deprecations page confirms the routing but still does not say how it is
  billed (checked 2026-12-14). The 2.5
  notices of 2026-11-02 do say routed traffic is billed at the target's rates, and 3.5
  Flash is no longer on the pricing page, so 3.6 Flash pricing is likely but
  unconfirmed.
- Nano Banana 2.1 per-image prices were not on its model page on 2026-10-07.
- Is the Decisions API GA or preview? Rate limits were answered on 2026-12-14: the
  rate-limits page lists Free 200 RPM, Tier 1 4,500 RPM, Tier 2 15,000 RPM, and Tier 3
  90,000 RPM, with no Batch API support
  ([source](../../sources/2026/12/2026-12-14-gemini-decision-1-rate-limits.md)). The
  release stage is still open. The models page and the 2026-11-11 changelog entry give
  no label, `/docs/decisions` still returned 404 on 2026-12-14, and the Python example
  uses the `v1beta` API version.

## Sources

- [Gemini Helium generally available, with robotics plugins for Antigravity](../../sources/2026/12/2026-12-21-gemini-helium-ga.md)
- [Gemini API changelog: gemini-live-1 GA and gemini-live-duplex-1 (2026-12-16)](../../sources/2026/12/2026-12-17-gemini-live-1-ga-duplex.md)
- [Gemini Decision 2: a frontier decision model](../../sources/2026/12/2026-12-16-gemini-decision-2.md)
- [Lyria 4: evolving music generation into co-production](../../sources/2026/12/2026-12-16-lyria-4-music-generation.md)
- [Gemini API changelog: Gemini 4 prompt caching price changes from 2027-01-12](../../sources/2026/12/2026-12-14-gemini-4-cache-write-pricing.md)
- [Gemini API rate limits: Gemini Decision 1](../../sources/2026/12/2026-12-14-gemini-decision-1-rate-limits.md)
- [Gemini API changelog: Gemini Transcribe 1 and Transcribe Live 1](../../sources/2026/12/2026-12-11-gemini-transcribe-1.md)
- [Nano Banana 3, AI Studio Managed Agents dashboard, and Lyria RealTime shutdown](../../sources/2026/12/2026-12-09-gemini-nano-banana-3.md)
- [Gemini 4 Live and Gemini 4 Live Translate](../../sources/2026/12/2026-12-03-gemini-4-live.md)
- [Scientific data curation and citation checks in Google Antigravity](../../sources/2026/12/2026-12-02-antigravity-scientific-literature-plugin.md)
- [Gemini 4 Argon](../../sources/2026/10/2026-10-04-gemini-4-argon.md)
- [Three new Gemini models, July 2026](../../sources/2026/10/2026-10-04-gemini-july-2026-models.md)
- [Gemini API changelog, September 2026](../../sources/2026/10/2026-10-06-gemini-api-changelog-september-2026.md)
- [Gemini 3.8 Flash model page and pricing](../../sources/2026/10/2026-10-06-gemini-3-8-flash-model-page.md)
- [Gemini Nano Banana 2.1 model page](../../sources/2026/10/2026-10-07-gemini-nano-banana-2-1.md)
- [Gemini Developer API pricing](../../sources/2026/10/2026-10-07-gemini-api-pricing.md)
- [Gemini API deprecations, October 2026](../../sources/2026/10/2026-10-12-gemini-api-deprecations-october-2026.md)
- [Gemini 4 Argon: Built to solve your hardest problems](../../sources/2026/10/2026-10-14-gemini-4-argon-public-launch.md)
- [Developing Gemini 4 Argon responsibly and safely](../../sources/2026/10/2026-10-14-gemini-4-argon-safety.md)
- [Gemini 4 Argon for Robotics](../../sources/2026/10/2026-10-14-gemini-4-argon-for-robotics.md)
- [Gemini 4 Argon model page](../../sources/2026/10/2026-10-15-gemini-4-argon-model-page.md)
- [On-device scam detection with a fine-tuned Gemma](../../sources/2026/10/2026-10-15-gemma-on-device-scam-detection.md)
- [Gemini API logs and datasets: storage on by default](../../sources/2026/10/2026-10-27-gemini-api-logging-default-on.md)
- [Gemini API CLI (gemini-api) beta](../../sources/2026/10/2026-10-28-gemini-api-cli-beta.md)
- [Gemini API Computer Use generally available](../../sources/2026/11/2026-11-02-gemini-computer-use-ga.md)
- [Gemini 4 Argon on Gemini Enterprise Agent Platform](../../sources/2026/11/2026-11-02-gemini-4-argon-vertex-ga.md)
- [Gemini API changelog: Gemini 2.5 Pro and 2.5 Flash deprecated](../../sources/2026/11/2026-11-03-gemini-2-5-pro-flash-deprecation.md)
- [Voice remixing for Gemini 3.8 TTS](../../sources/2026/11/2026-11-05-gemini-tts-voice-remixing.md)
- [Gemini API changelog, 2026-11-05](../../sources/2026/11/2026-11-06-gemini-api-files-in-function-responses.md)
- [Gemini Embedding 2 Preview deprecated](../../sources/2026/11/2026-11-09-gemini-embedding-2-preview-deprecation.md)
- [Gemini 4 Carbon is now available](../../sources/2026/11/2026-11-11-gemini-4-carbon-available.md)
- [Gemini Decisions API](../../sources/2026/11/2026-11-12-gemini-decisions-api.md)
- [Introducing Gemini 4 Hydrogen](../../sources/2026/11/2026-11-13-gemini-4-hydrogen.md)
- [Gemini 4 Neon](../../sources/2026/11/2026-11-19-gemini-4-neon.md)
- [Gemini Enterprise Agent Platform release notes, November 2026](../../sources/2026/11/2026-11-19-gemini-agent-platform-november-releases.md)
- [Gemini API: tool retrieval (preview) and Genie 4 GA](../../sources/2026/11/2026-11-20-gemini-api-tool-retrieval-preview.md)
- [Gemini CLI v0.69.0 and its Gemini 4 model support](../../sources/2026/11/2026-11-20-gemini-cli-0-69-model-support.md)
