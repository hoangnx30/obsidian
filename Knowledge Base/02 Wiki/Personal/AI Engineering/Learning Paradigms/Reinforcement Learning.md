---
type: concept
status: active
created: 2026-11-30
updated: 2026-11-30
tags:
  - knowledge-base/personal
  - course/ai-engineer-bootcamp
  - ai/ml/reinforcement
aliases:
  - "RL"
  - "Reinforcement learning"
---

# Reinforcement Learning

> Course map: [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|AI Engineering Study Map]] · Sources: [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope|Source register]]

## Core idea

An agent learns a policy for choosing actions from interaction and reward feedback. Its objective is expected cumulative reward, not necessarily an immediate reward or agreement with a labeled answer. Rewards may be sparse or delayed; actions influence later observations and the data collected. [Primary example and problem formulation: Mnih et al., 2013](https://arxiv.org/pdf/1312.5602).

## Worked example: a warehouse robot

Imagine a robot learning to deliver a parcel in a simulated warehouse.

| Component | Meaning here |
|---|---|
| Agent | Robot controller |
| Environment | Warehouse simulator |
| Observation | Camera view, location estimate, battery level |
| State | Variables describing the situation; observations may reveal only part of it |
| Action | Move, turn, wait, or charge |
| Reward | +20 for delivery, −10 for collision, −1 per movement step |
| Policy $\pi(a\mid s)$ | Rule or probability distribution for choosing an action from state |
| Episode | One delivery attempt until success or termination |

Consider two illustrative policies:

```text
Policy A: take 5 movement steps and deliver.
Rewards: [-1, -1, -1, -1, -1, +20]
Undiscounted return: 15

Policy B: take 2 movement steps, collide, and terminate.
Rewards: [-1, -1, -10]
Undiscounted return: -12
```

Use a discounted return when future rewards should count less:

$$G_t=r_{t+1}+\gamma r_{t+2}+\gamma^2r_{t+3}+\cdots$$

With $\gamma=0.9$, Policy A's return from the start is approximately $7.715$, while B's is $-10.0$. The learner must connect successful delivery with actions taken several steps earlier: this is **credit assignment**. It must also balance **exploration** of unfamiliar routes with **exploitation** of routes already known to work.

## Why reward design matters

Suppose we instead reward `+1` every time the robot moves. It could circle indefinitely rather than deliver. If rewards count “tickets closed,” a support agent could learn to close tickets prematurely. These are examples of optimizing a proxy that does not fully capture the intended goal. [Problem analysis: Amodei et al., 2016](https://arxiv.org/abs/1606.06565).

## Advantages and limitations

| Advantages | Limitations |
|---|---|
| Can optimize sequences of decisions and delayed outcomes | Learning may require many interactions |
| Can learn behavior without a correct action label at every step | Sparse rewards make credit assignment difficult |
| Can combine with deep networks for complex observations | Exploration can be costly; a simulator may differ from reality |

## What does it improve upon?

A supervised robot might imitate expert actions from a dataset. RL can instead optimize consequences through feedback. It is not automatically better: good demonstrations and a stable prediction task may favor supervised learning. Deep RL combines neural networks with RL; they are compatible ideas, not competing categories. The Atari work demonstrates that combination. [Mnih et al.](https://arxiv.org/abs/1312.5602).

## Connection to language models

One documented pipeline uses supervised demonstrations, a reward model trained on human preferences, then RL to improve generated responses. This describes InstructGPT's published training process, not a claim about every assistant or every post-training method. [Ouyang et al., 2022](https://arxiv.org/abs/2203.02155).

A chatbot calling a search tool is performing inference and tool use. That behavior alone does not establish that it updates its weights through RL during the conversation.

## Evidence and related notes

See the original Atari, reward-design, and human-feedback papers above. Related: [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Supervised Learning|Supervised Learning]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Deep Learning|Deep Learning]], [[Knowledge Base/02 Wiki/Personal/AI Agents/Comparing AI System Designs|AI System Designs]].
