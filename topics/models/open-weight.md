---
title: "Open-weight models"
tags: [open-source, llm, deployment, fine-tuning]
related: [fundamentals/training-and-fine-tuning, practices/cost-and-caching]
last_reviewed: 2027-01-01
---

## Overview

Open-weight models publish their trained weights, so anyone can download, run,
fine-tune, and self-host them. "Open-weight" is more accurate than "open-source": training
data and code are usually not released, and licences range from fully permissive
(Apache 2.0, MIT) to custom licences with usage limits.

## Key concepts

- **Main families:** Qwen (Alibaba), DeepSeek, Llama (Meta), Mistral, Gemma (Google),
  and others such as Kimi, GLM, and OpenAI's gpt-oss.
- **Mixture of experts:** most large open models are MoE, quoted as total and active
  parameters (for example "675B total, 41B active").
- **Licences:** check commercial-use terms, user limits, and attribution rules per model.
- **Running locally:** tools such as Ollama, llama.cpp, and LM Studio run quantised
  models on laptops and desktops; vLLM and SGLang serve them on GPUs.
- **Hosted inference:** many providers serve open models over an API.

## How to use it

- Choose open weights for data control, offline use, fine-tuning, or lowest cost at scale.
- Expect frontier closed models to remain ahead on the hardest agentic tasks; test on
  your own workload.
- Quantised 4-bit versions trade a little quality for large memory savings.
- For a local coding agent, Ollama's `ollama run -x <model>`
  ([0.40.26-rc1](../../sources/2026/12/2026-12-24-ollama-native-agent-runtime.md),
  pre-release) reads, edits, and runs code with local or cloud models. Its auto-mode
  reviewer runs on the same local model only if that model has at least 128K context
  allocated, so small-context setups need a separate `--review-model` (see
  [coding agents](../tooling/coding-agents.md)).
- For serving, check runtime requirements before upgrading: vLLM 0.35.0 (2026-12-08)
  moved its default images to CUDA 13.2.1, ROCm 10.1, and Python 3.14. It added Kimi
  K3.1 Pro, Tencent HY4 and HY4 Flash, Thinking Machines Inkling 2 Small (594B total,
  17B active, 1M context) and Mini, NVIDIA Nemotron Labs Diffusion 3B/8B, and Liquid AI
  LFM3-Omni (licences not checked here).
  [vLLM 0.36.0](../../sources/2026/12/2026-12-28-vllm-v0-36.md) (2026-12-25) adds Qwen4
  MoE, Amazon Ergo, and Molmo3, FP8 and NVFP4 KV-cache options, and an Anthropic-style
  `/v1/messages` endpoint, so tools written for the Claude API can call a local vLLM
  server directly. Check its breaking changes (`ChatTemplateConfig`) first. Google's LiteRT has desktop accelerators for
  Gemma 4 (TensorRT RTX, Apple Core AI, OpenVINO) since 2026-12-17.

## Main families

As of 2026-10-22, with later rows added as models arrive (last on 2026-12-29), checked
against official model cards and announcements:

