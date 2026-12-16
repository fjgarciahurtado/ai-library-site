---
title: "Pull request artifacts are now in public preview"
url: https://blog.github.com/changelog/2026-12-15-pull-request-artifacts-public-preview/
archived:
type: release
author: GitHub
date_published: 2026-12-15
date_added: 2026-12-16
tags: [coding-agents, mcp, other-provider]
topics: [tooling/coding-agents, tooling/mcp]
---

## Summary

GitHub pull requests can now carry an Artifacts tab, in public preview from 2026-12-15.
Agents or CI can attach Markdown or HTML documents to a commit in the PR, such as a test
report, a design note, or a review summary. You can publish through the REST API, a `gh`
extension, or the GitHub MCP Server.

## Key points

- **Enable:** turn on "Pull Request Artifacts" in your Feature Preview settings.
- **Publish:**
  - REST: `PUT /repos/{owner}/{repo}/pulls/{pr_number}/artifacts/{name}`.
  - CLI: the `gh pr-artifact` extension.
  - MCP: GitHub MCP Server v2.3.0 or later, with the `pull_request_artifacts` feature
    flag. A coding agent can then attach its own reports to the PR.
- Each artifact is tied to a commit, so reviewers see which code it describes.
- **Good for:** agent run summaries, test and coverage reports, and screenshots or
  walkthroughs in HTML. These no longer need to go in long PR comments.

## Why it matters

It gives agent output a proper place on the PR, with a version for each commit. This
fits the trend of PRs that carry their own evidence.
