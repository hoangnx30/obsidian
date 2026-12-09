---
type: concept
status: active
created: 2026-11-30
updated: 2026-11-30
tags:
  - knowledge-base/personal
  - course/ai-engineer-bootcamp
  - ai/llm/lifecycle
  - ai/llm/fine-tuning
aliases:
  - "FineTuning"
  - "Fine Tuning"
  - "LLM Fine-Tuning"
---

# Fine-Tuning

> Course map: [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|AI Engineering Study Map]] · Sources: [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope|Source register]]

## Core idea

Fine-tuning updates a pretrained model for a task, domain, or behavior. It changes learned weights or trainable adaptation parameters; prompting alone does not. Supervised instruction fine-tuning is commonly a post-training method. Adapting an already instruction-tuned model to ParcelPal is another instance of fine-tuning.

The training objective and parameter-update method are separate choices. You can use supervised response loss with either full fine-tuning or a parameter-efficient method. LoRA is one such method. [Hu et al., 2021](https://arxiv.org/abs/2106.09685).

## Worked example: learn a stable JSON response format

Suppose a selected assistant understands tickets but inconsistently returns JSON. Prepare 2,000 reviewed training examples, with separate 200-example development and 300-example final-test sets. Group related conversations and templates to reduce leakage.

One example:

```text
Input:
Ticket: My parcel is four days late.
Policy: Escalate delays greater than three days. Ask for order ID.
Do not promise compensation.

Target response:
{"category":"delivery","needs_order_id":true,
 "reply":"Please share your order ID so I can escalate this."}
```

The training example explicitly includes the policy so the desired response is supported by input context. Fine-tuning can teach the response format and decision pattern; it is not a substitute for providing updated policy.

Use development cases to compare the prompt-only baseline against adapted checkpoints. Suppose valid JSON improves from 88% to 97%, but policy correctness falls from 91% to 87%. That is a trade-off requiring investigation, not automatic success. These percentages are invented.

## Full fine-tuning versus LoRA

| Method | What learns? | Benefit | Limitation |
|---|---|---|---|
| Full fine-tuning | Typically all selected base-model parameters | Flexible adaptation | More optimizer/gradient storage and larger per-task checkpoints |
| LoRA | Low-rank update matrices; targeted base weights remain frozen | Fewer trainable parameters | Rank and target-module choices constrain adaptation; base-model memory still matters |

For a weight matrix $W\in\mathbb R^{4096\times4096}$, full adaptation has 16,777,216 weight entries. LoRA can represent $\Delta W=BA$ with rank $r=8$, where $B$ is 4096×8 and $A$ is 8×4096. These two matrices have 65,536 entries: 256 times fewer than $W$ for this one illustrative layer, excluding biases and other components. This is not a claim that whole-run memory or cost falls by the same factor. [Original LoRA method](https://arxiv.org/abs/2106.09685).

## Advantages, risks, and improvement

Fine-tuning can make a repeated behavior more consistent than the current baseline. It adds dataset preparation and training cost, can overfit, and can degrade previously useful behaviors. More training epochs are not necessarily better; select checkpoints using development results and regression checks.

If ParcelPal needs today's shipping status, query the relevant system. If it needs a policy updated daily, retrieval or supplied context may be the more direct source. Fine-tuning is a candidate when the repeated gap is how the model performs a task, rather than merely which current document it has available. This is a design heuristic for the example, not an absolute boundary: fine-tuning can also change learned knowledge.

## Evidence and handoff

Source above accessed 2026-11-30. Counts, JSON, and results are hypothetical. Save the base-model/tokenizer version, adapter or checkpoint, data and loss-mask settings, and development comparison. Next: [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Final Testing and Evaluation|Final Testing and Evaluation]]. Related: [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Post-Training|Post-Training]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Phases of Building an LLM|Lifecycle Map]].
