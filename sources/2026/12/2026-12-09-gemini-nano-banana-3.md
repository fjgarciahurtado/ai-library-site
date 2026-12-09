---
title: "Nano Banana 3, AI Studio Managed Agents dashboard, and Lyria RealTime shutdown"
url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
archived:
type: release
author: Google
date_published: 2026-12-08
date_added: 2026-12-09
tags: [google, multimodal, agents]
topics: [models/gemini]
---

## Summary

On 2026-12-08 Google released Nano Banana 3 (`gemini-nano-banana-3`), an image model
with object-level editing, layer decomposition, transparency, and SVG output. The same
day's Gemini API changelog (<https://aistudio.google.com/docs/changelog>) adds a Managed
Agents dashboard to AI Studio and sets the shutdown of Lyria RealTime for 2026-12-15.

## Key points

- **Nano Banana 3:** GA on the paid tier only, through the Interactions API and
  `generateContent`; also in the Gemini app, AI Studio, Antigravity, Gemini for
  business, Google Ads, and Adobe, Figma, Comfy, and Unreal integrations.
- **Editing:** isolate any object by tap, doodle, or prompt and edit only that; split
  an image into 3–6 editable layers, with hidden areas filled in; native alpha
  transparency (RGBA PNG); mask-based edits; layered SVG output with editable text.
- **Resolution and thinking:** native 1K and 2K, upscaling to 4K and 8K; thinking levels
  `minimal`, `medium` (default), and `high`. The changelog gives no prices; see
  `/docs/pricing#gemini-nano-banana-3`.
- **Provenance:** every output carries a SynthID watermark and C2PA Content Credentials.
- **Managed Agents dashboard** (AI Studio, Observe > Agents): inspect Interactions, edit
  configuration inline, manage Cron and Webhook triggers, browse `/workspace` files,
  and check outbound allowlists and bound credentials.
- **Deprecation:** `lyria-realtime-exp`, the Live Music API, and `live.music.connect`
  shut down on 2026-12-15 with no real-time replacement; use `lyria-3.5` or
  `lyria-3-clip-preview` for non-real-time music.

## Why it matters

Layers, transparency, and SVG make generated images usable as editable assets in design
and web work rather than flat pictures. Anyone using Lyria RealTime has six days to
migrate.
