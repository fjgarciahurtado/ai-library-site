---
title: "DSPy 3.5.0 release notes"
url: https://github.com/stanfordnlp/dspy/releases/tag/3.5.0
archived:
type: release
author: Stanford NLP (DSPy maintainers)
date_published: 2026-11-10
date_added: 2026-12-06
tags: [frameworks, prompting, open-source]
topics: [frameworks/landscape]
---

## Summary

DSPy 3.5.0 (2026-11-10) finishes the "LM transition" that 3.4 started. It removes the
deprecated LM entry points, makes LiteLLM and the OpenAI Python library optional, and
calls supported providers through its bundled lm15 engine by default. It also moves RLM,
Flex, and GEPA out of experimental and makes ReActV2 the standard `dspy.ReAct`. The
maintainers warn that it "changes prompts, defaults and APIs", so optimised programs
should be re-evaluated after upgrading.

## Key points

- **Legacy LM interfaces removed** (PR #10652). LiteLLM is now optional (PR #10719) and
  still works as a compatibility path. The notes do not name every removed class; see the
  upgrade guide at <https://dspy.ai/current/community/upgrading-to-3-5/>.
- **Smaller and faster to load:** on a default install the package went from about 207
  MiB to 31 MiB and import time from about 1.0 s to 0.5 s (maintainers' figures from a
  development snapshot).
- **Graduated:** RLM, Flex, and GEPA are no longer experimental. ReActV2 becomes
  `dspy.ReAct`, with structured History and a typed `submit` tool; the old name is
  deprecated until 3.6.
- **Sandboxes:** `InterpreterPool` prewarms the RLM and Flex interpreters (cached Deno
  startup plus first run dropped from about 1.6 s to 0.45 s). Tools can return images
  and files, and RLM History can be saved and reloaded.
- **Breaking:** `XMLAdapter` is the default adapter (prompts change even with the same
  Signature), `TwoStepAdapter` is deprecated, `model_type="auto"` is the default for
  routing, disk caches load in restricted mode and store NumPy arrays without pickle, and
  CodeAct, ProgramOfThought, and old Image/Audio aliases are removed.

## Why it matters

DSPy programs tuned on 3.4 may behave differently on 3.5 because the default adapter and
prompts changed. Pin the version, upgrade deliberately, and rerun your evaluations and
optimisers before shipping.
