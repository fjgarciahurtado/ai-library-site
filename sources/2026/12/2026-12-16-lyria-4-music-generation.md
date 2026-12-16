---
title: "Lyria 4: evolving music generation into co-production"
url: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/
archived:
type: article
author: Google DeepMind
date_published: 2026-12-15
date_added: 2026-12-16
tags: [google, multimodal, cost]
topics: [models/gemini]
---

## Summary

Google DeepMind released Lyria 4 (`lyria-4`) on 2026-12-15. It generates full songs and
lets you edit them section by section or stem by stem. The Gemini API changelog lists it
as GA on the paid tier at $0.10 per request. On the same day, Google shut down Lyria
RealTime and the Live Music API.

## Key points

- **Model ID:** `lyria-4`, paid tier only, $0.10 per request, and each edit turn counts
  as a request (2026-12-15).
- **Output:** 48 kHz stereo songs of about 45 seconds to 5 minutes. MP3 by default,
  48 kHz WAV on request.
- **Editing:** instrumental audio references, in-painting of a section, stem editing,
  and lyric or genre edits. All output carries SynthID and C2PA provenance.
- **Availability:** Gemini API (instrumental audio uploads only), Google AI Studio,
  Google Flow Music, a Gemini app preview for some Google AI Ultra subscribers, and a
  private preview in Gemini for business.
- **Shutdown:** `lyria-realtime-exp`, the Live Music API (`BidiGenerateMusic`), and
  `live.music.connect` stopped working on 2026-12-15. Google suggests `lyria-4`,
  `lyria-3.5`, or `lyria-3-clip-preview` instead, though none of them is real-time.

## Why it matters

Lyria 4 makes music generation editable rather than one-shot. Apps built on the real-time
music API stop working and have no real-time replacement.
