---
type: concept
status: active
created: 2026-11-30
updated: 2026-11-30
tags:
  - knowledge-base/personal
  - course/ai-engineer-bootcamp
  - ai/llm/lifecycle
  - ai/llm/post-training
aliases:
  - "Post Training"
  - "LLM Post-Training"
---

# Post-Training

> Course map: [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|AI Engineering Study Map]] · Sources: [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope|Source register]]

## Core idea

Post-training adapts a broadly pretrained model toward desired behavior, such as following instructions, formatting responses, or matching preferences. It is an umbrella stage, not one algorithm. Supervised fine-tuning and preference optimization are common methods within it.

InstructGPT documents one concrete sequence: supervised demonstrations, human output rankings to learn a reward model, then reinforcement learning. It is an example, not a mandatory recipe for every LLM. [Ouyang et al., 2022](https://arxiv.org/abs/2203.02155).

## Worked example: shape ParcelPal's responses

A base model might continue a support transcript when asked a question. We want a useful assistant response instead.

### 1. Supervised fine-tuning: demonstrate the behavior

```text
User: My parcel is four days late. The policy says to escalate
      delays greater than three days and not promise compensation.

Desired assistant response:
Please share your order ID so I can escalate this to the delivery team.
```

Train the model to assign higher likelihood to the desired response, usually with loss on assistant response tokens for this kind of instruction dataset. Dataset formatting and loss masks must reflect the intended objective.

### 2. Preference optimization: compare alternatives

For the same prompt:

| Response | Human judgment in this invented example |
|---|---|
| “Share your order ID so I can escalate this.” | Preferred: follows supplied policy |
| “Your refund has been approved.” | Rejected: invents an action and compensation |

A pairwise dataset contains a prompt, chosen response, and rejected response. A method can learn from that comparison rather than needing one uniquely correct sentence.

### 3. Two possible preference-learning routes

| Route | Mechanism | Trade-off |
|---|---|---|
| Reward model plus RL | Learn a scoring model, then optimize model-generated responses against it | Flexible feedback optimization, with more moving parts and reward-proxy risks |
| Direct Preference Optimization (DPO) | Optimize an objective on chosen/rejected pairs relative to a reference model | Avoids a separate explicit reward-model/RL rollout loop in the original formulation; depends on preference-data quality |

The DPO paper derives a direct preference objective; standard offline DPO should not be described as running a PPO-style online RL loop. [Rafailov et al., 2023](https://arxiv.org/abs/2305.18290).

## Advantages, limitations, and improvement

| Improvement over base pretraining | Limitation |
|---|---|
| Teaches responses to user instructions | Narrow demonstrations can teach brittle templates |
| Shapes response style and preferences | Annotator preferences can be inconsistent or biased |
| Can discourage unsupported policy claims | It does not guarantee truth, tool correctness, or complete policy coverage |

For example, rewarding very polite answers could favor a polished but incorrect refund promise. Inspect both usefulness and correctness, and retain broad regression checks while specializing. Llama 2 describes supervised and preference-based adaptation plus evaluation of its chat variants. [Touvron et al., 2023](https://arxiv.org/abs/2307.09288).

## Where does fine-tuning fit?

Supervised instruction fine-tuning is already part of this stage. Later task fine-tuning of an existing assistant is also possible. “Post-training → fine-tuning” is therefore sometimes a provider/application distinction, not a clean technical separation. Specify the objective and which checkpoint is being adapted.

## Evidence and handoff

Sources above accessed 2026-11-30; the policy examples are authored illustrations. Handoff: adapted checkpoint/adapters, data versions, objective and reference-model details, and comparison with the base checkpoint.

Related: [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Fine-Tuning|Fine-Tuning]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Reinforcement Learning|Reinforcement Learning]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/LLM Lifecycle/Phases of Building an LLM|Lifecycle Map]].
