---
type: concept
status: active
created: 2026-11-30
updated: 2026-11-30
tags:
  - knowledge-base/personal
  - course/ai-engineer-bootcamp
  - ai/nlp/lstm
  - ai/nlp/rnn
  - ai/deep-learning
aliases:
  - "LSTM"
  - "LSTMs"
  - "Long Short-Term Memory"
---

# Long Short-Term Memory Networks

> Course map: [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|AI Engineering Study Map]] · Sources: [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope|Source register]]

## Core idea

A Long Short-Term Memory network is a gated RNN. It maintains a **cell state** $c_t$ as well as a **hidden state** $h_t$. Gates regulate retention, writing, and output, helping preserve useful information across steps. It is not unlimited memory and does not eliminate every gradient problem. [LSTM background and equations: Deep Learning, Chapter 10, §10.10](https://www.deeplearningbook.org/contents/rnn.html).

## The gates

A common LSTM formulation without peephole connections uses:

$$f_t=\sigma(W_f[h_{t-1};x_t]+b_f)$$
$$i_t=\sigma(W_i[h_{t-1};x_t]+b_i)$$
$$\tilde c_t=\tanh(W_c[h_{t-1};x_t]+b_c)$$
$$o_t=\sigma(W_o[h_{t-1};x_t]+b_o)$$
$$c_t=f_t\odot c_{t-1}+i_t\odot\tilde c_t$$
$$h_t=o_t\odot\tanh(c_t)$$

- $f_t$: **forget gate**, how much previous cell content to retain.
- $i_t$: **input gate**, how much candidate content to write.
- $\tilde c_t$: candidate cell content.
- $o_t$: **output gate**, how much transformed cell content to expose.
- $\sigma$: sigmoid, producing values between 0 and 1.
- $\odot$: elementwise multiplication; $[h;x]$ means vector concatenation.

The gates are learned numerical functions, not hand-coded decisions about which words are important.

## Worked example: preserve one memory coordinate

Assume one cell coordinate currently has $c_{t-1}=0.8$. At an irrelevant intervening word, suppose the learned gates output:

```text
forget gate f = 0.95
input gate  i = 0.10
candidate   c̃ = 0.20
output gate o = 0.70
```

Then:

$$c_t=0.95(0.8)+0.10(0.20)=0.78$$
$$h_t=0.70\tanh(0.78)\approx0.457$$

The cell retains much of the old value while exposing only part of its transformed value. When a new clause changes the topic, values such as $f=0.10$, $i=0.90$, and $\tilde c=-0.60$ would instead give:

$$c_{t+1}=0.10(0.78)+0.90(-0.60)=-0.462$$

This illustrates selective retention and replacement. It does not imply that one actual LSTM coordinate corresponds cleanly to “topic” or “country.”

## Improvement over vanilla RNNs

Consider remembering a subject across a long clause before predicting a verb. A vanilla RNN repeatedly transforms its state; an LSTM has an additive cell-state update controlled by gates. Along the direct cell-state path, retention near 1 helps information persist. As a simplified illustration, $0.99^{20}\approx0.818$, compared with $0.5^{20}\approx0.000000954$. Actual gradients include additional paths and gate dependencies. [Sequence-modeling reference](https://www.deeplearningbook.org/contents/rnn.html).

## Advantages and limitations

| Advantages | Limitations |
|---|---|
| Often handles longer dependencies better than vanilla RNNs | Still processes recurrent states sequentially |
| Can retain and update state in streaming settings | Multiple gates add parameters and computation |
| Controls writing, retention, and exposed state separately | Finite state still compresses history; retention is imperfect |

## What improves next?

Attention lets a model access representations at multiple positions instead of depending solely on one accumulated summary. Attention was used with recurrent encoder-decoder models before Transformers. [Bahdanau, Cho, and Bengio](https://arxiv.org/abs/1409.0473). [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/Transformers|Transformers]] make attention central and remove recurrence from the original architecture.

## Evidence and related notes

The textbook provides the technical LSTM account; the original translation paper explains the attention bridge. Related: [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/Recurrent Neural Networks|RNNs]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/NLP Model Evolution and Comparison|Comparison]].
