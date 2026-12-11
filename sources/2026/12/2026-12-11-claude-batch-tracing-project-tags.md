---
title: "Claude Platform release notes: Message Batch tracing and Admin API project tags"
url: https://platform.claude.com/docs/en/api/opentelemetry/spans#anthropic-messages-create-in-a-message-batch
archived:
type: release
author: Anthropic
date_published: 2026-12-10
date_added: 2026-12-11
tags: [anthropic, deployment, cost]
topics: [models/claude]
---

## Summary

Two Claude Platform changes dated 2026-12-10: OpenTelemetry tracing now covers requests
sent through the Message Batches API, and a beta Admin API manages tags on claude.ai
projects so that Claude Enterprise usage and cost can be classified.

## Key points

- Batch tracing: the API emits `anthropic.messages.create` spans for each request in a
  Message Batch. With Full content tracing, spans include prompts and replies.
- To turn tracing off for one batch, send the batch create request with a `traceparent`
  header whose sampled flag is off. Docs:
  <https://platform.claude.com/docs/en/api/opentelemetry/spans#anthropic-messages-create-in-a-message-batch>
- Project tags (beta): through the Admin API you can list tag keys, add allowed values to
  a key, and set tags on claude.ai projects, then report usage and cost per tag. Docs:
  <https://platform.claude.com/docs/en/manage-claude/project-tags>

## Why it matters

Batch jobs were a blind spot for teams that trace their Claude calls. Tags give
Enterprise admins a cost breakdown by team or purpose without separate workspaces.
