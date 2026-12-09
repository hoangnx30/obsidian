---
type: concept
status: active
created: 2026-11-30
updated: 2026-11-30
tags:
  - knowledge-base/personal
  - course/ai-engineer-bootcamp
  - ai/nlp/transformer
  - ai/deep-learning
aliases:
  - "Transformer"
  - "Transformer architecture"
---

# Transformers

> Course map: [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|AI Engineering Study Map]] · Sources: [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope|Source register]]

## Core idea

The original Transformer uses attention rather than recurrence to exchange information across sequence positions. Each position has a vector representation; self-attention constructs contextual representations by combining information from allowed positions. The original architecture is an encoder-decoder model for sequence transduction. [Vaswani et al., *Attention Is All You Need*, 2017](https://arxiv.org/abs/1706.03762).

## From tokens to predictions

A simplified decoder-style language model follows this flow:

```text
Text → token IDs → token embeddings + position information
     → repeated attention/MLP blocks → vocabulary logits
     → next-token probabilities
```

Token IDs are lookup indices, not numerical measures of meaning. Position information tells the model about ordering. A block includes attention, a position-wise feedforward network, normalization, and residual connections; details such as normalization placement vary by model. [Architecture walkthrough: The Annotated Transformer](https://nlp.seas.harvard.edu/annotated-transformer/).

## Attention: queries, keys, and values

For each position, learned projections create:

- **Query $Q$:** a vector used to score other positions.
- **Key $K$:** a vector compared with a query.
- **Value $V$:** information to combine using the resulting weights.

These descriptions are intuitions about learned vectors, not literal questions or database keys.

$$\operatorname{Attention}(Q,K,V)=\operatorname{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}+M\right)V$$

$d_k$ is key-vector dimensionality. The mask $M$ excludes disallowed positions; softmax is taken over key positions. A causal mask blocks future positions. Multiple attention heads use separate learned projections. [Original technical definition](https://arxiv.org/html/1706.03762v7).

## Worked example: one query, three positions

Imagine a query processing the final token of:

```text
customer requested refund
```

For transparent arithmetic, use $d_k=1$, query $q=1$, keys $[1,0,2]$, and scalar values $[10,20,30]$. All three positions are allowed for this query.

1. Dot-product scores: $[1,0,2]$.
2. Scaling by $\sqrt{1}$ leaves them unchanged.
3. Softmax weights: approximately $[0.245,0.090,0.665]$.
4. Weighted value: $0.245(10)+0.090(20)+0.665(30)\approx24.20$.

The result is a mixed representation, not a selected output word. More layers and a vocabulary projection are needed to produce next-token probabilities. The values and weights here are invented; no claim is being made about what a trained model actually attends to.

In an encoder, the token `bank` can use surrounding context in “river bank” or “bank loan” to obtain different contextual representations. A causal decoder can only use preceding and current allowed positions.

## Improvement over recurrent models

Self-attention gives distant allowed positions a direct connection within a layer. During training on known sequences, positions can be processed in parallel without the recurrent dependency $h_t\leftarrow h_{t-1}$. This was an important motivation for the original model. It does not mean every task or hardware configuration becomes faster. [Vaswani et al.](https://arxiv.org/abs/1706.03762).

**Training versus generation:** ordinary autoregressive generation still produces a token, appends it, then produces the next. During training, the full sequence is known, but causal masking prevents a position from reading its future targets. Parallel training and sequential generation are compatible. [Textbook overview: Speech and Language Processing](https://web.stanford.edu/~jurafsky/slp3/).

## Main architectural families

| Family | Typical attention access | Example and common use |
|---|---|---|
| Encoder-only | Bidirectional access to visible input | BERT: representations, classification, extraction |
| Decoder-only | Causal self-attention | GPT-style: autoregressive continuation |
| Encoder-decoder | Encoder sees source; decoder uses causal self-attention and cross-attends to source | Original Transformer; T5: input-to-output tasks |

BERT uses masked pretraining; T5 explores a text-to-text framework. These are architecture/objective combinations, not restrictions on every task the architectures can support. [BERT paper](https://arxiv.org/abs/1810.04805), [T5 paper](https://arxiv.org/abs/1910.10683).

## Advantages and limitations

| Advantages | Limitations |
|---|---|
| Direct interaction across allowed context positions | Dense attention computes pairwise scores |
| Parallel processing across training positions | Large models and long sequences can be expensive |
| Reusable representations for many tasks | A context window does not guarantee reliable use of every detail |

For standard dense attention, the score matrix has $T^2$ entries per head for $T$ tokens: 1,000 tokens imply 1 million entries, while 10,000 imply 100 million. This describes the pairwise matrix, not the entire model's cost. Implementations can avoid storing the full matrix, and other attention patterns change the trade-offs. The original paper analyzes dense attention complexity. [Technical source](https://arxiv.org/html/1706.03762v7).

A Transformer is an architecture, not a guarantee of factuality, instruction following, or unlimited memory. It also does not require semi-supervised training: the objective is a separate choice.

## Evidence and related notes

See the original paper, annotated implementation, and model-family papers above. Related: [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/Long Short-Term Memory Networks|LSTMs]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Self-Supervised Learning|Self-Supervised Learning]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/NLP Model Evolution and Comparison|Comparison]].

Development application: [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Model Design|Model Design]] covers context and resource choices; [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Phases of Building an LLM|Phases of Building an LLM]] places the architecture in the complete lifecycle.
