---
title: "Gemini API changelog: Gemini Transcribe 1 and Transcribe Live 1"
url: https://aistudio.google.com/docs/changelog#12-10-2026
archived:
type: release
author: Google
date_published: 2026-12-10
date_added: 2026-12-11
tags: [google, multimodal, cost]
topics: [models/gemini]
---

## Summary

On 2026-12-10 Google released Gemini Transcribe 1, a speech-to-text model for the
Interactions API and `generateContent`, and Gemini Transcribe Live 1 for the Live API.
Both are drop-in upgrades of the Gemini 3.5 transcription models. The same changelog
retires `gemini-omni-1.1-flash` from AI Studio. Google DeepMind's blog post
"Accurate, robust transcription for real-world audio" (same day) introduces the models.

## Key points

- Model IDs: `gemini-transcribe-1` (batch and request/response) replaces
  `gemini-3.5-transcribe`; `gemini-transcribe-live-1` (streaming, Live API) replaces
  `gemini-3.5-transcribe-live`. Switching is a model-ID change.
- `gemini-transcribe-1` handles up to 8 hours of audio, with word-level timestamps,
  diarization of up to 8 speakers (for up to 15 minutes of audio), a 1,000-term custom
  vocabulary, and up to 93 languages. The Live model covers 88 languages, has lower
  turn-taking latency, and is better on 8 kHz and 16 kHz telephone audio.
- Standard prices per 1M tokens (pricing page, 2026-12-10):

  | Model | Audio in | Text out | Blended (Google's estimate) |
  |---|---|---|---|
  | `gemini-transcribe-1` | $1.25 | $7.50 | about $0.19/hour |
  | `gemini-transcribe-live-1` | $2.50 | $15.00 | about $0.38/hour |
  | `gemini-3.5-transcribe` (previous) | $2.00 | $12.00 | about $0.30/hour |
  | `gemini-3.5-transcribe-live` (previous) | $3.50 | $21.00 | about $0.54/hour |

  The changelog calls the batch model 37% cheaper than its predecessor.
- `gemini-omni-1.1-flash` can no longer be selected in AI Studio; from 2026-12-10 its
  API requests route to `gemini-omni-1.2-flash` and are billed at 1.2 Flash rates ($1.50
  per 1M input tokens; $9.00 text and $12.00 video output per 1M). Change the model
  string to `gemini-omni-1.2-flash`.
- Earlier-announced changes still due: Lyria RealTime shuts down and Gemini 4 Argon
  routes to Gemini 4 Carbon on 2026-12-15.
- The changelog moved: `ai.google.dev/gemini-api/docs/changelog` now redirects to
  `aistudio.google.com/docs/changelog`.

## Why it matters

Transcription becomes a cheaper, dedicated model line rather than a feature of general
Gemini models. Anyone still calling `gemini-omni-1.1-flash` is now silently on 1.2 Flash
pricing.
