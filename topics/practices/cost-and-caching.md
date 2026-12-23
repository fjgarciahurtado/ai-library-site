---
title: "Cost and caching"
tags: [cost, caching, tokens]
related: [fundamentals/tokens-and-context, models/claude, fundamentals/reasoning-models]
last_reviewed: 2026-12-23
---

## Overview

LLM costs are driven by tokens: input, output (including thinking), and cached input.
Most savings come from not reprocessing the same context, choosing the right effort and
model for each task, and batching work that is not urgent.

## Key concepts

- **Price per million tokens:** input and output priced separately; output costs more.
- **Prompt caching:** stable prefixes (tools, system prompt, documents, history) are
  reused at a much lower read price. Requires an exact prefix match.
- **Batch processing:** asynchronous jobs at about 50% off.
- **Effort:** lower effort means fewer thinking tokens and tool calls.
- **Model tier:** smaller models cost less, but may need more retries.
- **Cost per completed task:** the real metric. A cheaper request that fails is not cheaper.
- **Context hygiene:** trimming large tool results and stale history reduces every later request.

## How to use it

Free wins first, then trade-offs:

1. Turn on prompt caching; keep timestamps and per-request data out of the cached prefix.
2. Batch non-urgent work.
3. Trim tool outputs and drop stale context.
4. Lower effort where quality holds (chat, classification, subagents). In Claude Code,
   `CLAUDE_CODE_SUBAGENT_EFFORT` (2.1.316, 2026-10-31) runs subagents at a lower effort
   than the main session instead of inheriting it; subagents on another model use that
   model's own effort setting (2.1.317).
5. Only then consider cheaper models or multi-model cascades, and measure them with
   [evals](evals.md).

Other levers:

- **Time-of-day pricing:** some providers charge less outside peak hours. DeepSeek's
  off-peak rates are half its peak rates, so scheduling flexible work matters.
- **Long-context surcharges and introductory prices:** check where price tiers change.
  OpenAI charges more above 272K input tokens, Google's Gemini 4 Argon prices double
  after 2026-11-30, and Gemini 3.8 Flash prices double on 2027-01-01. Google's Pro
  models also charge more above 200K input tokens. Claude Haiku 5.5 costs 5x more above 100K prompt tokens, while other current Claude
  models charge one rate across their 1M window.
- **Cache read discounts differ by model:** most providers charge about 10% of input for
  cache reads, but Claude Opus 5.5 and Sonnet 5.5 charge 5% and Fable 5.1 and 5.2 2.5%
  (as of 2026-11-10). The deeper the discount, the more a stable prefix is worth. Not every
  model offers explicit caching: Gemini 4 Argon supports only implicit (automatic)
  caching (as of 2026-10-15). Cache writes are not always free. From 2027-01-12, Gemini 4
  writes cost 1.25x input, the same as Anthropic's 5-minute writes, while reads stay at
  0.05x. You can opt out per request with `cache_control={"mode": "off"}`.
- **Cache lifetime matters for idle sessions:** once a cache expires, the next request
  pays full input price for the whole context. Claude Code (2.1.299, 2026-10-14) compacts
  conversations over 200K tokens after about 54 idle minutes, just before the one-hour
  cache expires, trading one compaction for a full uncached re-read; since 2.1.314
  (2026-10-30) this also happens in VS Code and the Desktop Code tab. Since 2.1.300 it
  reports 5-minute and 1-hour cache writes separately in OpenTelemetry, which helps
  check whether caching is working.
- **Longer cache lifetimes cost more to write:** Claude offers 5-minute and 1-hour
  caches. Since 2026-10-20 OpenAI's Responses API offers a 12-hour cache
  (`prompt_cache_options.ttl: "12h"`, GPT-5.6 and later). A 12-hour write costs 2.5x
  input, compared with 1.25x for the 30-minute default, and reads cost the same (0.1x, or
  0.05x on GPT-6.1 Sol). It pays off once a prefix is reused about twice across a long
  gap, such as a daily job or an agent idle overnight.
- **Server-side conversation state is about latency, not price:** Claude message threads
  (beta, 2026-11-02) let long agent loops send only new messages each turn, but prices
  and rate limits do not change, and caching still needs `cache_control`. A thread
  expires 5 minutes after its last request, close to the default 5-minute cache.
