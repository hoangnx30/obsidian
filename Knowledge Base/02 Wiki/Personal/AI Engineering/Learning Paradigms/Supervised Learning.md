---
type: concept
status: active
created: 2026-11-30
updated: 2026-11-30
tags:
  - knowledge-base/personal
  - course/ai-engineer-bootcamp
  - ai/ml/supervised
aliases:
  - "Supervised learning"
  - "Supervisor learning"
---

# Supervised Learning

> Course map: [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|AI Engineering Study Map]] · Sources: [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope|Source register]]

## Core idea

Learn a mapping from an input $x$ to a target $y$ using examples with known targets. A prediction is written $\hat y=f_\theta(x)$; training adjusts parameters $\theta$ to reduce a loss. **Classification** predicts categories; **regression** predicts numerical values. Models include linear/logistic regression, trees, and neural networks. [Background: scikit-learn supervised learning](https://scikit-learn.org/stable/supervised_learning.html).

## Worked example: route support tickets

Suppose a shop has 1,000 historical tickets manually labeled by its support team:

| Input text | Human target |
|---|---|
| “I was charged twice for order 812.” | billing |
| “My parcel has not arrived.” | delivery |
| “The reset link has expired.” | account |
| “Please send an invoice.” | billing |

1. Split the records into 700 training, 150 validation, and 150 test tickets. Keep duplicate conversations in the same split. If the goal is predicting future traffic, use a chronological split instead.
2. Turn text into numerical features, such as word frequencies. Fit the vocabulary and preprocessing on training data only.
3. Train a classifier to assign probabilities to `billing`, `delivery`, and `account`.
4. Use validation data to choose settings and an escalation threshold.
5. Evaluate the final chosen system once on the held-out test set.

For a new ticket, “The payment went through twice,” an illustrative output might be:

```text
billing: 0.82
account: 0.11
delivery: 0.07
```

If the human target is `billing`, its cross-entropy contribution is $-\ln(0.82)\approx0.198$. If the model instead assigns the correct class probability 0.20, the loss is $-\ln(0.20)\approx1.609$. The larger penalty pushes training toward assigning more probability to correct targets. A softmax score of 0.82 does not by itself establish that 82% of similar predictions will be correct.

**Regression variation:** predict ticket resolution time in minutes. If actual times are `[10, 30, 50]` and predictions are `[15, 25, 60]`, mean absolute error is $(5+5+10)/3=6.67$ minutes.

## Advantages and limitations

| Advantages | Limitations |
|---|---|
| Direct connection between training targets and the task | Annotation takes time and can contain mistakes |
| Held-out labeled examples support clear evaluation | Historical labels may reflect inconsistent decisions |
| Simple baselines can be cheap and interpretable | New products or vocabulary can cause distribution shift |

These are practical trade-offs: label quality, generalization, and validation matter as much as the model family. [Background: Deep Learning, Chapter 5](https://www.deeplearningbook.org/contents/ml.html).

## What does it improve upon?

Compared with a manually written rule such as `if "charged" in text`, a learned classifier can combine multiple signals. Whether it handles “payment went through twice” depends on features and training coverage; learning does not automatically grant semantic understanding.

With too few labels, explore [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Semi-Supervised Learning|Semi-Supervised Learning]]. If the task is discovering unknown groups, consider [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Unsupervised Learning|Unsupervised Learning]]. Neither is a universal upgrade.

## Evaluate the right thing

For classification, inspect the confusion matrix, precision, recall, and per-class F1. Accuracy alone can hide a weak minority class. For example, a system always predicting “not urgent” is 98% accurate if only 2% of tickets are urgent, yet finds none of them. Choose metrics around the cost of mistakes. [Metric definitions: scikit-learn](https://scikit-learn.org/stable/modules/model_evaluation.html).

## Evidence and related notes

Sources are linked beside the claims and cataloged in the source register. Related: [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Deep Learning|Deep Learning]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/Practice and Recall|Practice and Recall]].
