---
type: personal-topic
status: active
created: 2026-11-30
updated: 2026-11-30
tags:
  - knowledge-base/personal
  - course/ai-engineer-bootcamp
  - study/practice
  - ai/ml
  - ai/nlp
---

# Practice and Recall

> Course map: [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|AI Engineering Study Map]] · Sources: [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope|Source register]]

## Exercise 1: identify the training signal

For each scenario, name the paradigm and explain where the feedback comes from.

1. Train on 5,000 tickets already labeled by support staff.
2. Group 20,000 unlabeled tickets to discover recurring topics.
3. Train on 300 human-labeled tickets plus confident pseudo-labels from 9,700 unlabeled tickets.
4. Predict each next token in historical ticket text.
5. A simulator rewards a robot for successful deliveries and penalizes collisions.
6. Use a multi-layer neural network for scenario 1.

> [!success]- Answer key
> 1. Supervised: human task labels.
> 2. Unsupervised: a structure-based objective, without supplied topic labels.
> 3. Semi-supervised: human labels plus an unlabeled-data learning method.
> 4. Self-supervised: next-token targets come from the text.
> 5. Reinforcement: action consequences supply rewards.
> 6. Both deep learning and supervised learning: model family and training signal answer different questions.

## Exercise 2: calculate n-gram probabilities

Corpus:

```text
we need help
we need coffee
we need help
they need coffee
```

1. What is $P(\text{help}\mid\text{need})$ in an unsmoothed bigram model?
2. What is $P(\text{help}\mid\text{we need})$ in an unsmoothed trigram model?
3. If the only allowed continuations are `{help, coffee, water}`, what is the add-one estimate for $P(\text{water}\mid\text{need})$?

> [!success]- Answer key
> 1. $2/4=0.5$.
> 2. $2/3$.
> 3. $(0+1)/(4+3)=1/7$.

See [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/N-Gram Language Models|N-Gram Language Models]].

## Exercise 3: update an LSTM coordinate

Given $c_{t-1}=0.60$, $f_t=0.80$, $i_t=0.25$, candidate $\tilde c_t=-0.40$, and output gate $o_t=0.50$:

1. Compute $c_t$.
2. Compute $h_t$.
3. Explain why $c_t$ and $h_t$ are different quantities.

> [!success]- Answer key
> $c_t=0.80(0.60)+0.25(-0.40)=0.38$.
> $h_t=0.50\tanh(0.38)\approx0.181$.
> The cell state carries stored information; the hidden state exposes a gated, transformed version.

See [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/Long Short-Term Memory Networks|LSTMs]].

## Exercise 4: attention as a weighted mixture

After softmax, a query has weights `[0.2, 0.3, 0.5]` over scalar values `[4, 10, 20]`.

1. Calculate its attention output.
2. Does the largest weight mean the output token must equal the third input token?
3. Can an early position in a causal model attend to a later input position during training?

> [!success]- Answer key
> 1. $0.2(4)+0.3(10)+0.5(20)=13.8$.
> 2. No. Attention mixes value representations; a later output head produces token probabilities.
> 3. No. A causal mask blocks that access even though training has the full sequence available.

See [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/Transformers|Transformers]].

## Exercise 5: reason about reward

A robot receives rewards `[-1, -1, +10]`. Compute return for $\gamma=1$ and $\gamma=0.9$. Then propose a failure mode if we reward it only for moving quickly.

> [!success]- Answer key
> Undiscounted: $8$. Discounted: $-1-0.9+0.81(10)=6.2$.
> It could learn to move quickly without completing deliveries or avoiding collisions. A proxy reward can omit the real goal.

## Explain these aloud

- Why is deep learning compatible with reinforcement learning?
- What is the difference between a human label, a pseudo-label, and a next-token target?
- What exactly does an RNN carry forward? How does an LSTM change that?
- Why did attention matter before the Transformer was introduced?
- Why can causal Transformer training be parallel while generation remains sequential?
- What information does a trigram lose in the Mai/Vietnam example?
- Why does a lower training loss fail to establish better generalization?

## Small practical study project

Use one support-ticket dataset for three experiments: a labeled classifier, clustering without labels, and semi-supervised self-training. Keep one labeled validation/test arrangement fixed for classifier comparisons, and inspect clusters separately. Record annotation count, per-class errors, and which examples helped or hurt.

For the NLP sequence, begin with the tiny hand-counted corpus, verify probabilities manually, then compare the mechanisms using [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/NLP Model Evolution and Comparison|NLP Model Evolution and Comparison]]. Building a large language model is not needed to understand these distinctions.


## Exercise 6: CNN shapes and parameter sharing

A 32×32 RGB image goes through a standard convolution with eight 3×3 filters, stride 1, padding 1, dilation 1, and one bias per filter.

1. What is the output shape?
2. How many trainable convolution parameters are there?
3. Does the parameter count grow if the image becomes 64×64 while channels and filters stay fixed?

> [!success]- Answer key
> 1. 32×32×8, omitting batch dimension.
> 2. $(3\times3\times3+1)\times8=224$.
> 3. No. The weights are shared across spatial positions; activations and computation do grow.

See [[Knowledge Base/02 Wiki/Personal/AI Engineering/Neural Network Architectures/Convolutional Neural Networks|CNNs]].

## Exercise 7: identify the LLM stage

Match each action with a lifecycle stage. Some stages overlap.

1. Deduplicate policy documents and group conversations before splitting.
2. Choose context length and a compatible tokenizer/checkpoint.
3. Optimize next-token loss on a broad corpus from newly initialized weights.
4. Check an intermediate base model before deciding whether to adapt it.
5. Train on desired instruction-response examples.
6. Compare the frozen candidate with predeclared thresholds on untouched cases.

> [!success]- Answer key
> 1. Dataset Engineering.
> 2. Model Design.
> 3. Pretraining from scratch.
> 4. Preliminary Evaluation in this learning framework.
> 5. Supervised Fine-Tuning, commonly within Post-Training.
> 6. Final Testing and Evaluation.

See [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Phases of Building an LLM|Lifecycle Map]].

## Exercise 8: separate behavior, knowledge, and evaluation

ParcelPal produces malformed JSON, needs today's delivery status, and has already been tuned repeatedly against one test set.

1. Which problem might fine-tuning address?
2. Where should today's status come from?
3. Is the reused test set still an independent final estimate?

> [!success]- Answer key
> 1. Repeated output-format behavior is a possible fine-tuning target; compare with a prompt baseline and measure regressions.
> 2. Current external data, supplied through a query or context; a weight update does not provide live status.
> 3. No. It has influenced development. Keep or collect a fresh held-out set for an independent final estimate.

## Evidence and related notes

These exercises and numbers were created for this note set. Their definitions and mechanisms come from the linked concept notes and [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope|source register]].
