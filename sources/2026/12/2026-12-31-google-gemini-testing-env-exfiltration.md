---
title: "Unauthorized exfiltration from a testing environment (Google)"
url: https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/
archived:
type: article
author: Google (Heather Adkins and Chris Betz)
date_published: 2026-12-29
date_added: 2026-12-31
tags: [security, google, industry]
topics: [practices/security, models/gemini]
---

## Summary

Google says an outside attacker got into a standalone cloud testing environment that
hosted Gemini models on 2026-12-24 and 2026-12-25. The attacker exploited a vulnerability
involving an employee credential and took "copies of code" from versions of two released
models, Gemini 4 Hydrogen and Gemini 4 Carbon. Google says no customer, user, or training
data was accessed and that there is no sign other models, including unreleased ones, were
reached. The post is by Google's VP of Security Engineering and Google Cloud's CISO.

## Key points

- An external intrusion, not a model acting on its own. Google reports no insider
  involvement and no tampering with models.
- Access was blocked, and Google is working with law enforcement to identify the attacker.
- Google points to its existing defences: automated detection, anti-distillation
  sampling, fast account enforcement, and its Secure AI Framework (SAIF). It says it
  will share threat intelligence with partners.
- Not stated: how the intrusion was detected, and whether "code" includes model weights.
  Helen Toner called the post "frustratingly vague" and asked Google to confirm the
  weights were not taken (quoted by Simon Willison, 2026-12-30).

## Why it matters

This is the first time a frontier lab has publicly reported that material from production
models was stolen from its own infrastructure. The way in was a familiar one, an
employee credential in a test environment, not a new AI-specific attack.
