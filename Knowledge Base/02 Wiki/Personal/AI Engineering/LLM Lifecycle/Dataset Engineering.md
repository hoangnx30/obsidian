---
type: concept
status: active
created: 2026-11-30
updated: 2026-11-30
tags:
  - knowledge-base/personal
  - course/ai-engineer-bootcamp
  - ai/llm/lifecycle
  - ai/llm/data
aliases:
  - "LLM Dataset Engineering"
---

# Dataset Engineering

> Course map: [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|AI Engineering Study Map]] · Sources: [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope|Source register]]

## Core idea

Dataset engineering turns source material into documented, usable training and evaluation data. It includes collection, extraction, filtering, deduplication, splitting, formatting, and versioning. It continues through the lifecycle: pretraining text, instruction examples, preference pairs, and held-out tests serve different purposes.

The C4 investigation shows why a corpus needs inspection: sources and filtering can create unexpected content and skew representation. [Dodge et al., 2021](https://arxiv.org/abs/2104.08758).

## Worked example: prepare ParcelPal data

Imagine collecting 100,000 source documents:

| Step | Example action | Remaining documents |
|---|---|---:|
| Collect | Approved policy pages, FAQs, and support text | 100,000 |
| Parse and filter | Remove extraction failures and empty boilerplate | 90,000 |
| Deduplicate | Remove repeated pages and template copies | 70,000 |
| Review sensitive fields | Exclude records that cannot be safely transformed | 65,000 |
| Group and split | Allocate document families/conversations together | 58,500 train; 3,250 dev; 3,250 test |

These are invented counts, not expected filter yields. Removing a name does not necessarily remove all identifying context. Record the source, version, transformation, and grouping key for each retained record.

A duplicate policy page under two URLs should not land in both training and test. A multi-message conversation should stay within one split. If future traffic is the target, prefer a time-based split and inspect overlap across versions. Deduplication research demonstrates that overlap and repeated text can distort evaluation and memorization behavior. [Lee et al., 2021](https://arxiv.org/abs/2107.06499).

## The same source can produce different datasets

A policy paragraph might say:

```text
If delivery is more than 3 days late, ask for the order ID
and escalate to the delivery team. Do not promise compensation.
```

- **Pretraining text:** the raw paragraph becomes token-prediction examples.
- **Supervised fine-tuning:** a delayed-delivery question is paired with a suitable response.
- **Preference data:** two responses are ranked; the one following policy is preferred.
- **Evaluation:** a held-out case checks whether the final model asks for an order ID without promising compensation.

Do not reuse the same case as both a training example and final proof of performance. Similar templates can leak information even when wording differs.

## Tokenization and data mixtures

Count **tokens**, not only documents: ten very long manuals can outweigh thousands of short tickets. If 1,000,000 tokens contain 700,000 English and 300,000 Vietnamese tokens, the token mixture is 70%/30%, regardless of document counts. A tokenizer that uses more pieces for one language changes how much content fits in a fixed context window.

Dataset choices and tokenizer/model choices should be coordinated. LLaMA provides a concrete published example of pretraining sources, mixture, and tokenizer design. [Technical report](https://arxiv.org/html/2302.13971v1).

## Advantages, limitations, and improvement

| Benefit of engineering the dataset | Trade-off or failure mode |
|---|---|
| Deduplication avoids repeated exposure and helps protect evaluation splits | Aggressive matching may remove legitimate variants |
| Filtering removes broken or irrelevant text | Filtering can suppress useful language or minority perspectives |
| Balanced sampling can improve coverage of important cases | Oversampling narrow templates can encourage memorization |
| Versioning makes comparisons traceable | It requires storage, metadata, and maintenance |

The improvement over “just collect more text” is control over what changes between experiments. More retained data is not automatically better data.

## Deliverable and handoff

Produce a dataset manifest: source/version, intended use, document/token counts, cleaning rules, split strategy, duplicate checks, format samples, and known gaps. The next stages need to know exactly which dataset version they consume.

## Evidence and related notes

Sources above accessed 2026-11-30; pipeline counts are hypothetical. Related: [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Model Design|Model Design]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Pretraining|Pretraining]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Final Testing and Evaluation|Final Testing and Evaluation]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Phases of Building an LLM|Lifecycle Map]].
