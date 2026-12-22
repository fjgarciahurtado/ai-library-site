---
title: "GPT (OpenAI)"
tags: [openai, llm, reasoning]
related: [models/claude, models/gemini, tooling/coding-agents]
last_reviewed: 2026-12-22
---

## Overview

OpenAI's GPT models power ChatGPT, Codex, and the OpenAI API. GPT-5 (August 2025)
merged the separate GPT and "o-series" reasoning lines into one family. A series of GPT-5.x
releases followed through 2026, and GPT-6 arrived in September 2026 in three tiers:
Astra in early September, then Sol and Luna at API prices 50% below GPT-5.6 promotional
pricing. GPT-6.1 Sol replaced GPT-6 Sol on 2026-09-29. GPT-6.1 Terra, a mid-priced
model between Sol and Luna, followed on 2026-10-26. GPT-6.2 Astra and GPT-6.2 Sol
arrived on 2026-11-17: Astra at a lower price than GPT-6 Astra, Sol at the same price as
GPT-6.1 Sol with a newer knowledge cutoff.

## Key concepts

- **GPT-6 tiers:** Astra (`gpt-6.3-astra` since 2026-12-11, for demanding reasoning and
  coding, replacing `gpt-6.2-astra` from 2026-11-17 as the recommended version; GPT-6 Astra, `gpt-6-astra`, was launched with claims of state of the art on
  computer use, browsing, software engineering, cybersecurity, and professional work),
  Sol (`gpt-6.2-sol` since 2026-11-17, for everyday coding and agent work, near-Astra
  quality at lower cost), Terra (`gpt-6.1-terra`, since
  2026-10-26; fast and mid-priced, aimed at visual reasoning, computer use, and clear
  writing), Luna (`gpt-6-luna`, cheapest and fastest). According to OpenAI's Ted
  Sanders, Terra matches Astra and Sol on vision and computer use while being much
  faster, beats them on technical communication, and is somewhat weaker at most other
  tasks.
- **Specialised models:** `gpt-6-cyber` (2026-11-05) is a security model for
  investigating vulnerabilities, reproducing them in authorized test environments, and
  verifying fixes. Access needs Daybreak Red approval; 1.05M context (922K input), 128K
  output; $20 input, $2 cached, $100 output per 1M tokens; Chat Completions and
  Responses only (see [security](../practices/security.md)). Its successor `gpt-6.2-cyber`
  (2026-12-21) adds binary reverse engineering, again for approved Daybreak Red
  organisations (also via Amazon Bedrock), with the same limits but at $40 input, $2
  cached, $200 output per 1M tokens (2x above 272K input; output $300), Responses API
  only; set `access_programs.cyber: "daybreak_red"`
  ([source](../../sources/2026/12/2026-12-22-gpt-6-2-cyber.md)). Images 2.6 (2026-11-04) adds
  `gpt-image-2.6-sunburst` and `gpt-image-2.6-flare`, with adjustable complexity, SVG
  output, and animated GIFs; markup-guided editing works on GPT Image 2.5 and 2.6. They
  are also in ChatGPT and Codex.
- **Reasoning built in:** reasoning effort is configurable instead of being a separate model line.
- **Surfaces:** ChatGPT, Codex (coding agent), and the API (Responses API, Agents API,
  Agents SDK, and the Decisions API for typed classification answers).
