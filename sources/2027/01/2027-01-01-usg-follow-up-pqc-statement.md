---
title: "USG Follow-Up Joint Statement on Post Quantum Cryptography"
url: https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography
archived:
type: docs
author: ODNI, ONCD, NSA, CISA, and NIST
date_published: 2026-12-30
date_added: 2027-01-01
tags: [security, safety, industry]
topics: [practices/security]
---

## Summary

On 2026-12-30, five US agencies (ODNI, ONCD, NSA, CISA, and NIST) followed up their
joint statement of 2026-12-02 with more detailed guidance. It repeats that US frontier AI
labs made "mathematical discoveries" that "pose a risk to some traditional public key
cryptography", without describing them. It then names the algorithms that organisations
should move away from first. NIST's page is the primary source. The NSA press release
of the same statement could not be read.

## Key points

- **Replace immediately** ("the most vulnerable"): DSA, deprecated Diffie-Hellman groups
  "such as IKE groups 22, 23 and 24", and pairing-based elliptic-curve cryptography.
- **Replace quickly:** cryptography on prime-field elliptic curves "other than P-384 or
  P-521 (such as EC DH P-256, EC DSA P-256, or Ed25519)". The statement follows NSA's
  cybersecurity advisory and NIST and CISA guidance.
- **What to move to:** industry may use the algorithms in NIST's revised guidelines as an
  interim step. National security systems should move to CNSA 2.0, or CNSA 1.0 until
  2.0 is feasible.
- **Which systems first:** high-value assets, data that must stay confidential for a long
  time, trust-infrastructure keys, internet-facing systems, and systems that take longest
  to change.
- **No dates:** the only timing words are "accelerated timeline", "immediately", and
  "quickly". It refers back to Executive Order 14412 (June 2026).

## Why it matters

It is the first official list of which public-key schemes the US government considers
weakened by the AI-found results. For developers, the practical effect is that Ed25519
and P-256 (common in SSH keys, TLS, JWTs, and code signing) are now on a transition list,
while P-384 and P-521 are not.
