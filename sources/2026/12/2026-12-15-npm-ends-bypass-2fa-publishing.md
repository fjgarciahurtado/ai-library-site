---
title: "npm to end direct publishing with bypass-2FA tokens on 2027-02-28"
url: https://blog.github.com/changelog/2026-12-14-npm-ending-bypass-2fa-direct-publishing-feb-28-2027-whats-next-ga/
archived:
type: article
author: GitHub
date_published: 2026-12-14
date_added: 2026-12-15
tags: [security, industry]
topics: [practices/security]
---

## Summary

GitHub announced on 2026-12-14 that npm will stop accepting direct publishes made with
granular access tokens that bypass two-factor authentication. The target date is
2027-02-28, when all such tokens with direct-publishing access will be expired
automatically.

## Key points

- **Affected:** bypass-2FA granular access tokens used to publish packages directly, as
  many CI pipelines (and agent-run release scripts) do today.
- **Option 1:** move CI to trusted publishing (<https://docs.npmjs.com/trusted-publishers>),
  which uses OIDC from the CI provider instead of a long-lived token.
- **Option 2:** use a new bypass-2FA token for staged publishing
  (<https://docs.npmjs.com/staged-publishing>); a maintainer approves each release with
  2FA.
- Direct publishing by a person with 2FA stays available.
- A migration roadmap is discussed at
  <https://github.com/orgs/community/discussions/215216>.

## Why it matters

Long-lived publish tokens are a common supply-chain attack path, and a risk whenever an
agent can read CI secrets. Anyone who publishes npm packages from CI must migrate before
2027-02-28 or releases will fail.
