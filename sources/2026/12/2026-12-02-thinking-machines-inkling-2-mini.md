---
title: "Introducing Inkling 2 Mini"
url: https://thinkingmachines.ai/news/inkling-2-mini/
archived:
type: release
author: Thinking Machines Lab
date_published: 2026-11-20
date_added: 2026-12-02
tags: [open-source, llm, transformers, multimodal, other-provider]
topics: [models/open-weight]
---

## Summary

Thinking Machines Lab announced Inkling 2 Mini on 2026-11-20 and released it with open
weights the same day. It is a looped mixture-of-experts model that takes text and image
input. The Hugging Face card
([thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini))
lists the licence as Apache 2.0, with a separate Model Acceptable Use Policy attached.

## Key points

- **Size:** 26.4B total parameters and 3.4B active. Each extra pass through the looped
  layers adds about 1.0B effective active parameters, so three passes give about 5.4B per
  token. The checkpoint is about 20 GB, in mixed NVFP4 and MXFP8 precision.
- **Context and modalities:** up to 1M tokens of context, according to the model card;
  the blog post gives no figure. It takes text and image input and produces text only.
- **Licence:** Apache 2.0 in both the Hugging Face metadata and the card. The card also
  links a
  [Model Acceptable Use Policy](https://thinkingmachines.ai/model-acceptable-use-policy/)
  (updated 2026-07-15) that sets conditions on using the weights. It bans weapons, malware,
  and attacks on critical infrastructure, bars automated decisions that affect people's
  rights, and requires telling end users about known limitations. The card does not
  explain how the AUP relates to the Apache 2.0 grant.
- **Release date:** the card states 2026-11-20, which matches the announcement.
- **Run it locally:** `ollama run inkling-2-mini`. Tags include `26b-a5b`,
  `26b-a5b-nvfp4` (MLX), and `26b-a5b-iq4_NL`, and Ollama lists vision, tools, and
  thinking.
- A companion research checkpoint, `TML-d24-varloop-research`, was published alongside
  it. It was not read for this note.

## Why it matters

Inkling 2 Mini is one of the first permissively licensed looped transformers. It
activates only a few billion parameters per token but can spend more compute through
extra passes, which makes it practical on a single workstation or a Mac. The extra AUP
means "Apache 2.0" here does not mean the weights come with no conditions.
