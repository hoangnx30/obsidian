---
type: concept
status: active
created: 2026-11-30
updated: 2026-11-30
tags:
  - knowledge-base/personal
  - course/ai-engineer-bootcamp
  - ai/deep-learning
aliases:
  - "Deep learning"
---

# Deep Learning

> Course map: [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|AI Engineering Study Map]] · Sources: [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope|Source register]]

## Core idea

Deep learning uses neural networks with multiple learned processing layers. A major benefit is learning useful intermediate representations instead of requiring all useful features to be manually specified. It belongs within machine learning and can be used with supervised, self-supervised, unsupervised, semi-supervised, or reinforcement objectives. [Representation-learning background: Goodfellow, Bengio, and Courville, Chapter 15](https://www.deeplearningbook.org/contents/representation.html).

## Worked example: a tiny ticket classifier

Represent a ticket by two binary indicators:

```text
x1 = 1 if it mentions a payment term
x2 = 1 if it mentions a delivery term
```

Take this small illustrative network with a ReLU hidden layer:

$$h_1=\max(0,2x_1-x_2),\qquad h_2=\max(0,-x_1+2x_2)$$

The output logits are $z_{\text{billing}}=h_1$ and $z_{\text{delivery}}=h_2$.

For a payment-only ticket, $x=(1,0)$:

1. Hidden activations: $h=(2,0)$.
2. Output logits: $z=(2,0)$.
3. Softmax billing probability: $e^2/(e^2+e^0)\approx0.881$.
4. If the correct label is billing, loss is $-\ln(0.881)\approx0.127$.

These weights are hand-picked to make the arithmetic visible. A trained network learns weights from data. This one-hidden-layer network illustrates the building block; a deep model composes more layers. Without nonlinearities, stacking affine layers is equivalent to a single affine transformation. [Network and nonlinear-layer foundations: Chapter 6](https://www.deeplearningbook.org/contents/mlp.html).

## How learning changes the weights

A training iteration typically performs:

1. **Forward pass:** compute predictions.
2. **Loss:** measure disagreement with the training target.
3. **Backpropagation:** compute loss gradients through the layers.
4. **Optimizer step:** update weights, for example $w\leftarrow w-\eta\frac{\partial L}{\partial w}$.

If $w=0.50$, learning rate $\eta=0.10$, and gradient is $-0.40$, the update gives $w=0.54$. Training uses many such updates; inference usually uses fixed learned weights. [Optimization background: Chapter 8](https://www.deeplearningbook.org/contents/optimization.html).

## What improves over manual features?

Our tiny classifier still depends on manually chosen indicators. A text network could instead learn representations from token embeddings, and a vision network could learn from pixels. The promise is less dependence on manually anticipating every useful feature. Data preparation and architectural choices still matter. A learned representation can also encode irrelevant patterns.

## Advantages and limitations

| Advantages | Limitations |
|---|---|
| Flexible representations for complex inputs | Training can require substantial data and computation |
| Pretrained representations can be reused | Decisions can be hard to interpret |
| The same family supports many objectives | Large models can overfit or learn shortcuts |

For example, a ticket classifier might learn that a particular signature predicts billing because one employee handled billing tickets in training. When staffing changes, that shortcut fails. Regularization, early stopping, and representative held-out evaluation help assess generalization; none guarantees it. [Regularization: Chapter 7](https://www.deeplearningbook.org/contents/regularization.html).

## Architecture versus training signal

| Model | Possible training objective |
|---|---|
| Multi-layer text classifier | Supervised category prediction |
| Transformer language model | Self-supervised next-token prediction |
| Autoencoder | Reconstruct an input from a learned representation |
| Neural robot controller | Reinforcement learning from return |

## Evidence and related notes

Evidence: linked chapters of *Deep Learning* (2016). Related: [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/Recurrent Neural Networks|RNNs]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/Long Short-Term Memory Networks|LSTMs]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/Transformers|Transformers]].

Architecture extension: [[Knowledge Base/02 Wiki/Personal/AI Engineering/Neural Network Architectures/Convolutional Neural Networks|Convolutional Neural Networks]] explains shared local filters and their parameter advantage. For an end-to-end training workflow, see [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Phases of Building an LLM|Phases of Building an LLM]].
