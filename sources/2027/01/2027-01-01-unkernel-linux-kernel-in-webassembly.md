---
title: "unkernel: a real Linux kernel compiled to WebAssembly"
url: https://github.com/pithings/unkernel
archived:
type: repo
author: Pooya Parsa (pithings)
date_published: 2026-12-31
date_added: 2027-01-01
tags: [coding-agents, security, open-source, cli]
topics: [tooling/coding-agents]
---

## Summary

unkernel builds Linux 7.x as a single WebAssembly module with a real MMU, and boots an
Alpine or Debian shell in Node or a browser in under a second. User programs run on an
emulated aarch64 CPU. It came to the library through
[Simon Willison's post of 2026-12-31](https://simonwillison.net/2026/Dec/31/unkernel/),
which contrasts it with whole-machine emulators such as v86. The date above is that post;
the repo itself is older (546 commits, about 8,100 stars).

## Key points

- **Try it:** `npx unkernel` boots Alpine (Ctrl-] quits). Useful flags:
  `--distro debian`, `--mount .:/work` to share the current folder, and
  `--run 'uname -a'` to run one command and exit.
- **From code:** `npm install unkernel`, then `createKernel()` and `vm.exec()` or
  `spawn()`. A `policyBackend()` can allow-list outbound network traffic. Simon also
  mentions an `unkernel-rs` Python and Rust package that runs Linux micro-VMs on
  Wasmtime.
- **Agent use:** it is not marketed as an agent sandbox, but the images include `claude`
  and `opencode` shims that download the current release on first use
  (`KW_CLAUDE_VERSION` pins a version). Together with folder mounts and egress
  allow-listing, that makes it a candidate for running a coding agent in a throwaway
  Linux without Docker or a VM.
- **Licence:** kernel and most files GPL-2.0; the JavaScript SDK and web page are MIT;
  the npm package is "MIT AND GPL-2.0-only".
- **Caveats (2027-01-01):** no version number on the README, worker mode is
  experimental, `stop()` does not shut the guest down cleanly (use `poweroff`), and
  emulation makes it slower than native containers. Isolation strength has not been
  independently reviewed.

## Why it matters

Sandboxing coding agents usually means Docker, a VM, or a vendor's cloud. A Linux that
starts in a second from `npx`, with mounts and network allow-lists, is a much lighter
option for running untrusted commands locally, if its isolation holds up.