| Model | Released | Parameters (total / active) | Context | Licence |
|---|---|---|---|---|
| DeepSeek-V4.1-Flash-1017 | 2026-10-17 | 763B per Hugging Face; active not stated | 1M | MIT |
| DeepSeek-V4.1-Flash | 2026-09-10 | 552B / 8B prefill, 16B decode (encoder-decoder MoE) | 1M | MIT |
| DeepSeek-V4-Pro | 2026-04-24 | 1.6T / 49B (MoE) | 1M | MIT |
| DeepSeek-V4-Flash | 2026-04-24 | 284B / 13B (MoE) | 1M | MIT |
| Qwen3.8-Flash-Next | 2026-08 | 125B / 6B (MoE), plus 51B n-gram embeddings | 262K native, 1M with RoPE scaling | Qwen Community 1.0 (MIT-style; separate licence for MaaS or coding/office-assistant businesses, UI attribution above 100M MAU or $20M/month) |
| GLM-5.3 (Z.ai) | 2026-08-14 (weights ~2026-08-29) | 753B; active not stated (MoE) | not stated (benchmarks up to 1M) | GLM-5.3 License (MIT-style; security review for MaaS providers over $10B revenue) |
| Qwen3.5-397B-A17B | 2026-02-16 | 397B / 17B (MoE) | 262K native, ~1M with YaRN | Apache 2.0 |
| Inkling 2 Mini (Thinking Machines) | 2026-11-20 | 26.4B / 3.4B (looped MoE; ~5.4B effective with three passes); text and image in | 1M (model card) | Apache 2.0 plus a Model Acceptable Use Policy |
| Flint (Recursive, coding agents) | 2026-10-21 (on Ollama) | 39.8B / ~2.5B (MoE), per model card | 262K | Apache 2.0 |
| Gemma 4 (E2B to 31B) | 2026-04-03 | 2.3B effective to 31B dense; 26B A4B MoE | 128K–256K | Apache 2.0 |
| Kimi K3.1 Pro (Moonshot) | 2026-10-23 (API); weights ~2026-11-02 | 2.8T / 104B (MoE, MXFP4) | 1M | Kimi K3.1-Pro License (MIT-style; agreement for MaaS over $20M/yr, attribution above 100M MAU) |
| Mistral 5 Flash / Nano | 2026-12-17 (preview; weights public as `NemoChonk-*-Preview`) | 422.1B / 24.1B and 95.2B / 6.7B (multimodal MoE) | 1M | Mistral 5 Ecosystem Open-Weight (modified MIT; agreement needed for MaaS or revenue over $1B) |
| Ling-3.3-flash (Ant Group) | ~2026-12-25 | 560B / 25B (hybrid linear MoE); text, image, video in | 1M | MIT |
| Qwen4-35B-A3B | 2026-12-04 | 35B / 3B (MoE), plus 20B n-gram embeddings and 2B MTP; image and video in | 1M native | Apache 2.0 |
| Mistral Large 4 | 2026-10-06 (API preview); weights public by 2026-11-01 | ~1T / 49B (52B with embeddings; multimodal MoE) | 1M | Mistral Ecosystem Open-Weight License (modified MIT; MaaS needs a commercial licence) |
| Mistral Large 3 | 2025-12-02 | ~675B / 41B (MoE) | 256K | Apache 2.0 |
| gpt-oss-120b / gpt-oss-20b (OpenAI) | 2025-08 | 117B / 5.1B; 21B / 3.6B (MoE, MXFP4) | 131,072 (128K, via YaRN) | Apache 2.0 |
| Llama 4 Scout / Maverick | 2025-04-05 | 109B / 17B; 400B / 17B (MoE) | Scout 10M | Llama 4 licence (custom) |

