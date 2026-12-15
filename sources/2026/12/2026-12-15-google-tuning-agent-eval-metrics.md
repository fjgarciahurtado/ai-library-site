---
title: "Tuning evaluation metrics to your agent's domain (Google Developers Blog)"
url: https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/
archived:
type: article
author: Google
date_published: 2026-12-14
date_added: 2026-12-15
tags: [google, evals, agents, skills]
topics: [practices/evals]
---

## Summary

A hands-on guide (2026-12-14) to building domain-specific evaluation metrics for agents
on Google's Gemini Enterprise Agent Platform Evaluation Service. It argues that built-in
AutoRaters are good for triage but too generic to guide fixes, and shows how to write
deterministic code checks and step-based LLM judges, calibrate them against human labels,
and register the approved ones as shared metrics. The example is the ADK
travel-concierge sample agent.

## Key points

- **Setup:** `pip install --upgrade 'google-cloud-aiplatform[evaluation]>=2.8.0,<3'`, a
  project with `aiplatform.googleapis.com` enabled, and `roles/aiplatform.user`.
- **Skill:** `npx skills add google/skills`, then choose
  `agent-platform-autorater-customization` to have a coding agent draft the metrics.
- **Metric types:** `CodeExecutionMetric` (Python checks over the trace) and
  `StepBasedLLMMetric` (a judge applied to specific steps), here with
  `gemini-4-hydrogen` as the judge and `sampling_count: 3`.
- **Method:** define "good" first; use the simplest grader that works; calibrate judges
  with human Agree/Disagree labels; track failures caught and passes kept separately
  rather than overall agreement.
- **Reported results (Google's own, small sample):** tuned checks flipped verdicts on 1
  of 24 sessions across repeat runs, against 7 for the built-in AutoRater; the agent's
  pass rate rose from 21% to 72% after four prompt fixes.
- **Limit:** the AQuA production-diagnosis tool cannot yet read registered
  `StepBasedLLMMetric` resources; publish them manually with
  `agents-cli aqua metrics publish`.

## Why it matters

It gives a concrete, vendor-documented recipe for the step most agent eval efforts skip:
checking that the judge itself agrees with people before trusting its scores.
