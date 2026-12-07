---
title: "Joint statement from Anthropic and OpenAI on recent advances in cryptography"
url: https://www.anthropic.com/news/joint-statement-cryptography
archived:
type: article
author: Anthropic and OpenAI
date_published: 2026-12-05
date_added: 2026-12-07
tags: [anthropic, openai, security, safety, industry]
topics: [practices/security]
---

## Summary

Anthropic and OpenAI said on 2026-12-05 that researchers at each company, while testing
unreleased models, separately found weaknesses in some cryptography used on the
internet. The weaknesses are in the underlying mathematics; the companies say NIST's
post-quantum standards are not affected and there is no immediate public threat. The
same statement is on OpenAI's site
([link](https://openai.com/index/joint-statement-recent-advances-cryptography)).

## Key points

- Both companies reported the findings to the US government, which referred to them in
  its 2026-12-02 announcement, and are consulting it on disclosure timing.
- They back the government's call to speed up the move to post-quantum cryptography and
  are bringing their own migration forward to the first half of 2027, critical systems
  sooner.
- Methods and exact timelines are not published; access to the findings is restricted.
- They are tightening security around their most capable models and adding safeguards
  so commercial and internal models do not help build new attacks on widely used
  cryptography.
- Anthropic says the findings are unrelated to its recent lattice cryptography papers.

## Why it matters

The first public statement that frontier models found weaknesses in deployed
cryptography. No algorithms are named, so there is nothing specific to patch yet, but it
strengthens the case for planning a post-quantum migration now.
