---
type: concept
status: active
created: 2026-11-30
updated: 2026-11-30
tags:
  - knowledge-base/personal
  - course/ai-engineer-bootcamp
  - ai/nlp/ngram
aliases:
  - "N-Gram"
  - "N-Grams"
  - "N-gram language model"
---

# N-Gram Language Models

> Course map: [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|AI Engineering Study Map]] · Sources: [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope|Source register]]

## Core idea

An **n-gram** is a contiguous sequence of $n$ tokens. An n-gram language model approximates the next-token probability using only the preceding $n-1$ tokens. This is a fixed-context assumption; a bigram predicts from one preceding token, not two. [Definition and estimation: Jurafsky and Martin, N-gram Language Models](https://web.stanford.edu/~jurafsky/slp3/3.pdf).

| Model | Example unit | Context for predicting the last token |
|---|---|---|
| Unigram | `refund` | None |
| Bigram | `a refund` | `a` |
| Trigram | `requested a refund` | `requested a` |

For simplicity, use words as tokens here. Character and subword n-grams are also possible.

## Worked example: count continuations

Our invented training corpus contains:

```text
I like tea
I like coffee
I like tea
You like coffee
```

Ignore sentence boundaries for the conditional calculation after `like`. We observe four continuations:

```text
Count(like, tea)    = 2
Count(like, coffee) = 2
Total continuations after like = 4
```

Thus the unsmoothed bigram estimate is:

$$P(\text{tea}\mid\text{like})=2/4=0.5$$

The trigram model distinguishes `I like` from `You like`:

$$P(\text{tea}\mid\text{I like})=2/3$$
$$P(\text{coffee}\mid\text{I like})=1/3$$

It uses more context, but needs enough occurrences of that specific context.

## The zero-probability problem

`juice` never follows `like`, so the unsmoothed estimate gives it probability zero. That makes any scored sentence containing that transition have zero probability.

For a teaching example, restrict the allowed next-token vocabulary to `{tea, coffee, juice}`. Add-one smoothing gives:

$$P(\text{juice}\mid\text{like})=\frac{0+1}{4+3}=1/7$$

Tea and coffee each get $3/7$; all three probabilities sum to 1. This is a toy illustration, not a recommendation that add-one smoothing is the best language-model estimator. Backoff, interpolation, and more effective smoothing address sparse counts. For complete sentence probabilities, include beginning/end markers and use a consistently defined vocabulary. [Textbook treatment](https://web.stanford.edu/~jurafsky/slp3/3.pdf).

## Advantages and limitations

| Advantages | Limitations |
|---|---|
| Counts and probabilities are easy to inspect | Fixed context discards earlier information |
| Lightweight baseline for a narrow domain | Longer n-grams have sparse counts |
| Simple training without backpropagation | Unseen contexts need smoothing or fallback |

Example of lost context:

```text
I grew up in Vietnam. After several sentences about my travels,
my first language is ___
```

A trigram only sees `language is`. It cannot condition directly on `Vietnam` because that word is outside its two-token context.

## What improves next?

Increasing $n$ improves access to nearby context but worsens sparsity. [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/Recurrent Neural Networks|RNNs]] replace the count table with learned representations and a recurrent state. They can generalize across related contexts, but introduce optimization and memory challenges.

N-grams used as **features** are distinct from n-gram **language models**. A supervised classifier might use bigram features such as `not happy`; the feature choice does not make its training unsupervised.

## Evidence and related notes

Evidence: linked textbook chapter. Related: [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/NLP Model Evolution and Comparison|Evolution and Comparison]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Self-Supervised Learning|Self-Supervised Learning]].