DeepSeek-V4-Pro is the largest open-weight model in the library. The newer, smaller
V4.1-Flash beats it on DeepSeek's own benchmarks, and since 2026-09-14 DeepSeek's API
routes `deepseek-v4-pro` requests to V4.1-Flash. DeepSeek's own news pages give the V4
timeline: V4-Pro and V4-Flash preview with open weights on 2026-04-24, V4-Pro general
availability on 2026-08-13, V4-Flash-Vision-Exp on 2026-08-21, and V4.1-Flash on
2026-09-10, and the V4.1-Flash-1017 update (more RL for agentic coding) on 2026-10-17.
(A news report gave 2026-07-31 for V4-Flash; DeepSeek's date is used here.) The 1017
release scored 42.3 on Terminal-Bench 4.0 against 31.2 for V4.1-Flash (DeepSeek's
figures), and came with Search and Fetch APIs at $0.75 per 1,000 calls. The 1017
Hugging Face page lists 763B parameters against the 552B DeepSeek gave for V4.1-Flash,
although DeepSeek calls 1017 a minor update; the gap is unexplained (see Open questions).

OpenAI's gpt-oss models (August 2025) are reasoning models with three effort levels,
built-in browsing and Python tools, and a required "harmony" response format. Their MoE
weights ship already quantised to MXFP4, so the 120B model fits one 80 GB GPU and the 20B
model runs in 16 GB. Both support 131,072 tokens of context: the
[model card](../../sources/2026/10/2026-10-19-gpt-oss-model-card.md) (section 2.2)
says rotary embeddings are extended to that length with YaRN; it gives one figure for
both models (checked 2026-12-23 in the arXiv HTML version).
Qwen3.8-Flash-Next previews the Qwen4 architecture. Licences are moving in opposite
directions: Gemma 4 moved from Google's custom terms to Apache 2.0, while Qwen moved from
Apache 2.0 (Qwen3.5) to a custom community licence for Qwen3.8-Flash-Next. Qwen3.5 uses
linear attention in most layers, and Qwen3.8-Flash-Next adds sparse attention to that
(see [transformers](../fundamentals/transformers.md)).

Recursive's Flint (2026-10-21) is a small MoE built for coding agents. Its model card
gives 39.8B total and about 2.5B active parameters (2.2B without the output head), 256
experts with 6 active, mixed sliding-window and full attention, 262K context, training
from scratch, a June 2026 cutoff, and Apache 2.0. Full precision needs one B300 or H200
per replica (SGLang); for local use, `ollama run flint` (about 23 GB) works on macOS
since Ollama 0.40.8 and on Linux and Windows since 0.40.9, and `ollama launch` connects
it to Claude Code and OpenCode. Recursive reports SWE-bench Verified 74.2%,
Terminal-Bench 2.1 54.9%, and an unusually high 89.7% on SWE-bench Pro v2 (average
pass@1 over at least 5 runs, with mini-swe-agent and Terminus 2; publisher figures only).
Ollama 0.40.9 also added d3 decision models (2B, 4B, 9B, 27B, from vLLM Semantic Router)
for local classification and yes/no scoring.

Z.ai's GLM line (added 2026-10-28 from the GLM-5.3 model card) moves fast: GLM-5
(2026-02), 5.1 (2026-04), 5.2 (2026-06, MIT per secondary reports), and 5.3 (announced
2026-08-14). GLM-5.3 shares GLM-5.2's 753B base, with gains from post-training only, and
targets long-horizon coding: Z.ai reports Terminal-Bench 2.1 88.2 and DeepSWE 66.9
(publisher figures). Its licence is MIT-like for everyone except model-as-a-service
operators with over US$10 billion in revenue, who need a Z.ai security review. It runs on
vLLM, SGLang, KTransformers, and Unsloth, with `reasoning_effort` set to `low`, `high`,
or `max`.

GLM-5.4 (2026-11-23) is Z.ai's first looped transformer: it runs 28 layers of the GLM-5
base twice "without increasing parameter count" (see
[transformers](../fundamentals/transformers.md)). Z.ai calls it "750B scale", and
GLM-5 to 5.3 are listed on Hugging Face at about 753–754B total, so 750B is most likely
the total count; Mistral's "750B Active Parameters" looks like a wording error. It has
1M context and 128K output. It has no open weights so far: Z.ai offers it through its
Coding Plan, and since 2026-12-02 Mistral serves it on Mistral Cloud as `zai-glm-5-4` (EU
endpoints, zero data retention) at GLM-5.3 prices ($1.40 input, $0.14 cached, $4.40
output per 1M tokens). GLM-5.3 remains the newest open GLM model.

Thinking Machines' Inkling 2 Mini (2026-11-20) shows that looped open models now fit on
one machine: 26.4B total and 3.4B active parameters (about 5.4B effective over three
passes), text and image input, 1M context, and Apache 2.0 weights on Hugging Face with
an acceptable use policy attached. `ollama run inkling-2-mini` runs it locally (Ollama
0.40.17, Apple silicon only at first).

Mistral Large 4 entered API preview on 2026-10-06 (`mistral-large-4-0`, $1.36 / $4.18
per 1M tokens; Mistral reports 93% on Cybench). Its weights were still private on
2026-10-29 but public on Hugging Face by 2026-11-01, keeping the "end of October"
promise. The model card gives about 1T total and 49B active parameters, native
multimodality, and 1M context. The licence changed: Large 3 was Apache 2.0, while Large
4 uses the Mistral Ecosystem Open-Weight License, a modified MIT licence that requires a
separate commercial licence for model-as-a-service use. Like GLM-5.3, it is open for
almost everyone except competing API hosts.

Moonshot's Kimi K3.1 Pro (2026-10-23, `kimi-k3.1-pro`, plus a 2–3× faster `-highspeed`
variant at twice the price) has 1M context and is on Moonshot's API, apps, and Kimi
Code. On Moonshot's figures it scores 65.7% on Terminal-Bench 4.0 (Opus 5.5: 66.4%), and
Artificial Analysis ranks it second behind Opus 5.5 (both reported by Simon Willison, as
is the $2 / $10 price). The weights are on Hugging Face (around 2026-11-02, so the
promise to release them by 2026-11-04 was kept). The model has 2.8T total and 104B
active parameters across 896 experts (16 routed plus 2 shared per token), hybrid KDA and
Gated DSA attention, a vision encoder, and MXFP4 weights from quantization-aware
training. The earlier `moonshotai/Kimi-K3` repo holds the original K3 release (same
2.8T / 104B size, KDA and Attention Residuals, 1M context) under a separate "Kimi K3
License"; K3.1 Pro is marked as its newer version. On Moonshot's API, K3-series pricing
is flat across the 1M context and batch costs 60% of standard; K2-series models retire
by the end of December 2026. The custom licence is MIT-style, but API hosts with more than $20M a year in
revenue need a separate agreement, and products above 100M monthly users must credit
Kimi in the UI. The recommended engines are vLLM, SGLang, and TokenSpeed.