- **Routed deprecations change your price:** Google routes deprecated Gemini models to
  newer ones and bills the new model's rates (2.5 Pro to 3.8 Flash and 2.5 Flash to 3.5
  Flash-Lite from 2026-12-01). The pinned model name stays the same, but the bill and
  behaviour change.
- **Classification-only endpoints:** for routing and yes/no checks, a decisions API
  charges only for input and returns probabilities instead of generated text.
  - OpenAI's Decisions API (`gpt-6-luna`, the only model): $0.10 per 1M uncached input
    tokens, no output charge; cache reads and writes are billed at `gpt-6-luna`'s normal
    caching rates (cache read $0.01), and long-context and regional premiums apply. Up
    to 400 questions per request (GA guide, checked 2026-11-12).
  - Google's Decisions API (`gemini-decision-1`, 2026-11-11, and `gemini-decision-2`,
    2026-12-15, at the same price
    ([source](../../sources/2026/12/2026-12-16-gemini-decision-2.md))): $0.10 per 1M input tokens,
    no output or thinking charges; the shared input is billed once per request and each
    question adds only its own tokens. Up to 1,000 questions, and it also accepts audio,
    video, and PDFs. Google claims it is about 5x cheaper than 3.5 Flash-Lite for the
    same checks (vendor figure).
  - Ollama's d3 models (2B–27B, 2026-10-23) do the same job locally at no per-token cost.
- **Watch the cache state:** the Ribbon plugin for Claude Code shows whether the prompt
  cache is warm or cold and estimates the cost of the next message, so you can send
  follow-ups before the cache expires.
- **Paying for speed:** the same model can be bought at higher speed for a higher price.
  Claude Opus 5.5 fast mode costs 2x (generally available since 2026-10-15), as does
  Fable 5.2 fast mode ($16 / $80, since 2026-11-09); fast mode on
  Opus 4.8 is deprecated and stops working on 2026-11-30. OpenAI's
  Fast tier costs 2x, and its `ultrafast` tier on GPT-6 Astra and GPT-6.1 Sol costs 6x
  Standard (checked 2026-10-21). Sources disagree on Ultrafast access: the current guide
  says it is open to all API users, while an older API reference page and the Fast mode
  FAQ still call it access-controlled with an `OpenAI-Service-Tier` header. Use these
  tiers only where latency matters to users. Falling back from Claude fast mode to
  standard speed misses the prompt cache, because the two speeds do not share cached
  prefixes.
- **Subscription-included API credits:** Claude Max and Team plans include monthly
  Claude API credits ($100 to $500, as of 2026-10-20). They expire each billing cycle and
  do not cover Claude Code, so they suit small Agent SDK or Managed Agents workloads.
  Give each project its own workspace with a spend limit, because all keys share the
  balance. Since 2026-10-29 OpenAI does the same for its $100, $200, and $500 ChatGPT
  plans (equal, expiring credits applied to one API organization; reported by Simon
  Willison because the help article returned 403).
- **Attribute spend:** Anthropic's Usage and Cost Analytics API (beta, 2026-10-29)
  breaks cost and tokens down by model, workspace, API key, actor, and service tier, in
  1-minute, 1-hour, or 1-day buckets
  (`anthropic-beta: analytics-usage-cost-2026-08-24`, Admin API credentials). Use it to
  find which key or agent is spending; it replaces the legacy Usage and Cost API, which
  is still supported. For Claude Code through the Claude apps gateway, 2.1.317
  (2026-11-03) adds a cost report (`GET /v1/organizations/analytics/cost`, by
  developer, day, or IdP group), and 2.1.316 added pooled group budgets.
- **Agent tools are billed as tokens:** Gemini Computer Use has no separate fee; it is
  billed as regular input and output tokens (pricing page, checked 2026-11-03).
- **Multi-model routing in the tool:** GitHub Copilot Fusion (GA 2026-10-28) routes each
  coding prompt as a single model, a cascade (cheap draft, escalate if needed), or a
  critique loop, and bills each model at its normal rate (30% off on paid plans for a
  limited time). GitHub claims Fusion Max nearly matches Claude Code with Opus 5.5 Max
  on a coding-agent index at about half the API cost and half the tokens (vendor
  figures, not independently checked; see [coding agents](../tooling/coding-agents.md)).

## Reference prices

Per 1M tokens, input / cached input (cache read) / output, standard paid tier. Checked
on the date shown; prices change often, so recheck before relying on them.

