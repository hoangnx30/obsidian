---
type: index
status: active
created: 2026-11-30
updated: 2026-11-30
tags:
  - knowledge-base/personal
  - course/ai-engineer-bootcamp
  - ai/llm/lifecycle
  - study/index
aliases:
  - "Phases of building LLM"
  - "LLM Development Lifecycle"
---

# Phases of Building an LLM

> Course map: [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|AI Engineering Study Map]] · Sources: [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope|Source register]]

## The big picture

Building an LLM involves choosing data and a model, learning general language patterns, adapting behavior, and evaluating the result. The stages below are a learning framework matching the requested topics, not a universal industry standard. Actual projects iterate, overlap stages, and evaluate throughout. The LLaMA and Llama 2 papers document concrete examples of pretraining, adaptation, and evaluation. [LLaMA](https://arxiv.org/abs/2302.13971), [Llama 2](https://arxiv.org/abs/2307.09288).

```text
Define the task and evaluation plan
       ↓
Dataset Engineering ↔ Model Design
       ↓
Pretraining ↔ ongoing validation
       ↓
Preliminary Evaluation → revisit data/model/training if needed
       ↓
Post-Training
   ├─ Supervised fine-tuning / instruction tuning
   ├─ Preference optimization, such as DPO or RLHF
   └─ Optional further domain/task adaptation
       ↓
Final Testing and Evaluation
       ↓
Deployment monitoring and future evaluation
```

## Navigate the phases

| Requested stage | Main question | Main output | Status |
|---|---|---|---|
| [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Dataset Engineering|Dataset Engineering]] | What will the model learn from, and what stays held out? | Versioned datasets, mixture, splits, and provenance | active |
| [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Model Design|Model Design]] | What model fits the objective and resource budget? | Architecture/tokenizer specification or selected existing base | active |
| [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Pretraining|Pretraining]] | How does it learn broad token patterns? | Base-model checkpoint | active |
| [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Preliminary Evaluation|Preliminary Evaluation]] | Is the base ready for adaptation? | Diagnostic report and next-step decision | active |
| [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Post-Training|Post-Training]] | How do we shape useful behavior? | Instruction/preference-adapted model | active |
| [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Fine-Tuning|Fine-Tuning]] | Which existing weights or adapters should learn the target behavior? | Task/domain-adapted checkpoint or adapter | active |
| [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Final Testing and Evaluation|Final Testing and Evaluation]] | Does the frozen candidate meet the intended requirements? | Reproducible evaluation report | active |

## Important terminology: post-training and fine-tuning overlap

Fine-tuning updates an already trained model for another objective, task, or domain. Post-training is an umbrella term for stages after broad pretraining. **Supervised fine-tuning is commonly part of post-training.** Preference optimization can also update model weights. An application team may additionally fine-tune an already post-trained assistant.

Therefore the seven names should not be interpreted as seven mandatory, independent jobs that always happen once in that exact order. InstructGPT, for example, uses supervised demonstrations before preference-based RL. [Original paper](https://arxiv.org/abs/2203.02155).

## Running example: a support assistant

Every lifecycle note uses an invented project, **ParcelPal**, an assistant that classifies tickets and drafts responses using supplied shop policy. It should return a category, ask for missing information, and avoid inventing policy details.

Two possible routes:

| Build from scratch | Adapt an existing model |
|---|---|
| Design architecture/tokenizer and pretrain a base model | Select an available model and check fit and usage conditions |
| Requires broad training data and substantial experimentation | Reuses capabilities already learned |
| Greater control over initial data and model choices | Less control over the original training data and limitations |
| Then post-train and evaluate | Optionally fine-tune or add retrieval, then evaluate |

These are practical planning trade-offs. The examples are illustrative, not a claim that a small support dataset can create a capable general LLM from scratch.

## Training data versus evaluation data

Training examples update weights. Validation/development examples guide choices. Final test examples estimate performance after those choices are fixed. Protect held-out material from both pretraining and post-training data, including near-duplicates. Otherwise apparent success may reflect exposure rather than generalization. [Deduplication study: Lee et al.](https://arxiv.org/abs/2107.06499).

## Evidence and related notes

Sources above accessed 2026-11-30; the phase arrangement and ParcelPal project are an authored teaching synthesis. Related: [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Self-Supervised Learning|Self-Supervised Learning]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/Transformers|Transformers]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|Study Map]].