Ollama 0.40.12 (2026-10-27) added Liquid AI's LFM3 small models: a 1.7B text model with
256K context, plus vision, audio (18 languages), and omni variants, and d1 2B decision
models built on LFM3. LFM3 ran only on Apple hardware at first; since Ollama 0.40.13
(2026-10-29) it also runs on Linux and Windows (`ollama run lfm3`). LFM3 uses the LFM
Open License v1.0: free to use, modify, and redistribute, but commercial use is licensed
only for entities under $10M annual revenue (corporate group included), so larger
companies need a separate agreement.

Small open models are also adapted for private, on-device use: Google DeepMind and
Singapore's government built a scam detector on a fine-tuned lightweight Gemma
(2026-10-14), though the fine-tuned model is not being released.

Open weights are also spreading to non-language foundation models. Mistral's Timestral
(2026-10-15) is its first family of time-series forecasting models: four sizes (5M, 28M,
123M, 209M) on Hugging Face under a Modified MIT licence, with 32K-step context and
21-quantile probabilistic forecasts, running zero-shot on a CPU. Mistral says the 209M
model leads pre-trained zero-shot models on GIFT-Eval, TIME, and fev-bench, ahead of
Chronos-2 and TimesFM-3 (vendor claims). Google's EmbeddingGemma 2 (2026-10-06, 740M
parameters, Apache 2.0) is an open multimodal embedding model small enough for phones;
see [embeddings](../fundamentals/embeddings.md). Mistral Multimodal Embed (2026-11-30)
is a 1.24B image, video, and text embedding model with Apache 2.0 weights on Hugging
Face. Mistral's Voxtral 3 speech family
(2026-10-20) covers voice agents: Small and Mini (4B) batch transcription, a realtime
model under 500 ms, a TTS model, and a Voice Agent SDK on LiveKit, from $0.0035 per
minute for transcription and $13 per 1M characters for TTS. Mistral reports about 4.1%
WER on FLEURS for Small, against about 16% for Whisper large-v3 (vendor figures). It
offers self-hosting, but unlike Voxtral 1 (Apache 2.0) its announcement names no licence
and does not say whether the weights are downloadable. On 2026-10-27 the mistralai
organisation on Hugging Face had no Voxtral 3 model. Its newest Voxtral checkpoints were
Voxtral-Mini-4B-Realtime-2602 (Apache 2.0), Voxtral-4B-TTS-2603, and a
Voxtral-Mini-4B-Realtime-Arabic model updated in mid-October. So for now Voxtral 3 is
API-only or available on request, and "self-hosting" probably means a deployment
arranged with Mistral. Ollama 0.40.9 added Phonon speech
models on Apple Silicon.

Amazon entered open weights with Ergo (2026-12-01,
[model card](../../sources/2026/12/2026-12-11-amazon-ergo-model-card.md)), a 1.1T MoE
model with 55B active parameters, 1M context, text only, and always-on reasoning, aimed at
agentic coding. The Amazon Ergo Open-Weights License is free and allows commercial
use, fine-tuning, and redistribution under an acceptable use policy. Weights come in
MXFP4 (626 GB), MXFP8, and BF16 (2.22 TB) and run on vLLM, SGLang, or Docker Model
Runner. On Bedrock it costs $1 / $3 per 1M tokens ($0.03 cached input). Amazon calls it
the strongest US open-weight coding model, but its own card shows Kimi K3.1 Pro ahead on
DeepSWE (77.9 vs 74.2) and Terminal-Bench 4.0 (63.3 vs 46.2).

