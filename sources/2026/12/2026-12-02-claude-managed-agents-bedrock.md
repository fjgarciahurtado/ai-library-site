---
title: "Claude Managed Agents on Amazon Bedrock (beta)"
url: https://platform.claude.com/docs/en/managed-agents/amazon-bedrock
archived:
type: docs
author: Anthropic
date_published: 2026-12-01
date_added: 2026-12-02
tags: [anthropic, agents, sdk, deployment]
topics: [models/claude, frameworks/landscape]
---

## Summary

On 2026-12-01 Anthropic's platform release notes announced Claude Managed Agents in beta
on Amazon Bedrock. AWS runs and bills the service. Requests are signed with AWS
credentials and controlled by IAM, so teams already on Bedrock can use hosted agent
sessions without an Anthropic API key.

## Key points

- **Set up:**
  - Set `AWS_REGION` to a supported region and unset `AWS_BEARER_TOKEN_BEDROCK`.
  - In Python, create an `AnthropicBedrock()` client. It sends requests to
    `https://bedrock.{region}.amazonaws.com/anthropic`.
- **CLI:** set `ANTHROPIC_BEDROCK_REGION`, because `AWS_REGION` does not select Bedrock
  there. Then use the `beta:bedrock:*` commands in the latest `ant`.
- **Resources:** `client.beta.agents`, `client.beta.sessions`, and
  `client.beta.memory_stores`. Creating an agent requires an `execution_identity`.
- **Permissions:** if you set no permission policy, toolsets default to `auto`, or to
  `always_ask` where `auto` is not available. Set an explicit policy for unattended
  runs.

## Why it matters

Managed Agents had only been available on Anthropic's own API. Running them on Bedrock
lets AWS-bound organisations keep billing, IAM, and data handling in AWS. On the same day
OpenAI announced Bedrock Managed Agents for its own models, so both providers' hosted
agent runtimes are now on AWS.
