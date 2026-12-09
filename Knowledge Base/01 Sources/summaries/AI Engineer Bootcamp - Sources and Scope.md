---
type: source-summary
status: active
created: 2026-11-30
updated: 2026-11-30
tags:
  - knowledge-base/sources
  - course/ai-engineer-bootcamp
  - ai/ml
  - ai/nlp
---

# AI Engineer Bootcamp - Sources and Scope

## Scope

The user requested English study notes covering supervised, unsupervised, reinforcement, deep, and semi-supervised learning, plus N-grams, RNNs, LSTMs, and Transformers, with concrete examples, advantages, limitations, and improvements over earlier methods where applicable. Self-supervised learning is included to clarify language-model pretraining. The follow-up adds CNNs and seven LLM development stages: dataset engineering, model design, pretraining, preliminary evaluation, post-training, fine-tuning, and final testing/evaluation.

Course context: [The AI Engineer Course 2026: Complete AI Engineer Bootcamp](https://www.udemy.com/course/the-ai-engineer-course-complete-ai-engineer-bootcamp/) by 365 Careers. The public outline was checked on 2026-11-30 and includes the requested foundations and NLP evolution topics. Only the public landing page and outline were accessed; paid lectures, transcripts, slides, and course exercises were not accessed. These notes are an independent learning companion, not a reconstruction of the course's exact wording or examples.

The public outline contains a lecture title contrasting supervised and semi-supervised learning for LLM training. A title alone does not establish the lecture's full technical explanation. These notes explicitly distinguish **semi-supervised** learning from **self-supervised** token prediction.

## Source register

All entries below were accessed on **2026-11-30** and have status **processed for the requested study-note scope**. Sources were used selectively; this does not mean every chapter or paper was reviewed in full. Publication dates are listed where identifiable; living documentation has no fixed publication date here.

| Source title | Author / organization | Publication | Used for |
|---|---|---|---|
| [Course landing page and public outline](https://www.udemy.com/course/the-ai-engineer-course-complete-ai-engineer-bootcamp/) | 365 Careers / Udemy | Public page lists update 2026-10 | Course alignment and access scope |
| [An Introduction to Statistical Learning](https://www.statlearning.com/) | James, Witten, Hastie, Tibshirani; Taylor for Python edition | R 2nd ed. 2021; Python 2023 | Statistical-learning and unsupervised-learning context |
| [Deep Learning, Chapter 5: Machine Learning Basics](https://www.deeplearningbook.org/contents/ml.html) | Goodfellow, Bengio, Courville | 2016 | Training signals, generalization, model/learning distinction |
| [Chapter 6: Deep Feedforward Networks](https://www.deeplearningbook.org/contents/mlp.html) | Goodfellow, Bengio, Courville | 2016 | Layers, parameters, nonlinear computation |
| [Chapter 7: Regularization](https://www.deeplearningbook.org/contents/regularization.html) | Goodfellow, Bengio, Courville | 2016 | Overfitting and generalization |
| [Chapter 8: Optimization](https://www.deeplearningbook.org/contents/optimization.html) | Goodfellow, Bengio, Courville | 2016 | Gradient-based parameter updates |
| [Chapter 10: Sequence Modeling](https://www.deeplearningbook.org/contents/rnn.html) | Goodfellow, Bengio, Courville | 2016 | RNN recurrence, gradients, gated memory and LSTMs |
| [Chapter 15: Representation Learning](https://www.deeplearningbook.org/contents/representation.html) | Goodfellow, Bengio, Courville | 2016 | Learned representations and reuse |
| [Supervised learning](https://scikit-learn.org/stable/supervised_learning.html) | scikit-learn contributors | Living documentation | Classifier and regressor families |
| [Clustering](https://scikit-learn.org/stable/modules/clustering.html) | scikit-learn contributors | Living documentation | K-means, clustering assumptions and evaluation |
| [Semi-supervised learning](https://scikit-learn.org/stable/modules/semi_supervised.html) | scikit-learn contributors | Living documentation | Self-training, unlabeled inputs, confidence calibration |
| [Metrics and scoring](https://scikit-learn.org/stable/modules/model_evaluation.html) | scikit-learn contributors | Living documentation | Classification and regression evaluation |
| [FixMatch: Simplifying Semi-Supervised Learning with Consistency and Confidence](https://arxiv.org/abs/2001.07685) | Sohn et al. | 2020 | Pseudo-labels and consistency under image augmentation |
| [Playing Atari with Deep Reinforcement Learning](https://arxiv.org/abs/1312.5602) | Mnih et al. | 2013 | RL feedback, delayed rewards, neural value estimation |
| [Concrete Problems in AI Safety](https://arxiv.org/abs/1606.06565) | Amodei et al. | 2016 | Reward proxies and unintended behavior |
| [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155) | Ouyang et al. | 2022 | A documented supervised / reward-model / RL pipeline |
| [Speech and Language Processing](https://web.stanford.edu/~jurafsky/slp3/) | Jurafsky and Martin | Online draft, 2026-08-19 | Language-model concepts and training/generation context |
| [N-gram Language Models, Chapter 3](https://web.stanford.edu/~jurafsky/slp3/3.pdf) | Jurafsky and Martin | Draft, 2026-08-19 | Counts, Markov approximation, smoothing and perplexity |
| [Neural Machine Translation by Jointly Learning to Align and Translate](https://arxiv.org/abs/1409.0473) | Bahdanau, Cho, Bengio | Submitted 2014; ICLR 2015 | Attention before Transformers and fixed-summary bottleneck |
| [Attention Is All You Need](https://arxiv.org/abs/1706.03762) / [technical HTML](https://arxiv.org/html/1706.03762v7) | Vaswani et al. | 2017; linked revision 2023 | Transformer architecture, attention, masks and complexity |
| [The Annotated Transformer](https://nlp.seas.harvard.edu/annotated-transformer/) | Huang, Subramanian, Sum, Almubarak, Biderman; original by Rush | 2022 version | Architecture and implementation walkthrough |
| [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding](https://arxiv.org/abs/1810.04805) | Devlin et al. | Submitted 2018 | Masked pretraining and encoder representations |
| [Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer](https://arxiv.org/abs/1910.10683) | Raffel et al. | Submitted 2019 | T5 and encoder-decoder text-to-text framing |
| [Chapter 9: Convolutional Networks](https://www.deeplearningbook.org/contents/convnets.html) | Goodfellow, Bengio, Courville | 2016 | Grid-like inputs, local filters, and CNN fundamentals |
| [Convolutional Neural Networks](https://cs231n.github.io/convolutional-networks/) | Stanford CS231n course authors | Living course notes | Output dimensions, parameter sharing, pooling, and architecture trade-offs |
| [Conv2d reference](https://docs.pytorch.org/docs/2.15/generated/torch.nn.Conv2d.html) | PyTorch contributors | Versioned documentation | Cross-correlation convention, channels, stride, padding, and output shape |
| [Convolutional Neural Networks for Sentence Classification](https://arxiv.org/abs/1408.5882) | Yoon Kim | 2014 | Convolution over token embeddings for text classification |
| [LLaMA: Open and Efficient Foundation Language Models](https://arxiv.org/abs/2302.13971) / [technical HTML](https://arxiv.org/html/2302.13971v1) | Touvron et al. | 2023 | Concrete data/tokenizer/model/pretraining and adaptation example |
| [Llama 2: Open Foundation and Fine-Tuned Chat Models](https://arxiv.org/abs/2307.09288) | Touvron et al. | 2023 | Pretrained/chat models and post-training stages |
| [Training Compute-Optimal Large Language Models](https://arxiv.org/abs/2203.15556) | Hoffmann et al. | 2022 | Joint model-size and training-token planning |
| [Deduplicating Training Data Makes Language Models Better](https://arxiv.org/abs/2107.06499) | Lee et al. | Submitted 2021 | Duplicate exposure, memorization, and evaluation overlap |
| [Documenting Large Webtext Corpora: A Case Study on C4](https://arxiv.org/abs/2104.08758) | Dodge et al. | 2021 | Data provenance, corpus inspection, and filtering effects |
| [Holistic Evaluation of Language Models](https://arxiv.org/abs/2211.09110) / [technical HTML](https://arxiv.org/html/2211.09110v2) | Liang et al. | Submitted 2022 | Scenario-based, multi-metric evaluation |
| [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685) | Hu et al. | 2021 | Frozen base weights with trainable low-rank updates |
| [Direct Preference Optimization](https://arxiv.org/abs/2305.18290) | Rafailov et al. | Submitted 2023 | Preference optimization without the original reward-model plus RL loop |

## Evidence boundaries

- Definitions and mechanisms are grounded in the linked textbooks, official documentation, and original papers.
- Ticket datasets, ParcelPal lifecycle plans/results, CNN matrices, robot reward sequences, vectors, gates, weights, and calculation exercises were authored for these notes. They are hypothetical and are not copied experimental results.
- Historical transitions are a teaching simplification, not an exhaustive chronology or a claim that one model always beats another.
- No installed packages or executable model-training examples are required to read these notes. Documentation version differences therefore do not affect a runnable environment supplied by this note set.

## Clarifications relative to earlier notes

The existing [[IBM Generative AI/1. Introduction to Artificial Intelligence (AI)/2. Domains of AI|IBM Domains of AI note]] places neural networks alongside regression and classification in one list. This study set distinguishes model families from task types. It also avoids treating more data as a guarantee of greater accuracy. The earlier note is preserved.

## Open questions

No topic-scope questions block this note set. Exact lecture-specific terminology and emphasis remain unverified without the corresponding lecture material.

## Related

- [[Knowledge Base/02 Wiki/Personal/AI Engineering/Neural Network Architectures/Convolutional Neural Networks|Convolutional Neural Networks]]
- [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Phases of Building an LLM|Phases of Building an LLM]]

- [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|AI Engineering Study Map]]
- [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/NLP Model Evolution and Comparison|NLP Model Evolution and Comparison]]
- [[Knowledge Base/01 Sources/index|Sources Index]]