Ant Group's [Ling-3.3-flash](../../sources/2026/12/2026-12-29-ling-3-3-flash-model-card.md)
(around 2026-12-25) is a native multimodal hybrid-linear MoE (560B total, 25B active,
512 experts, 7:1 KDA to CSA attention) with 1M context under plain MIT. Ant reports a
jump on the Artificial Analysis Intelligence Index from 30 to 41 over Ling-3.2-flash
(publisher figure). It needs 8 H200-class or 4 Blackwell GPUs on SGLang or a source
build of vLLM.

[Qwen4-35B-A3B](../../sources/2026/12/2026-12-29-qwen4-35b-a3b-model-card.md)
(2026-12-04) is the first Qwen4 open model and returns to Apache 2.0. It has 35B total
and 3B active parameters, plus 20B of n-gram embeddings (as in Qwen3.8-Flash-Next) and
a 2B MTP module. It mixes Gated DeltaNet linear attention with Qwen Sparse Attention in
a 3:1 ratio, takes image and video input, has 1M native context, and offers
`reasoning_effort` from `off` to `xhigh`.

The [Mistral 5 preview weights](../../sources/2026/12/2026-12-29-mistral-5-nemochonk-weights.md)
are public on Hugging Face under the internal name NemoChonk (checked 2026-12-29):
Flash (422.1B / 24.1B) runs on 2 B200s, and Nano (95.2B / 6.7B, MXFP4) fits one H100. Both
are multimodal with 1M context. Their licence adds something new for Mistral: besides
model-as-a-service hosts, any organisation with over $1B annual revenue needs a separate
agreement. Mistral recommends its own vLLM fork for now.

Meta has not released open weights since Llama 4. Its newer Muse models are API-only:
Muse Spark 1.1 (2026-07-09) and Muse Wonder / Muse Wonder Full (2026-10-12), its
strongest agent models, with cross-session "Active Memory". Muse Wonder is on the Meta
Model API and Muse Code; Wonder Full is for Muse Code subscribers only. Meta published no
licence or prices and deferred benchmark scores to a separate report. Muse Ember
(`muse-ember-1.0`, 2026-11-09) is the smallest and cheapest Muse model, for agent
sub-work: 1M context, $0.10 / $0.50 per 1M tokens up to 200K, also API-only (Meta Model
API, Muse Code, Google Cloud, Oracle Cloud), with no weights or licence mentioned. Meta
reports it ahead of GPT-6 Luna and Claude Haiku 5.5 on Terminal-Bench 4.0 and OSWorld 2.1
(vendor figures).

Ollama keeps adding small open models to run locally. 0.40.15 (2026-11-06) added
Xiaomi's MiMo V2.6, a 9B code and agent model (`ollama run mimo-v2.6`; licence not
stated in the notes), and AutoTrust decision models (9b, 35b, and 27b-vl) that return
choices, yes/no probabilities, or ratings; recurrent and vision models now serve
concurrent requests. 0.40.20 and 0.40.21 (2026-12-04) added MedGemma 2
(`ollama run medgemma2`), Molmo 3 4B and 8B (`ollama run molmo3`, Apple silicon only for
now), and Alibaba's Qwen4-35B-A3B.

Sources disagree on Gemma 4: it was announced on 2026-04-03, but the model card cites a
July 2026 technical report and lists a 12B size that launch coverage did not mention.

Prices for hosted open models can change quickly and may vary by time of day. DeepSeek's
own API, as of 2026-10-05, per 1M tokens at peak: V4.1-Flash costs $0.30 for input and
$1.20 for output, and V4-Pro costs $1.32 for input and $3.96 for output. Off-peak rates are
half of those. See [cost and caching](../practices/cost-and-caching.md).

## Current state

- **2027-01-01:** [River-1-Base](../../sources/2027/01/2027-01-01-river-1-base-open-weights.md)
  (River, 2026-12-31) is the largest open-weight model in the library: 2.66T total and
  52.8B active parameters (MoE, 1,536 experts, top-16), with 1M-token native context. It
  is a base model only, not instruction-tuned. The River Open Model License allows
  commercial use and distillation but requires "River" in the names of distributed
  derivatives. The weights are 5.32 TB in BF16, with vLLM and SGLang instructions, and
  there is no hosted inference API yet. River reports beating DeepSeek-V4-Pro-Base on
  SWE-bench Verified (function-level), MATH, and GPQA Diamond, and losing on SimpleQA and
  TriviaQA. It estimates the training cost at about $7.5M. None of this is independently
  checked yet.
