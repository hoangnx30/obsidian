---
type: concept
status: active
created: 2026-11-30
updated: 2026-11-30
tags:
  - knowledge-base/personal
  - course/ai-engineer-bootcamp
  - ai/ml/self-supervised
  - ai/nlp
aliases:
  - "Self-supervised learning"
---

# Self-Supervised Learning

> Course map: [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|AI Engineering Study Map]] · Sources: [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope|Source register]]

## Core idea

Construct targets from the data itself instead of asking a human to label every training example. Language-model training is a useful example: text supplies both the context and the expected token. This is often placed within the broader unsupervised family, but “self-supervised” makes the target-construction process explicit.

## Worked example: turn one sentence into training pairs

Take the sentence:

```text
The customer requested a refund
```

For teaching, treat each word as one token. Real tokenizers can split a word into multiple tokens.

| Context supplied to the model | Target token |
|---|---|
| The | customer |
| The customer | requested |
| The customer requested | a |
| The customer requested a | refund |

No annotator needs to write the answer “refund”: it already follows the prefix in the source sentence. The target must remain hidden from the position predicting it. In a causal Transformer this is enforced with a causal attention mask.

Suppose the model assigns probability 0.40 to `refund` at the last row. The loss for that target is $-\ln(0.40)\approx0.916$. Assigning probability 0.80 reduces it to approximately 0.223. Repeating this across many texts trains conditional token prediction.

## A second example: masked prediction

```text
Input:  The customer requested a [MASK]
Target: refund
```

A bidirectional masked model can use visible text on both sides of a masked position. BERT is an example of this pretraining approach and can later be fine-tuned with labeled task data. [Original BERT paper: Devlin et al., 2018](https://arxiv.org/abs/1810.04805).

Causal next-token and masked-token prediction are different objectives; a standard causal generator cannot look at future tokens when predicting the next one. [Language-model training background: Jurafsky and Martin](https://web.stanford.edu/~jurafsky/slp3/).

## Advantages and limitations

| Advantages | Limitations |
|---|---|
| Reuses naturally occurring text without per-example task annotation | Text can contain errors, bias, duplication, and private material |
| Can produce representations reusable across tasks | Predicting likely text does not guarantee factual correctness |
| Separates broad pretraining from task-specific adaptation | Training and data preparation can be expensive |

In our ticket example, a model could learn that “refund” fits common language patterns while still inventing a refund policy that the shop never offered. The training objective rewards the target token, not independently verified truth about the shop.

## What does it improve upon?

Compared with collecting a human answer for every training prefix, target construction makes much larger training corpora practical. It does not remove decisions about data selection, model design, evaluation, or downstream labels.

Compare these three uses of the same sentence:

- **Supervised:** a person labels the whole sentence `billing`.
- **Semi-supervised:** a seed classifier predicts `billing`, and that pseudo-label is used alongside human labels.
- **Self-supervised:** the model predicts `refund` from preceding text.

## Evidence and related notes

The BERT paper supports masked pretraining and downstream fine-tuning; the language-model textbook covers token prediction. Related: [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Semi-Supervised Learning|Semi-Supervised Learning]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/Transformers|Transformers]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/N-Gram Language Models|N-Gram Language Models]].

Lifecycle application: [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Pretraining|Pretraining]] shows token prediction inside a full development process; [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Phases of Building an LLM|Phases of Building an LLM]] connects it to later adaptation.
