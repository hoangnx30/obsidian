---
type: concept
status: active
created: 2026-11-30
updated: 2026-11-30
tags:
  - knowledge-base/personal
  - course/ai-engineer-bootcamp
  - ai/llm/lifecycle
  - ai/llm/model-design
aliases:
  - "LLM Model Design"
---

# Model Design

> Course map: [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|AI Engineering Study Map]] · Sources: [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope|Source register]]

## Core idea

Choose or specify the model that will learn from the data. This includes architecture family, model size, context length, tokenizer compatibility, and resource requirements. Selecting an existing checkpoint is also a design decision; an application team need not invent a new architecture.

The original Transformer describes an attention-based encoder-decoder. Decoder-only causal models are another common design for text continuation. See [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/Transformers|Transformers]] for mechanisms and architectural families.

## Worked example: choose a ParcelPal starting point

The assistant should read a support ticket and supplied policy, then return a category and draft response.

| Decision | Illustrative choice | Why it matters |
|---|---|---|
| Objective | Generate structured responses | An output sequence is needed, not only a class |
| Starting model | Existing instruction-tuned causal Transformer | Reuse language and instruction-following capability |
| Size | Compare two available size variants | Measure task quality against memory and latency |
| Context budget | 4,096 tokens | Must fit prompt, policy, ticket, and generated answer |
| Tokenizer | Use the checkpoint's tokenizer and chat format | Vocabulary and embeddings must remain compatible |
| Adaptation | Start with a prompt baseline; consider fine-tuning if needed | Establish whether weight updates solve a real gap |

These are example planning choices, not product or model recommendations.

A token budget might be:

```text
Instructions and formatting: 300 tokens
Supplied policy:            1,800 tokens
Ticket/history:             900 tokens
Reserved output:            500 tokens
Total:                     3,500 tokens
Remaining margin:            596 tokens
```

This is only a budgeting example; actual tokenization and special tokens must be counted. A stated context limit also does not guarantee equally good performance at every position.

## Memory arithmetic: parameters are only one component

For a hypothetical 1-billion-parameter model with every weight stored in 2 bytes:

$$10^9\times2=2\times10^9\text{ bytes}\approx2.0\text{ GB}\approx1.86\text{ GiB}$$

That is **weight storage only**. Training also needs gradients, optimizer state, activations, and other overhead. Inference can need substantial key/value cache memory. A model whose weights fit in memory may still fail to run with the desired batch or context size.

## Advantages and limitations of common choices

| Choice | Benefit | Cost or limitation |
|---|---|---|
| Larger model | May offer more useful capacity | More storage and computation; gains must be measured |
| Longer context | Fits more source material | Higher processing/cache costs; relevance still matters |
| Smaller existing model | Faster experimentation | May have a lower task-quality ceiling |
| Custom architecture/tokenizer | More control over design | Greater training and compatibility burden |

For training from scratch, size and token budget should be considered together. Chinchilla studied compute-optimal trade-offs and found that increasing model size without enough training tokens can be inefficient under its setting. That result is evidence for joint planning, not a universal formula for every deployment. [Hoffmann et al., 2022](https://arxiv.org/abs/2203.15556).

## What improves over the previous phase?

Dataset engineering determines the learning material. Model design determines how that material can be represented and processed. Neither replaces the other: if Vietnamese text consumes too many tokens, revisit tokenizer and corpus choices together. LLaMA's report illustrates coordinated architecture, tokenizer, and training decisions. [LLaMA](https://arxiv.org/html/2302.13971v1).

## Deliverable and evidence

Create a model specification or selection record with checkpoint/tokenizer versions, architecture, context budget, estimated resources, baseline results, and rationale. Sources above accessed 2026-11-30; numerical budgets are hypothetical.

Related: [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Dataset Engineering|Dataset Engineering]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Pretraining|Pretraining]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Fine-Tuning|Fine-Tuning]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Phases of Building an LLM|Lifecycle Map]].