- **2026-12-29:** New in the library: [Ling-3.3-flash](../../sources/2026/12/2026-12-29-ling-3-3-flash-model-card.md)
  (Ant Group, 560B / 25B, MIT, 1M context, around 2026-12-25). The
  [Qwen4-35B-A3B card](../../sources/2026/12/2026-12-29-qwen4-35b-a3b-model-card.md)
  confirms Apache 2.0, and the [Mistral 5 preview weights](../../sources/2026/12/2026-12-29-mistral-5-nemochonk-weights.md)
  are downloadable under a licence with a new $1B revenue limit (see Main families).
- **2026-12-28:** [vLLM 0.36.0](../../sources/2026/12/2026-12-28-vllm-v0-36.md)
  (2026-12-25) serves Qwen4 MoE and Amazon Ergo and speaks the Anthropic Messages API
  (see How to use it).
- **2026-12-18:** [Mistral 5 Nano and Flash](../../sources/2026/12/2026-12-18-mistral-5-nano-flash.md)
  are in preview (2026-12-17; see the table). API prices per 1M tokens: Flash $0.21 /
  $0.60, Nano $0.105 / $0.30. The weights are downloadable (confirmed 2026-12-29). New local models in
  [Ollama 0.40.23–0.40.24](../../sources/2026/12/2026-12-18-ollama-molmoweb2-clef-2.md):
  Ai2's MolmoWeb2 browser agents (2B–27B), Cloudflare's Clef 2, Nemotron 3.5 Decision
  8B, and d3.1-nano (2.2B); licences not checked.
- **2026-12-10:** Moonshot says Kimi K2-series models retire by the end of December
  2026 (see Main families).
- **2026-12-04:** GLM-5.4 still has no open weights (none on Hugging Face), but it now
  has API access outside Z.ai through Mistral Cloud (2026-12-02); Mistral's post names
  no licence (see GLM above).
- **2026-12-04:** New local models in Ollama 0.40.20 and 0.40.21: MedGemma 2, Molmo 3,
  and Qwen4-35B-A3B. The Qwen4-35B-A3B card was added on 2026-12-29 (Apache 2.0); the
  MedGemma 2 card is still not in the library, so its licence is unchecked.

## Open questions

- GLM-5.4 size: partly answered (2026-12-04). Z.ai's guide says looping adds no
  parameters to the GLM-5 base, described as "750B scale", and earlier GLM-5.x models
  are about 753–754B total, so 750B is most likely the total. Still open: the active
  parameter count, which no Z.ai page states, and whether weights will be published.
  Rechecked 2026-12-18: `huggingface.co/zai-org/GLM-5.4` returns HTTP 401 (no public
  repo), and the Z.ai guide still gives no parameter count, licence, or weights plan; it
  only says the model is "comparable to 2T-3T parameter models".

- Flint benchmarks: the parameter counts and licence are confirmed by Recursive's model
  card (2026-10-23). Still open: why its SWE-bench Pro v2 score (89.7%) is above its
  Verified score (74.2%), the reverse of the usual pattern. The card names neither the
  subsets nor which scores Recursive measured itself, and there are no independent
  results yet. No release date or announcement post was found.
- Are Voxtral 3 weights downloadable, and under which licence? The announcement
  (2026-10-20) offers self-hosting but names no licence. Partly answered (2026-10-27):
  no Voxtral 3 weights are on Mistral's Hugging Face organisation, so they are not
  publicly downloadable for now. Still open: whether Mistral plans to release them, and
  under which licence.
- Will leading labs keep releasing their largest models as open weights? DeepSeek still
  does (MIT). Meta's newest line is API-only. Qwen still releases weights, but under a
  custom licence. Mistral shipped Large 4 weights by 2026-11-01, but under a licence that
  restricts model-as-a-service use (Large 3 was Apache 2.0), as GLM-5.3's does. The
  trend is toward weights that stay open except for competing API hosts. The exact date
  the Large 4 repo went public is not known.
- Which Qwen repos use the Qwen Community 1.0 licence besides Qwen3.8-Flash-Next? Its
  terms were read on 2026-11-25 (see the table); Qwen3.5-397B-A17B and Qwen3.8-27B are
  Apache 2.0, and so is the first Qwen4 model, Qwen4-35B-A3B (checked 2026-12-29). Still
  open: whether larger Qwen4 models will use the community licence.
