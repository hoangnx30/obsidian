---
type: index
status: active
created: 2026-11-30
updated: 2026-11-30
tags:
  - knowledge-base/personal
  - course/ai-engineer-bootcamp
  - ai
  - study/index
---

# AI Engineering Study Map

English study companion for [The AI Engineer Course 2026: Complete AI Engineer Bootcamp](https://www.udemy.com/course/the-ai-engineer-course-complete-ai-engineer-bootcamp/) by 365 Careers.

> [!info] Scope and evidence
> These are independently written explanations of your requested topics, aligned to the public course outline. They are not lecture transcripts: paid videos, slides, and exercises were not accessed. Numerical examples are invented teaching examples, not reported experiments. See [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope|Sources and scope]] for the evidence trail.

## Start with the right mental model

There are two different questions:

1. **How does the model get its training signal?** Supervised, unsupervised, semi-supervised, self-supervised, or reinforcement learning.
2. **What kind of model processes the data?** For example, a linear model, a CNN, an RNN, an LSTM, or a Transformer. Deep learning describes methods based on neural networks with multiple learned layers.

These axes overlap. A Transformer can undergo self-supervised pretraining, supervised fine-tuning, and reinforcement learning. The paradigms are alternatives for different situations; they are not a historical sequence in which each replaces the previous one. Background: [Deep Learning, Chapter 5](https://www.deeplearningbook.org/contents/ml.html).

## Suggested reading order

| Step | Note | Main question | Status |
|---|---|---|---|
| 1 | [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Supervised Learning|Supervised Learning]] | How do we learn from known answers? | active |
| 2 | [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Unsupervised Learning|Unsupervised Learning]] | What can we discover without task labels? | active |
| 3 | [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Semi-Supervised Learning|Semi-Supervised Learning]] | Can a few labels guide a much larger dataset? | active |
| 4 | [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Self-Supervised Learning|Self-Supervised Learning]] | Where do language models get their targets? | active |
| 5 | [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Reinforcement Learning|Reinforcement Learning]] | How do actions learn from consequences? | active |
| 6 | [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Deep Learning|Deep Learning]] | How do neural networks learn representations? | active |
| 7 | [[Knowledge Base/02 Wiki/Personal/AI Engineering/Neural Network Architectures/Convolutional Neural Networks|Convolutional Neural Networks]] | How do shared filters learn local patterns in images and text? | active |
| 8 | [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/N-Gram Language Models|N-Gram Language Models]] | How far can counting word sequences take us? | active |
| 9 | [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/Recurrent Neural Networks|Recurrent Neural Networks]] | How can a learned state carry earlier context? | active |
| 10 | [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/Long Short-Term Memory Networks|Long Short-Term Memory Networks]] | How do gates help preserve useful information? | active |
| 11 | [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/Transformers|Transformers]] | How does attention connect token positions? | active |
| 12 | [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/NLP Model Evolution and Comparison|NLP Model Evolution and Comparison]] | What improved, and what trade-offs remain? | active |
| 13 | [[Knowledge Base/02 Wiki/Personal/AI Engineering/Practice and Recall|Practice and Recall]] | Can I explain and apply the ideas myself? | active |
| 14 | [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Phases of Building an LLM|Phases of Building an LLM]] | How do data, design, training, adaptation, and evaluation connect? | active |

## Quick comparison of training signals

| Approach | Training material | Signal | Example |
|---|---|---|---|
| Supervised | Inputs with task labels | Error against a known answer | Ticket text → billing label |
| Unsupervised | Inputs without task labels | A structure-based objective | Group similar tickets |
| Semi-supervised | A labeled subset plus unlabeled inputs | Labels plus an unlabeled-data objective | Train a ticket classifier with limited annotation |
| Self-supervised | Inputs from which targets are constructed | Predict a hidden or subsequent part | Earlier tokens → next token |
| Reinforcement | Observations, actions, rewards | Return from actions | Learn a routing policy through interaction |
| Deep learning | Can be used in all the above | Depends on the chosen objective | A Transformer trained to predict tokens |

Self-supervised learning is often discussed within the wider unsupervised-learning family; the separate row highlights how targets are constructed. Semi-supervised learning and self-supervised learning are different, even though both are sometimes abbreviated **SSL**.

## LLM lifecycle learning path

Start with [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Phases of Building an LLM|Phases of Building an LLM]], then follow its seven linked stage notes. They explain Dataset Engineering, Model Design, Pretraining, Preliminary Evaluation, Post-Training, Fine-Tuning, and Final Testing and Evaluation using the same hypothetical support assistant.

Fine-tuning and post-training overlap: supervised fine-tuning commonly belongs within post-training. The lifecycle map separates terminology from actual execution order.

## Find related material

Use folder navigation for the learning path, backlinks for connections, and these nested tags for broader browsing:

- `#ai/ml/supervised`, `#ai/ml/unsupervised`, `#ai/ml/semi-supervised`, `#ai/ml/self-supervised`, `#ai/ml/reinforcement`.
- `#ai/deep-learning`, `#ai/architectures/cnn`, `#ai/llm/lifecycle`, `#ai/nlp/ngram`, `#ai/nlp/rnn`, `#ai/nlp/lstm`, `#ai/nlp/transformer`.
- `#study/comparison`, `#study/practice`, `#course/ai-engineer-bootcamp`.

Related existing notes: [[IBM Generative AI/1. Introduction to Artificial Intelligence (AI)/2. Domains of AI|IBM course: Domains of AI]], [[AI Learning reminders.|Earlier AI learning reminders]], [[Knowledge Base/02 Wiki/Personal/AI Agents/Comparing AI System Designs|Comparing AI System Designs]], and [[Knowledge Base/02 Wiki/Personal/AI Agents/When to and Not to Use AI Agents|When to Use AI Agents]].

> [!warning] Common classification traps
> Classification and regression are task types. A neural network is a model family, not a third task beside them. More training data does not guarantee higher accuracy. An AI agent in an application does not necessarily learn through reinforcement learning.
