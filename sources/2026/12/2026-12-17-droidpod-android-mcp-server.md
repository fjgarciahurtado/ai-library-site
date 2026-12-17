---
title: "droidpod: turn a spare Android phone into a remote MCP server"
url: https://github.com/HyunSeob/droidpod
archived:
type: repo
author: HyunSeob
date_published: 2026-12-10
date_added: 2026-12-17
tags: [mcp, computer-use, open-source, security]
topics: [tooling/mcp, agents/tool-use]
---

## Summary

droidpod is an MIT-licensed Android app that runs an MCP server on the phone itself, so
an AI agent can read the screen, tap, type, and read or reply to notifications. It is
reached remotely over Tailscale with OAuth, so no PC, root, or USB debugging is needed.
It appeared in the GitHub trends report as new this week (about 470 stars in 7 days;
`date_published` is approximate). The author calls it an early release.

## Key points

- **Install:** download the APK from the repo's GitHub Releases (or scan the QR code in
  the README), grant Accessibility and notification access, and sign in to Tailscale.
  Then add the phone's MCP URL as a remote connector in your MCP client and call the
  `phone_status` tool to test it.
- **Good for:** letting an agent check and test mobile apps, act on notifications (such
  as 2FA prompts or messages), or automate apps that only exist on Android.
- **Risk:** the default exposes the endpoint publicly through Tailscale Funnel, and an
  agent with control can send messages and use any app. The project itself recommends a
  dedicated phone. Prefer a tailnet-only setup.
- About 118 commits, CI and release builds, and an active issue tracker.

## Why it matters

It brings phone control, previously done with adb-based tools tied to a desktop, to any
remote MCP client in one APK.
