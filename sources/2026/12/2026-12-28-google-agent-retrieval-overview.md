---
title: "Agent Retrieval (formerly Vector Search 2.0) overview"
url: https://docs.cloud.google.com/vertex-ai/docs/vector-search-2/overview
archived:
type: docs
author: Google Cloud
date_published: 2026-03-05
date_added: 2026-12-28
tags: [google, rag, embeddings]
topics: [fundamentals/rag]
---

## Summary

Google's documentation for Agent Retrieval, the renamed Vector Search 2.0 on Gemini
Enterprise Agent Platform. The base product has been generally available since
2026-03-05 (per the Vertex AI release notes), lists 12 regions, and publishes pricing.
The page does not mention the managed ingestion or `SearchDocuments` features that
entered preview on 2026-11-24.

## Key points

- **Launch stage:** GA for the core service since 2026-03-05 ("Vector Search 2.0 is
  generally available", Vertex AI release notes). The overview page itself shows no
  launch-stage label.
- **Regions (checked 2026-12-28):** asia-east1, asia-northeast1, asia-southeast1,
  europe-north1, europe-west2, europe-west3, europe-west4, us-central1, us-east1,
  us-east4, us-west1, us-west4.
- **Pricing:** usage-based for small workloads or resource-based for tuned performance;
  Google says a minimal setup costs under $100 a month. Details are on the Gemini
  Enterprise Agent Platform pricing page (Agent Retrieval section).
- **Getting started:** quickstart notebook `embeddings/vector-search-2-intro.ipynb` in
  `GoogleCloudPlatform/generative-ai`.
- **Not covered:** the page does not mention `SearchDocuments`, managed ingestion, or
  the API version, and the Vertex AI release notes from 2026-02 to 2026-12-14 have no
  entry for them.

## Why it matters

It separates two things the library had treated together: the core vector store is GA
and widely available, while the November managed-ingestion features are a preview
layer whose status Google's docs do not yet state.
