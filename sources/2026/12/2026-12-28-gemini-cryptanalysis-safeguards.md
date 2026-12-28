---
title: "Dedicated cryptanalysis safeguards for Gemini"
url: https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/
archived:
type: article
author: Google DeepMind
date_published: 2026-12-27
date_added: 2026-12-28
tags: [google, safety, security]
topics: [models/gemini, practices/security]
---

## Summary

Google DeepMind is rolling out dedicated safeguards on its latest Gemini models,
currently Carbon and Neon, to stop them being used to break widely used cryptography.
It will also update the Generative AI Prohibited Use Policy to name this explicitly.
This follows Anthropic's similar cryptanalysis policy and classifiers from 2026-12-09.

## Key points

- **Blocked:** breaking widely used cryptographic schemes, weakening their hardness
  assumptions, or narrowing gaps between complexity classes in ways that affect
  cryptography.
- **Still allowed:** porting code to post-quantum cryptography, using crypto libraries,
  security reviews and hardening, textbook study of cryptanalysis algorithms, and
  generating or checking proofs (the post cites formal verification of the Signal
  protocol with AlphaProof Code).
- **Rollout:** started 2026-12-27; no completion date, and the post does not say which
  surfaces (Gemini app, Gemini API, Vertex AI) are covered.
- **False positives:** Google admits "unnecessary refusals" may occur and says it is
  refining the safeguards, but gives no rates (Anthropic quoted under 0.1% for its
  cryptanalysis classifier).
- **Context:** a 2026-12-02 NSA, CISA and ONCD advisory, and a post-quantum migration
  pledge Google signed with seven other AI labs and internet companies.

## Why it matters

Two frontier labs now restrict cryptanalysis with dedicated classifiers, so crypto
research done with AI models may meet refusals on both. Developers building security
tools should expect occasional refusals and test their prompts.
