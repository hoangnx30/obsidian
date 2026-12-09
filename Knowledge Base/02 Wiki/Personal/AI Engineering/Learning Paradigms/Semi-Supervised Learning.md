---
type: concept
status: active
created: 2026-11-30
updated: 2026-11-30
tags:
  - knowledge-base/personal
  - course/ai-engineer-bootcamp
  - ai/ml/semi-supervised
aliases:
  - "Semi-supervised learning"
  - "Semi supervisor learning"
---

# Semi-Supervised Learning

> Course map: [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|AI Engineering Study Map]] · Sources: [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope|Source register]]

## Core idea

Use a labeled subset together with additional unlabeled data to learn a task. A common technique is **self-training**: a classifier proposes pseudo-labels for unlabeled inputs, then selected predictions become extra training examples. Good probability calibration matters when selecting by confidence. [Definition and self-training: scikit-learn](https://scikit-learn.org/stable/modules/semi_supervised.html).

## Worked example: 300 labels, 9,700 unlabeled tickets

Suppose the task is classifying `billing`, `delivery`, and `account` tickets. Keep a separate, human-labeled evaluation pool outside these 10,000 training tickets.

1. Train a baseline using the 300 manually labeled training tickets.
2. Predict labels for the 9,700 unlabeled training tickets.
3. Select predictions above a validation-chosen threshold, illustratively 0.95.
4. Add selected pseudo-labeled tickets to the training pool, optionally with lower weights.
5. Retrain and compare with the original baseline using human-labeled validation data.

| Unlabeled ticket | Predicted class | Model score | Illustrative decision |
|---|---|---:|---|
| “My card was charged twice.” | billing | 0.98 | Accept pseudo-label |
| “The package is late.” | delivery | 0.97 | Accept pseudo-label |
| “I cannot access my order.” | account | 0.58 | Leave unlabeled |

Suppose 2,000 predictions pass the threshold. Training can then use 300 human labels and 2,000 model-generated labels. **These are still only 300 human-verified training labels.** A confident mistake can reinforce itself in later rounds.

A possible objective is:

$$L=L_{\text{human}}+\lambda L_{\text{unlabeled}}$$

Here $\lambda$ controls the contribution of the unlabeled-data objective. In pseudo-labeling, that second term rewards matching selected pseudo-labels. It is not a guarantee that the pseudo-labels are correct.

## Another approach: consistency

Require predictions to remain consistent under transformations that preserve the class. FixMatch combines confident pseudo-labels on weakly augmented images with training on strongly augmented versions. [Original paper: Sohn et al., 2020](https://arxiv.org/abs/2001.07685).

For ticket text, deleting an irrelevant greeting could preserve the category. Deleting “not” from “I did not receive my refund” can change the meaning. The image method's augmentation choices should not simply be copied into a text pipeline.

## Advantages, limitations, and improvement over the baseline

| Aspect | Practical implication |
|---|---|
| Advantage | Makes additional training use of unlabeled examples when annotation is scarce |
| Improvement over labeled-only training | May expose the classifier to more wording and data structure |
| Limitation | Wrong pseudo-labels can amplify the seed model's mistakes |
| Limitation | Unlabeled data from unrelated products or languages can hurt |
| Limitation | High scores may concentrate on easy majority-class examples |

The improvement is conditional on the unlabeled data and learning assumptions. Compare against the same labeled-only baseline with the same held-out evaluation data; do not claim success just because the training pool grew.

## Semi-supervised versus self-supervised

**Semi-supervised:** human task labels for some examples plus unlabeled inputs.

**Self-supervised:** construct a prediction target from the input itself, such as predicting the next token. Pretraining on text and then fine-tuning on labels is a common transfer-learning pipeline; it is more precise to name those stages than to call every use of unlabeled text semi-supervised learning.

## Evidence and related notes

See the official self-training documentation and FixMatch paper above. Related: [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Supervised Learning|Supervised Learning]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Self-Supervised Learning|Self-Supervised Learning]].