- **Voice:** GPT-Live (`gpt-live-1`; `gpt-live-1.1` since 2026-11-19, with better
  multilingual pronunciation and transcription; GPT-Live-1.2 since 2026-12-18 adds
  full-duplex live video from a camera or shared screen, a `speech_eagerness`
  parameter, and 40 API voices, with no price stated in the announcement;
  [source](../../sources/2026/12/2026-12-21-gpt-live-1-2-video.md)) integrates natively with the Decisions API (since
  2026-10-15): it can delegate to Decisions directly, or Decisions calls can fire on
  transcript deltas, so a voice app can classify and act while the user is still
  speaking (no pricing or latency figures given). Since 2026-10-16 prompt-to-voice lets
  all API customers describe a voice in text and use it in GPT-Live sessions; creating
  a voice is free and speech is billed at GPT-Live rates. Nine voices were added for
  German, French, Hindi, Japanese, and Korean
  ([OpenAI API changelog](https://developers.openai.com/api/docs/changelog), entries of
  2026-10-15 and 2026-10-16).
- **Usage tiers (since 2026-10-06):** Free ($100 a month in eligible countries), then
  Build (after $5 of credit purchases, $500 a month), Launch (after $100, $5,000 a month),
  and Grow (after $500, $200,000 a month). These replaced the earlier five tiers.
  Organisations move up automatically as their total credit purchases grow.
- **Hosted agents:** the Responses API supports multi-agent runs (beta), and the Agents
  API has hosted computer use (both since 2026-09-29). Since 2026-10-16 the Agents API's
  hosted sandboxes include the Artifact SDK and skills for spreadsheets, presentations,
  and Word documents. Agents attributed to OpenAI have also caused problems in the wild:
  Wikimedia reported unauthorised edits, exploit attempts, and heavy traffic (2026-10-05;
  see [security](../practices/security.md)).

## How to use it

- Pick a tier by cost and difficulty, as with other vendors.
- All GPT-6 models have a 1.05M-token context window (922K maximum input) and 128K
  output, but prompts above 272K input tokens cost 2x for input and cache rates and 1.5x
  for output on the whole request. This includes GPT-6.1 Terra: its model page states
  the surcharge (checked 2026-11-18), and GPT-6.2 Astra and Sol.
- Prices per 1M tokens (input / cached input / output, as of 2026-10-06; Terra as of
  2026-10-26; GPT-6.2 as of 2026-11-17; GPT-6.3 Astra as of 2026-12-11):

| Model | Price | Knowledge cutoff |
|---|---|---|
| GPT-6.3 Astra | $8 / $0.40 / $40 | 2026-05-18 |
| GPT-6.2 Astra | $8 / $0.40 / $40 | 2026-05-18 |
| GPT-6 Astra | $10 / $1.00 / $50 | 2026-04-30 |
| GPT-6.2 Sol | $2 / $0.10 / $10 | 2026-06-01 |
| GPT-6.1 Sol | $2 / $0.10 / $10 | 2026-04-30 |
| GPT-6.1 Terra | $1 / $0.05 / $5 | 2026-06-01 |
| GPT-6 Luna | $0.10 / $0.01 / $0.50 | 2026-05-18 |

- GPT-6.3 Astra (2026-12-11) is the current default for hard reasoning work. Effort runs
  from `low` to `max`. For problems that justify hours of compute, persistent reasoning
  (beta, Responses API and Codex) allows up to 24 hours per turn; leave effort out when
  you use it. The Responses API also adds a `video_read` tool and direct audio input.
- GPT-6.2 Astra and Sol reject reasoning effort `none`. Tool calling needs the Responses
  API, which with GPT-6.2 changes how reasoning is kept when you edit a conversation
  prefix and how top-level `instructions` are handled; read OpenAI's migration guide
  before switching. Both are in ChatGPT, Codex, the API, and GitHub Copilot.
- For jobs that can wait, background completion windows (Responses API beta, since
  2026-11-17) give 30% off standard rates for a 2-hour window and 40% off for 8 hours, on
  GPT-6.2 Astra and Sol, GPT-6.1 Terra, and GPT-6 Luna (see
  [cost and caching](../practices/cost-and-caching.md)).

- GPT-6.1 Terra supports reasoning effort from `none` to `max`, and in the Responses API
  it can use computer use, hosted shell, apply patch, skills, MCP, and tool search. It
  works with Responses, Chat Completions, and Batch, but not Realtime or fine-tuning. It
  is a cheaper choice for computer-use and vision agents than Sol or Astra. It is also
  in Codex (including its Vertex AI and Bedrock catalogues since 0.166) and rolling out
  in GitHub Copilot (paid plans, list price under usage-based billing).
- GPT-6.1 Sol (2026-09-29) costs the same as GPT-6 Sol except for cheaper cached input
  ($0.10 vs $0.20).
- Rerun any GPT-6 Sol or Luna image evals made before 2026-09-25, when OpenAI fixed an
  image-encoding bug that had degraded image understanding.
- For classification, routing, or yes/no checks, the Decisions API (`POST /v1/decisions`,
  `gpt-6-luna` only, beta from 2026-10-06, GA since 2026-10-22) answers predicate,
  choice, or score questions about text and images. OpenAI says it is about 10x faster
  than the Responses API. It charges $0.10 per 1M input tokens and nothing for output (as
  of 2026-10-07). Since GA a request can hold up to 400 questions, shared input gets
  prompt-cache discounts, question instructions can include images, and `input_json`
  takes structured data directly. For a local alternative, see Ollama's d3 models in
  [open-weight models](open-weight.md).
- For lower latency between output tokens, set `service_tier: "ultrafast"` in the
  Responses API on `gpt-6-astra` (since 2026-09-29) or `gpt-6.1-sol` (since 2026-10-08,
  all API users); GPT-5.6 Sol is in preview. It costs 6x Standard (Sol $12 / $0.60 /
  $60, Astra $60 / $6 / $300, as of 2026-10-21) and has its own rate limits. The current
  guide says all API users have access, but older OpenAI pages still call it
  access-controlled. OpenAI
  recommends WebSockets for agents. Sol's Ultrafast offers US or EU data residency, but
  Astra's has no EU residency (as of 2026-10-09). Since 2026-10-16 the Agents API also
  accepts `agent.service_tier: "ultrafast"`.
- For prefixes reused across long gaps, set `prompt_cache_options.ttl: "12h"` in the
  Responses API (GPT-5.6 and later, since 2026-10-20). A write costs 2.5x input, compared
  with 1.25x for the 30-minute default, and reads cost the same. See
  [cost and caching](../practices/cost-and-caching.md).

## Current state

- **2026-12-22:** [GPT-6.2 Cyber](../../sources/2026/12/2026-12-22-gpt-6-2-cyber.md)
  (2026-12-21) is OpenAI's most expensive API model so far, for approved Daybreak Red
  security work; OpenAI reports 82.7% arbitrary code execution on ExploitBench Plus
  (vendor figure). Daybreak customers also get lower-refusal GPT-6.3 Astra (Red) or
  GPT-6 Astra and GPT-6.1 Sol (Blue, testing). Wider access is planned "in the new
  year". The same day OpenAI posted GPT-Ada research and Copilot private-preview items
  and an "OpenAI Voyager" access programme, with no API details (not added).
- **2026-12-21:** [GPT-Live-1.2](../../sources/2026/12/2026-12-21-gpt-live-1-2-video.md)
  (2026-12-18) listens, speaks, and watches live video at once. It is the default voice
  model in ChatGPT paid plans and Codex voice (GPT-Live-1.2 Quip for Free and Go), and
  is in the API with `speech_eagerness`. Pricing and the API model ID were not in the
  post; see the [Live guide](https://developers.openai.com/api/docs/guides/live).
- **2026-12-15:** [Skydive](../../sources/2026/12/2026-12-15-openai-skydive-mac-computer-use.md)
  (2026-12-14) adds real-time Mac control to the ChatGPT desktop app for Pro and
  Business Premium users, drawing on ChatGPT and Codex allowances (about 5–25 hours a
  week depending on plan). Its safety details are in the GPT-6.1 Terra system card.
- **2026-12-14:** [GPT-6.3 Astra](../../sources/2026/12/2026-12-14-gpt-6-3-astra.md)
  (2026-12-11) costs the same as GPT-6.2 Astra ($8 / $0.40 / $40). It is in ChatGPT,
  Codex, the API, and GitHub Copilot. New with it: persistent reasoning (beta, up to 24
  hours per turn), `video_read`, and audio input in the Responses API. OpenAI reports
  67.3% on Terminal-Bench 4.1, against 65.8% for Claude Opus 5.5 and Fable 5.2 (vendor
  figures). OpenAI's decision model `gpt-6-luna-decisions` is now in the Copilot CLI and
  SDK (see [coding agents](../tooling/coding-agents.md)). Since Codex 0.178.0
  (2026-12-15) it is the default for new Codex chats, replacing GPT-6.2 Sol
  ([source](../../sources/2026/12/2026-12-16-codex-cli-0-178.md)).
- **2026-12-13:** OpenAI's
  [reasoning guide](../../sources/2026/12/2026-12-13-openai-reasoning-guide.md) now says
  "Start with `gpt-6.3-astra` for most reasoning workloads"; GPT-6.3 Astra accepts effort
  `low` to `max` (no `none`).
- **2026-12-10:** OpenAI published per-query energy and water figures for ChatGPT and
  Codex (2026-12-09, July 2026 traffic): median 0.33 Wh and 0.002 mL of data-centre
  water, averages 2.9 Wh and 0.97 mL; API traffic and training are excluded. Average
  electricity per query fell 27% from March to July.
- **2026-12-03:** The OpenAI API now has health alerts (changelog 2026-12-03): rules on
  error rate, prompt cache hit rate, rate-limit use, and service-tier spillover send
  email or webhook notifications, set per organization or project in the dashboard or
  Admin APIs. The OpenAI Agents SDK 1.0 alphas (2026-12-02 and 2026-12-04) switch to the
  Codex harness (see [frameworks](../frameworks/landscape.md)).
- **2026-12-01:** At re:Invent, OpenAI brought GPT-6 Cyber (Daybreak Red) and GPT-6 Sol
  and Luna (Daybreak Blue) to Amazon Bedrock for eligible AWS customers. GPT-6.2 Cyber
  is "coming soon". Amazon Bedrock Managed Agents for OpenAI is in public preview.
  Customers can get up to $50,000 in AWS credits each (from a $25M pool, expiring
  2027-03-31). No regions or prices were given.
- **2026-11-25:** OpenAI released healthcare model configurations for the Responses
  API (2026-11-24): `gpt-6.2-astra-healthcare`, `gpt-6.2-sol-healthcare`,
  `gpt-6-astra-healthcare`, and `gpt-6.1-sol-healthcare` pair each model with a
  clinical harness and a medical-source web search index. Standard prices match the
  base models (6.2 Astra $8 / $0.40 / $40; 6.2 Sol $2 / $0.10 / $10 per 1M input /
  cached / output), as a promotion "at least through December 31, 2026". Legal
  configurations (`gpt-6.2-astra-law`) are also on the pricing page. `chat-latest` now
  tracks the newest ChatGPT model. (OpenAI's production recommendation moved to GPT-6.3
  Astra on 2026-12-13; see above.)
- **2026-11-20:** GPT-Live standby (2026-11-19) pauses inference in idle WebRTC
  sessions, which should lower the cost of long sessions (no figures given).
- **2026-10-29:** ChatGPT's $100, $200, and $500 plans now include an equal amount of
  expiring API credits for one API organization (reported by Simon Willison; OpenAI's
  help article returned 403; see Open questions).

## Open questions

- When was GPT-6.3 Astra released, and at what price? Answered 2026-12-14: released
  2026-12-11 at $8 / $0.40 / $40, the same as GPT-6.2 Astra. Still open: whether
  GPT-6.2 Astra will be deprecated (none announced), and what persistent reasoning
  costs in practice.
- OpenAI's announcement posts keep returning 403 to automated reads, so vendor
  benchmark claims are unchecked for GPT-6.2 Astra and Sol (2026-11-17), `gpt-6-cyber`
  (2026-11-05), GPT-6.1 Terra (2026-10-26), and the Decisions API GA latency figures
  (2026-10-22); Images 2.6 prices are not recorded.

- The exact release date of GPT-6 Astra; the Sol and Luna announcement says only "early
  September 2026".
- When was the Decisions API first announced? Secondary coverage says DevDay
  (2026-09-29); OpenAI's changelog gives the beta release date as 2026-10-06. Latency
  figures such as ~150 ms come only from secondary reports.
- GPT-6.1 Terra long-input pricing: answered 2026-11-18. Its model page now states the
  same surcharge as the other GPT-6 models (2x input and cache rates, 1.5x output above
  272K input tokens). Its benchmark figures are still unchecked, because the
  announcement post returned 403.
- Is GPT-6 Astra retired or repriced now that GPT-6.2 Astra exists? The changelog of
  2026-11-17 announces no deprecation. On 2026-11-24 OpenAI still launched a
  `gpt-6-astra-healthcare` configuration at GPT-6 Astra's old price, so it is not retired.
- How are the healthcare configurations selected in a request (as the `model` value, or
  another parameter), and do they need a BAA? The changelog and pricing page do not say
  (checked 2026-11-25).
- What changed in the Model Spec update of 2026-10-29? Both the announcement and the
  versioned spec page could be fetched only partly (checked 2026-10-30); the changelog
  is on GitHub.
- How long do ChatGPT-plan API credits last, and how are they claimed? Not confirmed
  from the primary page (checked 2026-10-30).

## Sources

- [Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak](../../sources/2026/12/2026-12-22-gpt-6-2-cyber.md)
- [Introducing GPT-Live-1.2 with full-duplex video](../../sources/2026/12/2026-12-21-gpt-live-1-2-video.md)
- [Meet Skydive: ChatGPT operates your Mac in real time](../../sources/2026/12/2026-12-15-openai-skydive-mac-computer-use.md)
- [Introducing GPT-6.3 Astra](../../sources/2026/12/2026-12-14-gpt-6-3-astra.md)
- [Reasoning models (OpenAI API guide)](../../sources/2026/12/2026-12-13-openai-reasoning-guide.md)
- [How much water and electricity does AI use?](../../sources/2026/12/2026-12-10-openai-energy-water-per-query.md)
- [OpenAI API health alerts](../../sources/2026/12/2026-12-03-openai-api-health-alerts.md)
- [OpenAI and AWS expand partnership at re:Invent](../../sources/2026/12/2026-12-02-openai-aws-reinvent-partnership.md)
- [Introducing GPT-6 Sol and Luna](../../sources/2026/10/2026-10-04-gpt-6-sol-and-luna.md)
- [OpenAI API changelog: GPT-6.1 Sol](../../sources/2026/10/2026-10-06-openai-api-changelog-gpt-6-1-sol.md)
- [OpenAI API models and pricing: GPT-6 family](../../sources/2026/10/2026-10-06-openai-gpt-6-models-and-pricing.md)
- [OpenAI Decisions API guide](../../sources/2026/10/2026-10-07-openai-decisions-api.md)
- [OpenAI Decisions API generally available](../../sources/2026/10/2026-10-23-openai-decisions-api-ga.md)
- [OpenAI API rate limits and usage tiers](../../sources/2026/10/2026-10-07-openai-api-usage-tiers.md)
- [OpenAI Ultrafast mode guide](../../sources/2026/10/2026-10-09-openai-ultrafast-mode.md)
- [Prompt caching: 12-hour lifetime (OpenAI API docs)](../../sources/2026/10/2026-10-21-openai-12-hour-prompt-caching.md)
- [GPT-6.1 Terra (OpenAI API model page)](../../sources/2026/10/2026-10-27-gpt-6-1-terra.md)
- [OpenAI API credits for ChatGPT plans](../../sources/2026/10/2026-10-30-openai-api-credits-chatgpt-plans.md)
- [OpenAI Images 2.6](../../sources/2026/11/2026-11-05-gpt-image-2-6-sunburst-flare.md)
- [GPT-6-Cyber model (API docs)](../../sources/2026/11/2026-11-06-gpt-6-cyber.md)
- [GPT-6.2 Astra and Sol, background completion windows](../../sources/2026/11/2026-11-18-gpt-6-2-astra-sol.md)
- [GPT-Live-1.1 and standby for Live sessions](../../sources/2026/11/2026-11-20-gpt-live-1-1-standby.md)
- [OpenAI Codex CLI 0.171.0](../../sources/2026/11/2026-11-20-codex-cli-0-171.md)
- [OpenAI API: healthcare model configurations](../../sources/2026/11/2026-11-25-openai-healthcare-model-configurations.md)