- Ling-3.3-flash: the exact release date. The Hugging Face card is undated, and no Ant
  or inclusionAI announcement page was found (2026-12-29). The 2026-12-24/25/26 dates
  come from one news report.
- Mistral 5 licence: does the $1B revenue limit carry over to the final (non-preview)
  release? The full licence text was not read on 2026-12-29, only the model card's
  summary.
- River-1-Base (2026-12-31): what does the full River Open Model License text say
  beyond River's summary (for example about acceptable use or revenue limits)? Will
  independent evaluations confirm River's benchmark table? Not read or available on
  2027-01-01.
- Did Llama 4 Behemoth ever ship? No primary source has been found.
- Did Alibaba's Qwen 3.7 Max (May 2026) ship as API-only, without weights? Only a
  secondary report says so (noted 2026-10-04); no primary source has been found.
- Kimi K3.1 Pro: the weights, licence, and architecture were answered on 2026-11-23
  from the model card. Still open: the exact weight release date (Hugging Face shows
  only relative dates) and whether the $2 / $10 price (from Simon Willison) matches
  Moonshot's pricing page, whose table did not render for reading on 2026-12-10. The
  `Kimi-K3` repo was answered on 2026-12-10: it is the original K3 release.
- Inkling 2 Mini (Thinking Machines): answered 2026-12-02 from the announcement and the
  Hugging Face card. The weights are Apache 2.0, released 2026-11-20, with an acceptable
  use policy. Still open: how that policy binds users under an Apache 2.0 grant, which
  the card does not explain.
- GLM: a primary source was added on 2026-10-28 (GLM-5.3 model card and licence). Still
  open: GLM-5.3's active parameter count and context limit, which the card does not
  state, and its exact weight release date (only a secondary report gives 2026-08-29).
  gpt-oss's context length was answered on 2026-12-23: 131,072 tokens (model card,
  section 2.2).
- LFM3 licence: answered 2026-10-29 (LFM Open License v1.0, $10M revenue cap; read
  from the LFM3-1.7B repo only). Still open: whether the VL, Audio, and Omni repos and
  the d1 models use the same licence, and whether d1 2B now runs on Linux and Windows.
- Why does the V4.1-Flash-1017 Hugging Face page list 763B parameters when V4.1-Flash
  was announced at 552B? Possibly the count includes extra modules (vision encoder,
  speculative-decoding heads); not confirmed.

## Sources

