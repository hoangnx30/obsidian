---
type: synthesis
status: active
created: 2026-11-30
updated: 2026-11-30
tags:
  - knowledge-base/personal
  - course/ai-engineer-bootcamp
  - ai/nlp
  - study/comparison
---

# NLP Model Evolution and Comparison

> Course map: [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|AI Engineering Study Map]] · Sources: [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope|Source register]]

## The learning path

```text
N-gram counts
  → learned recurrent state: vanilla RNN
  → gated recurrent state: LSTM
  → attention over positions, including recurrent attention models
  → Transformer: attention-centered architecture without recurrence
```

This is a conceptual path through the requested models, not a complete history. Neural feedforward language models and other approaches also matter. LSTM is a type of RNN, and attention existed in recurrent models before Transformers. See the original [recurrent attention paper](https://arxiv.org/abs/1409.0473) and [Transformer paper](https://arxiv.org/abs/1706.03762).

## Compare the mechanisms

| Dimension | N-gram LM | Vanilla RNN | LSTM | Standard Transformer |
|---|---|---|---|---|
| Main mechanism | Conditional counts | Repeated hidden-state update | Gated hidden/cell-state update | Attention and feedforward blocks |
| Access to earlier context | Fixed $n-1$ tokens | Compressed recurrent state | Gated recurrent state | Allowed positions within supplied context |
| Main improvement | Statistical estimate beyond fixed rules | Learned generalization and flexible history | Better retention and gradient paths | Direct positional interactions and parallel training |
| Main weakness | Sparse counts, short context | Difficult long-term dependencies | Still recurrent and compressive | Dense attention cost, finite context |
| Across-position training | Count accumulation | Sequential state dependency | Sequential state dependency | Parallelizable with appropriate masks |
| Incremental state | Last $n-1$ tokens | Hidden state | Hidden and cell states | Often cached keys/values for prior positions |

Details and evidence: [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/N-Gram Language Models|N-Grams]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/Recurrent Neural Networks|RNNs]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/Long Short-Term Memory Networks|LSTMs]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/Transformers|Transformers]].

## Same example, four mechanisms

Consider this invented prompt:

```text
Mai grew up in Vietnam and spoke Vietnamese at home.
[Several sentences about work and travel.]
The language Mai learned first was ___
```

- **Trigram:** directly conditions only on `first was`. It cannot use the earlier country or language mention outside that window.
- **Vanilla RNN:** can carry earlier information into its state, but must retain it through intervening updates.
- **LSTM:** gates can help preserve relevant earlier information; success still depends on training and capacity.
- **Transformer:** the final query can directly interact with the earlier allowed positions, provided they remain in context. It may still attend unhelpfully or generate an incorrect answer.

The example isolates context handling. It does not prove how any actual trained model will perform.

## What each step fixes, and what remains

| Transition | Limitation addressed | Remaining issue |
|---|---|---|
| N-gram → RNN | A count table cannot share learned representations across contexts in the same way | Long history must survive recurrent compression |
| RNN → LSTM | Fragile retention and gradient flow over many steps | Recurrence remains sequential |
| Recurrent summary → attention | Relying on a single fixed-size encoder summary in basic encoder-decoder models | Recurrent updates can still limit parallelism |
| Recurrent attention → Transformer | Recurrent dependencies across sequence positions | Pairwise attention can be costly |

More recent does not imply “always the best choice.” Compare actual accuracy, latency, memory, data requirements, and implementation complexity on the intended task. A narrow counting baseline can be useful for sanity checks; a recurrent model can be useful when compact streaming state matters.

## Evaluation: compare like with like

Use the same held-out text, preprocessing, tokenization, and scoring convention when comparing language-model perplexity:

$$\operatorname{PPL}=\exp\left(-\frac{1}{N}\sum_{t=1}^{N}\ln P(w_t\mid\text{allowed context})\right)$$

For target-token probabilities $[0.5,0.25]$, perplexity is $\exp(-\tfrac12\ln(0.125))=\sqrt8\approx2.828$. Lower perplexity means better held-out predictive likelihood under that setup. Scores with different tokenizers are not directly comparable, and perplexity is not a factuality score. [Language-model evaluation: Jurafsky and Martin](https://web.stanford.edu/~jurafsky/slp3/3.pdf).

For a classifier, compare labeled-task metrics instead. For an application, also measure end-to-end quality and resource use. A better next-token score alone does not establish a better support workflow.

## Evidence and related notes

The comparison synthesizes the linked concept notes and original attention papers; the scenario and arithmetic are authored illustrations. Review with [[Knowledge Base/02 Wiki/Personal/AI Engineering/Practice and Recall|Practice and Recall]].
