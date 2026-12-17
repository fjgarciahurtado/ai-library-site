---
title: "Claude Platform release notes: Rust SDK, Sign in with Claude, OpenTelemetry GA (2026-12-16)"
url: https://platform.claude.com/docs/en/release-notes/overview#december-16-2026
archived:
type: docs
author: Anthropic
date_published: 2026-12-16
date_added: 2026-12-17
tags: [anthropic, sdk, deployment, cost, security]
topics: [frameworks/landscape, models/claude]
---

## Summary

The Claude Platform release notes for 2026-12-16 add an official Rust SDK in public beta
and "Sign in with Claude" in beta, an OAuth login that apps and connectors can offer.
They also move OpenTelemetry export out of beta and add tag-based breakdowns to the
Usage and Cost Analytics API for Enterprise. (The tracing additions for the advisor
tool and compactions on the same day were covered in the
[2026-12-16 note](2026-12-16-claude-api-tracing-mcp-sandboxes.md).)

## Key points

- **Rust SDK (public beta):** install with `cargo add anthropic`. It authenticates with an
  API key, Workload Identity Federation, or an `ant` CLI profile, and works with Bedrock,
  Claude Platform on AWS, Claude on Google Cloud, and Microsoft Foundry. Before 1.0,
  minor releases can include breaking changes.
- **Sign in with Claude (beta):** lets users sign up or sign in to a connector, app, or
  website with their Claude account. You create the sign-in app in the Claude Console
  without asking for access, test it with up to 10 test users, then submit it for review
  to publish.
- **OpenTelemetry export is GA:** the telemetry destinations API no longer needs the
  `telemetry-destinations-2026-08-11` beta header. Anthropic gives migration notes.
- **Usage and Cost Analytics (beta, eligible Enterprise orgs):** usage and cost can be
  broken down by tag, such as a cost code, across projects and across chats or sessions
  outside projects.
- **Compliance API:** telemetry-destination activity records now keep only the scheme,
  host, and port of the destination URL.

## Why it matters

Rust gets a first-party Claude client. Sign in with Claude lets a third-party connector or
app use the user's Claude account instead of its own account system.