- [River-1-Base: a 2.66T-parameter open-weight base model (River)](../../sources/2027/01/2027-01-01-river-1-base-open-weights.md)
- [Ling-3.3-flash model card (inclusionAI, Ant Group)](../../sources/2026/12/2026-12-29-ling-3-3-flash-model-card.md)
- [Qwen4-35B-A3B model card](../../sources/2026/12/2026-12-29-qwen4-35b-a3b-model-card.md)
- [Mistral 5 Flash and Nano Preview weights on Hugging Face (NemoChonk)](../../sources/2026/12/2026-12-29-mistral-5-nemochonk-weights.md)
- [vLLM v0.36.0](../../sources/2026/12/2026-12-28-vllm-v0-36.md)
- [Ollama 0.40.26-rc1: native coding agent in `ollama run -x`](../../sources/2026/12/2026-12-24-ollama-native-agent-runtime.md)
- [Mistral 5: Nano and Flash (preview)](../../sources/2026/12/2026-12-18-mistral-5-nano-flash.md)
- [Ollama 0.40.23 and 0.40.24: MolmoWeb2 browser agents, Clef 2, Nemotron 3.5 Decision](../../sources/2026/12/2026-12-18-ollama-molmoweb2-clef-2.md)
- [Amazon Ergo model card](../../sources/2026/12/2026-12-11-amazon-ergo-model-card.md)
- [vLLM v0.35.0](../../sources/2026/12/2026-12-09-vllm-0-35.md)
- [Ollama v0.40.20 and v0.40.21](../../sources/2026/12/2026-12-04-ollama-0-40-20-molmo-3.md)
- [DeepSeek-V4-Pro model card](../../sources/2026/10/2026-10-04-deepseek-v4-pro-model-card.md)
- [Qwen3.5-397B-A17B model card](../../sources/2026/10/2026-10-04-qwen3-5-397b-model-card.md)
- [Gemma 4 model card](../../sources/2026/10/2026-10-04-gemma-4-model-card.md)
- [Introducing Mistral 3](../../sources/2026/10/2026-10-04-introducing-mistral-3.md)
- [The Llama 4 herd](../../sources/2026/10/2026-10-04-llama-4-herd.md)
- [DeepSeek V4 Preview Release](../../sources/2026/10/2026-10-05-deepseek-v4-preview-release.md)
- [DeepSeek-V4.1-Flash](../../sources/2026/10/2026-10-05-deepseek-v4-1-flash.md)
- [DeepSeek API: models and pricing](../../sources/2026/10/2026-10-05-deepseek-api-pricing.md)
- [Qwen3.8-Flash-Next model card](../../sources/2026/10/2026-10-05-qwen3-8-flash-next-model-card.md)
- [Introducing Muse Spark 1.1](../../sources/2026/10/2026-10-05-meta-muse-spark-1-1.md)
- [Introducing Mistral Large 4](../../sources/2026/10/2026-10-07-mistral-large-4.md)
- [EmbeddingGemma 2](../../sources/2026/10/2026-10-08-embeddinggemma-2.md)
- [Muse Wonder](../../sources/2026/10/2026-10-13-meta-muse-wonder.md)
- [Muse Ember](../../sources/2026/11/2026-11-11-meta-muse-ember.md)
- [On-device scam detection with a fine-tuned Gemma](../../sources/2026/10/2026-10-15-gemma-on-device-scam-detection.md)
- [Introducing Timestral](../../sources/2026/10/2026-10-16-mistral-timestral-time-series-models.md)
- [DeepSeek-V4.1-Flash-1017](../../sources/2026/10/2026-10-19-deepseek-v4-1-flash-1017.md)
- [gpt-oss-120b & gpt-oss-20b Model Card](../../sources/2026/10/2026-10-19-gpt-oss-model-card.md)
- [Voxtral 3](../../sources/2026/10/2026-10-21-mistral-voxtral-3.md)
- [Ollama v0.40.8 and Flint](../../sources/2026/10/2026-10-22-ollama-flint-coding-model.md)
- [Flint model card (Recursive)](../../sources/2026/10/2026-10-23-recursive-flint-model-card.md)
- [Ollama v0.40.9](../../sources/2026/10/2026-10-23-ollama-v0-40-9-phonon-d3.md)
- [Kimi K3.1 Pro](../../sources/2026/10/2026-10-26-kimi-k3-1-pro.md)
- [Ollama v0.40.12: LFM3 and d1 2B](../../sources/2026/10/2026-10-28-ollama-v0-40-12-lfm3.md)
- [GLM-5.3 model card (Z.ai)](../../sources/2026/10/2026-10-28-glm-5-3-model-card.md)
- [Ollama v0.40.13: LFM3 on Linux and Windows](../../sources/2026/10/2026-10-29-ollama-v0-40-13-lfm3-linux.md)
- [LFM3-1.7B model card and licence](../../sources/2026/10/2026-10-29-liquid-lfm3-model-card-licence.md)
- [Mistral Large 4 model card](../../sources/2026/11/2026-11-01-mistral-large-4-model-card.md)
- [Ollama v0.40.15](../../sources/2026/11/2026-11-09-ollama-v0-40-15.md)
- [Kimi K3.1 Pro model card and licence](../../sources/2026/11/2026-11-23-kimi-k3-1-pro-model-card.md)
- [Kimi K3.1 Pro quickstart and K3 pricing page](../../sources/2026/12/2026-12-10-kimi-k3-1-pro-quickstart-pricing.md)
- [Ollama v0.40.17](../../sources/2026/11/2026-11-23-ollama-v0-40-17.md)
- [GLM-5.4: Z.ai's first loop transformer (Simon Willison)](../../sources/2026/11/2026-11-24-glm-5-4-loop-transformer.md)
- [GLM-5.4 model page (Z.ai docs)](../../sources/2026/11/2026-11-30-glm-5-4-model-docs.md)
- [GLM-5.4 on Mistral Cloud](../../sources/2026/12/2026-12-03-glm-5-4-mistral-cloud.md)
- [Mistral Multimodal Embed](../../sources/2026/12/2026-12-01-mistral-multimodal-embed.md)
- [Introducing Inkling 2 Mini](../../sources/2026/12/2026-12-02-thinking-machines-inkling-2-mini.md)
- [Qwen Community License 1.0 (Qwen3.8-Flash-Next)](../../sources/2026/11/2026-11-25-qwen-community-licence-1-0.md)
