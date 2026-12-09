---
type: concept
status: active
created: 2026-11-30
updated: 2026-11-30
tags:
  - knowledge-base/personal
  - course/ai-engineer-bootcamp
  - ai/llm/lifecycle
  - ai/llm/pretraining
  - ai/ml/self-supervised
aliases:
  - "Pre-training"
  - "Pre Training"
  - "LLM Pretraining"
---

# Pretraining

> Course map: [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|AI Engineering Study Map]] · Sources: [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope|Source register]]

## Core idea

Pretraining learns broad patterns before more specific adaptation. For a causal language model, a common objective is predicting the next token from previous tokens. The targets come from the text itself: [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Self-Supervised Learning|self-supervised learning]]. Not all pretraining uses the same objective; masked prediction is another example.

A pretrained **base model** has learned continuation patterns. It is not automatically an instruction-following assistant. LLaMA describes a concrete base-model training setup; its instruction adaptation is discussed separately. [LLaMA report](https://arxiv.org/abs/2302.13971).

## Worked example: one causal training sequence

Suppose the training text is:

```text
The parcel arrived late
```

Treat words as tokens for teaching:

| Context at a prediction position | Target |
|---|---|
| The | parcel |
| The parcel | arrived |
| The parcel arrived | late |

If the target probabilities are 0.50, 0.25, and 0.80, mean token loss using natural logarithms is:

$$L=-\frac{\ln(0.50)+\ln(0.25)+\ln(0.80)}3\approx0.768$$

Perplexity for these positions is $e^{0.768}\approx2.154$. In training, gradients change the weights to reduce the loss. A causal mask prevents each prediction from reading its target or future positions. The shifted input/target arrays can still be processed in parallel during training. See [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/Transformers|Transformers]] and [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/NLP Model Evolution and Comparison|language-model evaluation]].

## A run is more than repeating sentences

An illustrative training loop loads token batches, computes loss, backpropagates, applies optimizer updates, periodically evaluates held-out loss, and saves checkpoints. Checkpoints should record enough training state to resume and enough metadata to identify the data and configuration. The model's task remains token prediction, even when training texts discuss many different topics.

In a toy run with 2,048 tokens per sequence and an effective batch of 32 sequences, one update processes 65,536 token positions before accounting for masks or padding. At 1,000 updates, that is 65,536,000 processed positions. It is not necessarily that many **unique** tokens: repeated epochs revisit the same material.

## Pretraining from scratch versus continued pretraining

| Route | Starting point | Typical purpose |
|---|---|---|
| From scratch | Newly initialized weights | Learn a base model from a selected corpus |
| Continued pretraining | Existing checkpoint | Adapt token-prediction behavior to additional text |
| Supervised instruction fine-tuning | Existing checkpoint plus desired responses | Teach how to respond to instructions |

Continued pretraining can be a domain-adaptation step after an earlier broad training run. Teams vary in how they classify it under lifecycle terminology. Name both the starting checkpoint and objective to avoid ambiguity.

## Advantages, limitations, and improvement

Pretraining turns a model specification into learned parameters reusable for later tasks. Reusing an existing base can avoid repeating that broad training effort. Limitations include compute cost, data-quality dependence, memorization, and the gap between predicting text and satisfying a user's intent. More parameters alone do not ensure better instruction following. [InstructGPT motivation](https://arxiv.org/abs/2203.02155).

For ParcelPal, broad pretraining is usually work inherited from a selected model. A collection of shop tickets can support adaptation, but it should not be assumed sufficient for training a generally capable LLM from scratch.

## Evidence and handoff

Sources above accessed 2026-11-30. Arithmetic is hypothetical. Handoff: versioned base checkpoint, tokenizer/configuration, dataset version, training history, and held-out loss diagnostics. Next: [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Preliminary Evaluation|Preliminary Evaluation]]. Map: [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Phases of Building an LLM|Phases of Building an LLM]].
