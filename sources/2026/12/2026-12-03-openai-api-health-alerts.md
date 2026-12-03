---
title: "OpenAI API health alerts"
url: https://developers.openai.com/api/docs/guides/health-alerts
archived:
type: docs
author: OpenAI
date_published: 2026-12-03
date_added: 2026-12-03
tags: [openai, deployment, caching]
topics: [models/gpt]
---

## Summary

The OpenAI API changelog announced health alerts on 2026-12-03. They watch error rates,
prompt cache hit rates, rate-limit use, and service-tier spillover, and notify you by
email or webhook when a rule triggers or clears. Rules are set per organization or
project.

## Key points

- Create rules in the dashboard or through the Admin APIs.
- Notifications go to email or a webhook, both when an alert fires and when it resolves.
- A falling cache hit rate is one of the metrics, which helps catch prompt changes that
  break caching and raise costs.
- An organization Admin API key can read notification details for alerts owned by the
  organization or its projects.

## Why it matters

Production apps get built-in alerting for errors, throttling, and caching without
building their own monitoring on top of usage exports.
