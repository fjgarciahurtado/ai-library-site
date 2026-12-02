---
title: "Accurate scientific data curation and citation verification with Google Antigravity"
url: https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/
archived:
type: article
author: Google DeepMind
date_published: 2026-12-01
date_added: 2026-12-02
tags: [plugins, skills, agents, google, evals]
topics: [tooling/skills, models/gemini]
---

## Summary

Google DeepMind added three new pieces to the Scientific Literature plugin in Google
Antigravity: a Dataset Curator, a Citation Checker, and a Paper Finder skill. All three
are available in Antigravity now. The post reports how accurate and how expensive each
one is with different Gemini 4 models.

## Key points

- **Enable:** in Google Antigravity, add the Scientific Literature plugin. The new
  customizations and the Paper Finder skill come with it. The post does not describe a
  separate install step.
- **Dataset Curator:** pulls structured data out of papers. Tested on 12 benchmarks
  (1,036 papers):
  - Gemini 4 Carbon: 0.65 F1, at about $1.05 per paper.
  - Gemini 4 Neon: 0.63 F1, at about $0.38 per paper.
  - Prices are as of 2026-12-01 and exclude harness costs.
- **Citation Checker:** with Gemini 4 Argon it reached 90.2% precision and 70.1% recall
  on whether a cited reference exists (17 papers, 969 references). Claim verification
  with Carbon reached 95.1% precision, 76.2% recall, and 86.0% accuracy.
- **Good for:**
  - checking the reference list of a draft or a review for made-up or wrong citations;
  - building datasets from many papers at a known cost per paper. Neon is nearly as
    accurate as Carbon at about a third of the price.
- **Limits:** recall is about 70–76%, so missing a bad citation is more likely than
  wrongly flagging a good one. Use it as a filter, not as proof.

## Why it matters

Google is packaging domain workflows for Antigravity as plugins and skills with published
accuracy and cost figures. That makes them easier to compare than the many community
skills that come without measurements.
