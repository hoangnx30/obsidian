---
type: concept
status: active
created: 2026-11-30
updated: 2026-11-30
tags:
  - knowledge-base/personal
  - course/ai-engineer-bootcamp
  - ai/nlp/rnn
  - ai/deep-learning
aliases:
  - "RNN"
  - "RNNs"
  - "Vanilla RNN"
---

# Recurrent Neural Networks

> Course map: [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|AI Engineering Study Map]] · Sources: [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope|Source register]]

## Core idea

A recurrent neural network processes a sequence by repeatedly updating a hidden state. The same learned parameters are reused across positions. In these notes, **vanilla RNN** means a simple recurrent cell; LSTMs also belong to the broader RNN family. [Background: Deep Learning, Chapter 10](https://www.deeplearningbook.org/contents/rnn.html).

A simple cell is:

$$h_t=\tanh(W_xx_t+W_hh_{t-1}+b)$$

Here $x_t$ is the current token's numerical representation, $h_{t-1}$ is the previous state, and $h_t$ is the updated state. An output layer can convert $h_t$ into next-token probabilities.

## Worked example: watch a state change

Use a scalar state and invented scalar token representations purely for arithmetic:

```text
x("I") = 0.2
x("like") = 0.8
x("tea") = 0.5
W_x = 1.0, W_h = 0.5, b = 0, h_0 = 0
```

| Step | Calculation | State |
|---|---|---:|
| Read `I` | $\tanh(0.2+0.5\times0)$ | 0.197 |
| Read `like` | $\tanh(0.8+0.5\times0.197)$ | 0.716 |
| Read `tea` | $\tanh(0.5+0.5\times0.716)$ | 0.695 |

The third state depends on the third token and a transformed summary of previous tokens. It is not a stored transcript of all three words. Real networks use vector embeddings and vector states; these scalar values are not semantic coordinates.

For language modeling, the state after `I like` predicts the next token. For sentence classification, the final state can feed a category classifier. The architecture supports both tasks, but their targets differ.

## Improvement over n-gram models

There is no hard $n-1$ context cutoff in the recurrence. Earlier information can influence later states, and shared learned representations can support generalization across sequences. However, the model compresses history into its state, and learning distant dependencies is difficult. [Parameter sharing and sequence modeling: Chapter 10](https://www.deeplearningbook.org/contents/rnn.html).

## Why vanilla RNNs struggle with distant context

Training uses **backpropagation through time**. Repeated derivative products can shrink or grow, producing vanishing or exploding gradients. [Long-term dependency discussion: Chapter 10](https://www.deeplearningbook.org/contents/rnn.html).

To picture the shrinking case, imagine each of 20 backward steps multiplies a signal by 0.5. Its scale becomes $0.5^{20}\approx0.000000954$. At 1.5 per step it becomes $1.5^{20}\approx3325$. Real gradients involve matrices and nonlinearities; these scalar products are only an intuition.

## Advantages and limitations

| Advantages | Limitations |
|---|---|
| Natural fit for ordered, variable-length sequences | State updates depend sequentially on previous states |
| Shared weights across time | A finite state can lose useful details |
| Can update incrementally as new input arrives | Distant dependencies can be hard to train |

Gradient clipping can limit exploding gradients; it does not by itself solve vanishing gradients. Truncated backpropagation limits training history even though inference can keep updating the recurrent state.

## What improves next?

[[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/Long Short-Term Memory Networks|LSTMs]] introduce a gated cell state to provide a more favorable path for carrying information and gradients. They improve retention, while retaining recurrent processing.

## Evidence and related notes

Evidence: the linked sequence-modeling chapter. Related: [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/N-Gram Language Models|N-Grams]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Deep Learning|Deep Learning]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/NLP Model Evolution and Comparison|Comparison]].
