---
title: "Gemini API changelog: gemini-live-1 GA and gemini-live-duplex-1 (2026-12-16)"
url: https://aistudio.google.com/docs/changelog#12-16-2026
archived:
type: docs
author: Google
date_published: 2026-12-16
date_added: 2026-12-17
tags: [google, multimodal, sdk]
topics: [models/gemini]
---

## Summary

On 2026-12-16 Google made `gemini-live-1` generally available on the Free and Paid tiers
of the Gemini API and released `gemini-live-duplex-1`, a full-duplex model that takes
live camera or screen video, on v1beta. The Live Interactions API also gains WebRTC and
WebSocket streaming with short-lived auth tokens. (The changelog URL now redirects from
ai.google.dev to aistudio.google.com.)

## Key points

- **gemini-live-1 (GA):** serves the Live Interactions API (WebRTC and WebSocket) and
  `BidiGenerateContent`. It adds more than 70 languages and over 2,000 preset voices.
  `gemini-4-live` stays available with no shutdown date announced.
- **gemini-live-duplex-1 (v1beta):** full-duplex speech, so the user can interrupt
  (barge-in), with live 1 FPS camera or screen video. Only through the Live Interactions
  API over WebRTC or WebSocket. Google says it is not meant for always-on applications.
- **Live Interactions API:** WebRTC and WebSocket transports with interaction-scoped
  ephemeral `auth_tokens`, so browsers can connect without exposing an API key. The
  `@google/genai` SDK adds `InteractionWebRTCTransport`.
- Pricing was not stated in the changelog entry.

## Why it matters

Real-time voice agents on Gemini get a GA model and browser-native WebRTC transport,
which removes the need for a relay server in many web apps.