| Model | Price | Notes | Checked |
|---|---|---|---|
| Claude Fable 5.2 | $8 / $0.20 / $40 | Fast mode $16 / $80. Fable 5.1 (still Active) stays $10 / $0.25 / $50 | 2026-11-10 |
| Claude Opus 5.6 | $4 / $0.20 / $20 | Same as Opus 5.5; Batch 50%; fast mode $8 / $40 on Google Cloud only at launch | 2026-12-22 |
| Claude Sonnet 5.6 | $2 / $0.10 / $10 | Same as Sonnet 5.5, but Anthropic says about 10% more per task at default effort in Claude Code (more tool calls); cheaper than 5.5 at `low` | 2026-12-22 |
| Claude Opus 5.5 | $4 / $0.20 / $20 | Fast mode $8 / $40 (GA since 2026-10-15) | 2026-10-20 |
| Claude Sonnet 5.5 | $2 / $0.10 / $10 | Cache reads cut from $0.20, around 2026-10-07 per Simon Willison (the docs give no date) | 2026-10-08 |
| Claude Haiku 5.5 | $0.10 / $0.01 / $0.50 | Prompts ≤100K; 5x above. Batch halves both tiers | 2026-10-08 |
| GPT-6.3 Astra | $8 / $0.40 / $40 | Same as 6.2 Astra; cache writes $10 (30 min) or $20 (12 h); above 272K $16 / $0.80 / $60; Batch 50%, Fast 2x, no Ultrafast | 2026-12-14 |
| GPT-6.2 Astra | $8 / $0.40 / $40 | Cache writes $10 (30 min) or $20 (12 h). Fast 2x; Ultrafast 3x until 2027-02-28, then 6x; Batch 50%; background windows 30–40% off | 2026-11-18 |
| GPT-6.2 Sol | $2 / $0.10 / $10 | Same price as 6.1 Sol; cache writes $2.50 (30 min); background windows 30–40% off | 2026-11-18 |
| GPT-6 Astra | $10 / $1.00 / $50 | Above 272K input: input 2x, output 1.5x (all GPT-6). Fast $20 / $2 / $100; Ultrafast $60 / $6 / $300; Batch and Flex $5 / $0.50 / $25 | 2026-10-21 |
| GPT-6.1 Sol | $2 / $0.10 / $10 | Fast $4 / $0.20 / $20; Ultrafast $12 / $0.60 / $60; Batch and Flex $1 / $0.05 / $5 | 2026-10-21 |
| Kimi K3.1 Pro (Moonshot) | $2 / $0.20 / $10 | Input and output match Simon Willison's post. Cache hit $0.20 and cache write $2 come from Moonshot's docs index (<https://platform.kimi.ai/llms.txt>, read 2026-12-15) through an automated summary, not a rendered table, so treat them as provisional; the pricing page says K3 cache writes are billed by TTL (5 min / 1 h) but no split was found. This corrects the post's "cached input costs the same". Flat across the 1M context; batch 60% of standard; `-highspeed` is $4 / $0.20 / $20 with $4 cache writes | 2026-12-15 |
| GPT-6 Luna | $0.10 / $0.01 / $0.50 | Decisions API: $0.10 uncached input, normal cache rates, no output charge | 2026-11-12 |
| Gemini Decision 1 | $0.10 / not listed / none | Decisions API only; input billed once per request | 2026-11-12 |
| Gemini Decision 2 | $0.10 / not listed / none | Decisions API only (`v1beta`) | 2026-12-15 |
| Gemini 4 Argon | $4 / $0.20 / $20 | $2 / $0.10 / $10 until 2026-11-30 (now the same as Opus 5.5; base rate from the 2026-12-11 changelog). Cached price applies to implicit cache hits only. 1M shared input-output limit. Gemini 4 cache writes cost 1.25x input from 2027-01-12 | 2026-12-14 |
| Gemini 4 Hydrogen | $1.50 / $0.075 / $7.50 | Flat across the 1M context; free tier too. Cheapest Gemini 4 model; replaces 3.8 Flash for most work | 2026-11-13 |
| Gemini 4 Neon | $3 / $0.15 / $15 | Paid tier only; implicit caching only (no explicit caching); `high` thinking by default, so output costs more than the price suggests | 2026-11-19 |
| Gemini 3.1 Pro Preview | $2.00 / $0.20 / $12.00 | Above 200K: $4.00 / $0.40 / $18.00 | 2026-10-07 |
| Gemini 2.5 Pro | $1.25 / $0.125 / $10.00 | Above 200K: $2.50 / $0.25 / $15.00. Deprecated 2026-11-02; from 2026-12-01 routed to and billed as 3.8 Flash | 2026-10-07 |
| Gemini 3.8 Flash | $0.75 / $0.075 / $3.75 | Doubles to $1.50 / $0.15 / $7.50 on 2027-01-01; cache storage $0.50 per 1M per hour (rising to $1.00) | 2026-10-06 |
| Gemini 3.6 Flash | $0.75 / $0.075 / $3.75 | Same as 3.8 Flash, including the doubling on 2027-01-01 | 2026-10-26 |
| Gemini 3.5 Flash | $1.50 / $0.15 / $9.00 | Deprecated and routed to 3.6 Flash; no longer on the pricing page on 2026-11-03 | 2026-10-07 |
| Gemini 3.5 Flash-Lite | $0.30 / $0.03 / $2.50 | One price for all input types; no change scheduled. Plus cache storage | 2026-10-26 |
| Gemini 3.1 Flash-Lite | $0.25 / $0.025 / $1.50 | Audio input $0.50 | 2026-10-26 |
| Gemini 2.5 Flash | $0.30 / $0.03 / $2.50 | Audio input costs more. Deprecated 2026-11-02; from 2026-12-01 routed to and billed as 3.5 Flash-Lite | 2026-10-07 |
| Gemini 2.5 Flash-Lite | $0.10 / $0.01 / $0.40 | Audio input costs more | 2026-10-07 |
| DeepSeek `deepseek-flash` (V4.1-Flash) | $0.30 / $0.006 / $1.20 | Peak rate; off-peak is half | 2026-10-05 |
| DeepSeek `deepseek-v4-pro` | $1.32 / $0.044 / $3.96 | Peak rate; off-peak is half | 2026-10-05 |

DeepSeek peak hours are 01:00–04:00 and 06:00–10:00 UTC on weekdays. Haiku 4.5, now
legacy, costs $1 / $5.

## Current state

- **2026-12-23:** Claude's [Resumable Messages beta](../../sources/2026/12/2026-12-23-claude-resumable-messages-beta.md)
  avoids paying twice for long outputs cut off at `max_tokens` or a timeout. The same
  notes warn that Enterprise cost reports now include in-month costs and `null` fields
  from 2026-11-01: re-request November and December 2026 and replace saved rows (these
  are not new charges).
- **2026-12-22:** [Claude Opus 5.6 and Sonnet 5.6](../../sources/2026/12/2026-12-22-claude-opus-sonnet-5-6.md)
  (2026-12-21) keep 5.5 prices, but per-task cost can move: default effort is `medium`,
  and Anthropic puts Sonnet 5.6 at about 10% more than 5.5 at default effort in Claude
  Code. Re-measure cost per task rather than per token when switching. Eligible paid
  Claude plans get up to 2x usage until 2027-01-03.
- **2026-12-17:** Outside tests of Claude Code's experimental
  [Code Mode](../../sources/2026/12/2026-12-17-claude-code-mode-token-test.md) (November
  2026, v2.1.323) found about 35–37% fewer raw input tokens but only about 17% lower
  cost once cache reads are priced in, because most of the saving is the smaller tool
  list that would have been cached anyway. Runs were often slower. Treat larger claims
  (up to 71%) as single anecdotes.
- **2026-12-16:** [Gemini Decision 2](../../sources/2026/12/2026-12-16-gemini-decision-2.md)
  (2026-12-15) keeps decision-model pricing at $0.10 per 1M input with no output charge,
  the same as Decision 1 and OpenAI's Decisions API.
- **2026-12-14:** [Gemini 4 caching changes](../../sources/2026/12/2026-12-14-gemini-4-cache-write-pricing.md)
  (in effect 2027-01-12). Cache writes cost 1.25x input on Gemini 4, reads stay at
  0.05x, and a minimum 5-minute TTL is added. Prompts that are written once and rarely
  reused will cost more, so turn caching off for them. [GPT-6.3 Astra](../../sources/2026/12/2026-12-14-gpt-6-3-astra.md)
  keeps GPT-6.2 Astra's prices.
- **2026-12-10:** New plugin
  [cockpit](../../sources/2026/12/2026-12-10-cockpit-claude-code-plugin.md) shows how long
  Claude Code's prompt cache has left, and its optional Keep warm switch pings idle
  sessions over 20k tokens to renew the cache (billed as cache reads, cheaper than a new
  cache write). Moonshot's docs show Kimi K3.1 Pro batch inference at 60% of the standard
  price and K2-series models retiring by the end of December 2026.
- **2026-11-19:** Since Carbon and Argon rose to $4 / $20 on 2026-12-01, Gemini 4 Neon
  ($3 / $15) is the cheaper of the two tiers. The Gemini API can now slice documents,
  spreadsheets, video, and audio (page ranges, tabs, cell ranges, time intervals) so you
  pay only for the part you send.
- **2026-11-18:** OpenAI's background completion windows (Responses API, beta) cut token
  rates by 30% for a 2-hour window or 40% for 8 hours, a middle option between real-time
  and Batch (50%). Anthropic's linked billing (beta, 2026-11-17) lets an app's customers
  pay for their own Claude usage from their own organization, with their own spend cap
  (see [Claude](../models/claude.md)). Both are betas and may change.
- **2026-11-13:** Google reports that pairing Gemini 4 Carbon with Hydrogen workers used
  about 24% less quota than Carbon alone (vendor figure). Anthropic likewise says Fable
  5.2 at `high` effort matches Opus 5.5's best FrontierCode score for about half the
  cost per task (2026-11-09, vendor figure); worth testing before defaulting to Opus.
- **Coming dates:** Gemini 3.8 Flash and 3.6 Flash prices double on 2027-01-01 (see
  [Gemini](../models/gemini.md)); Gemini 4 cache writes cost 1.25x input from
  2027-01-12. GitHub Copilot Fusion's 30% discount has no end date yet. Already in
  effect: Opus 4.8 fast mode stopped on 2026-11-30 (use Opus 5.5 fast mode), Gemini 4
  Carbon and Argon cost $4 / $20 since 2026-12-01, and Gemini 2.5 Pro and 2.5 Flash are
  routed to and billed as newer models since 2026-12-01 (see the table).

## Open questions

- OpenAI Decisions API GA pricing: answered 2026-11-12 from the GA guide ($0.10 per 1M
  uncached input, cache hits at `gpt-6-luna`'s caching rates, cache writes charged, no
  output charge). The guide does not give a separate cached rate, so the $0.01 figure is
  taken from `gpt-6-luna`'s standard cache-read price.
- Kimi K3.1 Pro: what are the cache-hit and cache-write prices, and does $2 / $10 match
  Moonshot's own table? Partly answered (2026-12-15): Moonshot's docs index
  (<https://platform.kimi.ai/llms.txt>) gives $2 input, $0.20 cache hit, $2 cache write,
  and $10 output, so $2 / $10 matches. These figures came through an automated summary
  because the pricing table (platform.kimi.ai/docs/pricing/chat) still renders only
  with JavaScript. Still open: a verbatim reading of the table, and the separate 5-minute
  and 1-hour cache-write prices the page says exist.
- OpenAI Ultrafast prices: answered 2026-10-21 (6x Standard). Still unknown: how much
  faster it is. OpenAI gives no tokens-per-second figure.

## Sources

- [Claude Platform release notes: Resumable Messages beta, usage report nulls, Claude Tag API (2026-12-22)](../../sources/2026/12/2026-12-23-claude-resumable-messages-beta.md)
- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](../../sources/2026/12/2026-12-22-claude-opus-sonnet-5-6.md)
- [Claude Code's Code Mode: does it actually save tokens?](../../sources/2026/12/2026-12-17-claude-code-mode-token-test.md)
- [Gemini Decision 2: a frontier decision model](../../sources/2026/12/2026-12-16-gemini-decision-2.md)
- [Gemini API changelog: Gemini 4 prompt caching price changes from 2027-01-12](../../sources/2026/12/2026-12-14-gemini-4-cache-write-pricing.md)
- [Introducing GPT-6.3 Astra](../../sources/2026/12/2026-12-14-gpt-6-3-astra.md)
- [Prompt caching docs](../../sources/2026/10/2026-10-04-claude-prompt-caching-docs.md)
- [Claude models overview](../../sources/2026/10/2026-10-04-claude-models-overview.md)
- [DeepSeek API: models and pricing](../../sources/2026/10/2026-10-05-deepseek-api-pricing.md)
- [OpenAI API models and pricing: GPT-6 family](../../sources/2026/10/2026-10-06-openai-gpt-6-models-and-pricing.md)
- [Gemini 3.8 Flash model page and pricing](../../sources/2026/10/2026-10-06-gemini-3-8-flash-model-page.md)
- [Gemini Developer API pricing](../../sources/2026/10/2026-10-07-gemini-api-pricing.md)
- [OpenAI Decisions API guide](../../sources/2026/10/2026-10-07-openai-decisions-api.md)
- [Claude Haiku 5.5](../../sources/2026/10/2026-10-08-claude-haiku-5-5.md)
- [Claude API pricing](../../sources/2026/10/2026-10-08-claude-api-pricing-docs.md)
- [OpenAI Ultrafast mode guide](../../sources/2026/10/2026-10-09-openai-ultrafast-mode.md)
- [Gemini 4 Argon: Built to solve your hardest problems](../../sources/2026/10/2026-10-14-gemini-4-argon-public-launch.md)
- [Gemini 4 Argon model page](../../sources/2026/10/2026-10-15-gemini-4-argon-model-page.md)
- [Claude Code releases 2.1.299 and 2.1.300](../../sources/2026/10/2026-10-15-claude-code-2-1-299-300.md)
- [Fast mode (Claude API docs)](../../sources/2026/10/2026-10-20-claude-opus-5-5-fast-mode-ga.md)
- [API credits for Max and Team plans](../../sources/2026/10/2026-10-20-claude-api-credits-max-team.md)
- [OpenAI Decisions API generally available](../../sources/2026/10/2026-10-23-openai-decisions-api-ga.md)
- [Ribbon](../../sources/2026/10/2026-10-23-ribbon-claude-code-usage-band.md)
- [Prompt caching: 12-hour lifetime (OpenAI API docs)](../../sources/2026/10/2026-10-21-openai-12-hour-prompt-caching.md)
- [Kimi K3.1 Pro](../../sources/2026/10/2026-10-26-kimi-k3-1-pro.md)
- [Kimi K3.1 Pro quickstart and K3 pricing page](../../sources/2026/12/2026-12-10-kimi-k3-1-pro-quickstart-pricing.md)
- [cockpit: prompt-cache and agent-run view for Claude Code](../../sources/2026/12/2026-12-10-cockpit-claude-code-plugin.md)
- [GitHub Copilot Fusion GA](../../sources/2026/10/2026-10-29-github-copilot-fusion-ga.md)
- [Usage and Cost Analytics API](../../sources/2026/10/2026-10-30-claude-usage-cost-analytics-api.md)
- [OpenAI API credits for ChatGPT plans](../../sources/2026/10/2026-10-30-openai-api-credits-chatgpt-plans.md)
- [Claude platform release notes: fast mode deprecated on Opus 4.8](../../sources/2026/11/2026-11-02-opus-4-8-fast-mode-deprecated.md)
- [Claude Code release 2.1.316](../../sources/2026/11/2026-11-02-claude-code-2-1-316.md)
- [Claude Code release 2.1.317](../../sources/2026/11/2026-11-03-claude-code-2-1-317.md)
- [Claude API message threads (beta)](../../sources/2026/11/2026-11-03-claude-message-threads-beta.md)
- [Gemini API changelog: Gemini 2.5 Pro and 2.5 Flash deprecated](../../sources/2026/11/2026-11-03-gemini-2-5-pro-flash-deprecation.md)
- [Introducing Claude Fable 5.2 and Claude Mythos 5.2](../../sources/2026/11/2026-11-10-claude-fable-mythos-5-2.md)
- [Gemini Decisions API](../../sources/2026/11/2026-11-12-gemini-decisions-api.md)
- [Introducing Gemini 4 Hydrogen](../../sources/2026/11/2026-11-13-gemini-4-hydrogen.md)
- [GPT-6.2 Astra and Sol, background completion windows](../../sources/2026/11/2026-11-18-gpt-6-2-astra-sol.md)
- [Claude API linked billing (beta)](../../sources/2026/11/2026-11-18-claude-linked-billing-beta.md)
- [Gemini 4 Neon](../../sources/2026/11/2026-11-19-gemini-4-neon.md)
