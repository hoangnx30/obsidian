---
type: concept
status: active
created: 2026-11-30
updated: 2026-11-30
tags:
  - knowledge-base/personal
  - course/ai-engineer-bootcamp
  - ai/llm/lifecycle
  - ai/llm/evaluation
aliases:
  - "Final Testing Evaluation"
  - "Final LLM Evaluation"
---

# Final Testing and Evaluation

> Course map: [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|AI Engineering Study Map]] · Sources: [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope|Source register]]

## Core idea

Evaluate a frozen candidate against requirements using held-out cases and reproducible settings. **Evaluation** measures quality; **testing** checks expected behaviors and constraints. They overlap. Final evaluation provides evidence for a decision; it cannot prove correctness on every future input.

An evaluation plan should cover multiple relevant scenarios and metrics rather than rely on a single leaderboard score. HELM formalizes broad scenario and multi-metric evaluation. [Liang et al., 2022](https://arxiv.org/abs/2211.09110).

## Worked example: ParcelPal's final report

Before running the final set, freeze the model/adapter, tokenizer, prompt, retrieval setup if any, generation settings, and scoring rubric. Define thresholds ahead of time so the decision is not adjusted to fit the observed result.

Imagine these results on 300 held-out cases:

| Check | Example result | Interpretation |
|---|---:|---|
| JSON parses and matches required schema | 291/300 = 97% | Nine outputs fail the format check |
| Correct ticket category | 276/300 = 92% | Twenty-four categories are wrong |
| Policy-supported response under review rubric | 264/300 = 88% | Thirty-six responses fail that rubric |
| English category accuracy | 190/200 = 95% | Better on this language slice |
| Vietnamese category accuracy | 86/100 = 86% | Overall accuracy hides a language gap |

The English/Vietnamese correct counts sum to 276. These are separate checks on the same cases: do not add error counts across metrics because failures may overlap. The numbers are hypothetical.

If the predeclared requirements are at least 98% valid JSON, 90% policy-supported responses, and 90% category accuracy in **each** language, this candidate fails the example requirements despite 92% overall category accuracy.

## Measure the application as well as the model

A deployed response may depend on prompt formatting, retrieved policy, external tools, and output parsing. A model can follow supplied evidence while the retrieval system supplies the wrong document. Conversely, correct retrieval does not guarantee a supported answer.

For this example, measure:

- Model/task quality and important slices such as language and ticket category.
- End-to-end policy grounding and handling of missing information.
- Format/schema compliance and tool-failure behavior where relevant.
- Latency, throughput, and cost under a specified workload.

For example, p95 latency means 95% of measured requests complete at or below that latency in that workload. Record input/output lengths, concurrency, hardware, and whether retrieval time is included; otherwise a latency comparison may be misleading.

## Human and automatic scoring

Use exact checks for parseability and a clear rubric for response quality. For a policy-response rubric, specify whether the answer must ask for an order ID, whether unsupported compensation is a failure, and how to score partial compliance. Review disputed cases. A model-based judge can help scale scoring, but its judgments should be checked against human-reviewed cases rather than assumed correct.

## Advantages, limitations, and improvement

Final testing supplies a less development-biased estimate than repeatedly reused validation results. It costs time and annotation, covers only sampled situations, and may be contaminated by training overlap. A zero-failure result in a small sample is not proof of zero risk.

If the final result triggers a model change, record the finding as development feedback and use fresh held-out material for the next independent final estimate. After release, monitor changing traffic and new failure patterns: “final” describes the current candidate, not the end of learning about the system.

## Evidence and handoff

Source above accessed 2026-11-30; the report, thresholds, and ParcelPal workflow are authored examples. Handoff: frozen configuration, dataset/split version, scoring rules, results by slice, failure examples, uncertainties, and the requirement-based decision.

Related: [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Preliminary Evaluation|Preliminary Evaluation]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Fine-Tuning|Fine-Tuning]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Phases of Building an LLM|Lifecycle Map]].
