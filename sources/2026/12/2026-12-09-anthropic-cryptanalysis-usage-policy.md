---
title: "Updates to our Usage Policy and cyber safeguards for cryptanalysis"
url: https://claude.com/changelog/cyber-safeguards-cryptanalysis
archived:
type: article
author: Anthropic
date_published: 2026-12-08
date_added: 2026-12-09
tags: [anthropic, safety, security]
topics: [practices/security, models/claude]
---

## Summary

From 2026-12-08 Anthropic's Usage Policy prohibits using Claude to develop novel or
improved methods to break widely used cryptography, or to solve the mathematical
problems its security relies on. New safeguards enforcing this are live on Opus 5.5,
Fable 5.2, and Mythos 5.2 and apply to every customer.

## Key points

- **Prohibited:** new or improved attacks on standard algorithms and on their
  post-quantum replacements, and on the design of secure communication protocols.
- **Still allowed:** adding encryption to an app, non-cryptographic quantum algorithms,
  finding bugs in cryptography code, fixing outdated cipher suites or weak random
  seeds, and updating code to current best practice.
- **Enforcement:** expected to affect fewer than 0.006% of Opus sessions, but it "may
  block some non-violative work", including new cryptography design and related number
  and complexity theory. Blocked requests will appear under a "cryptanalysis" category.
  Report false positives with `/feedback` in Claude Code.
- **No exemptions:** applies to all customers, including the Cyber Verification
  Program. Covers the Claude apps, Claude Platform, and Claude Code.

## Why it matters

This follows the joint Anthropic–OpenAI statement on cryptography of 2026-12-05.
Ordinary crypto hygiene and post-quantum migration work (such as the quantum-safe skill)
should be unaffected, but research-level cryptography may now be refused.
