---
type: concept
status: active
created: 2026-11-30
updated: 2026-11-30
tags:
  - knowledge-base/personal
  - course/ai-engineer-bootcamp
  - ai/ml/unsupervised
aliases:
  - "Unsupervised learning"
  - "Un supervisor learning"
---

# Unsupervised Learning

> Course map: [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|AI Engineering Study Map]] · Sources: [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope|Source register]]

## Core idea

Learn structure from inputs without externally supplied labels for the task. Clustering is one example; dimensionality reduction is another. “No labels” does not mean “no objective”: algorithms still optimize a specified criterion. [Background: An Introduction to Statistical Learning](https://www.statlearning.com/), especially its unsupervised-learning chapter.

## Worked example: discover support-ticket groups

Imagine 10,000 unlabeled tickets. For a small numerical illustration, represent each ticket by two features: counts of payment-related and delivery-related words.

| Ticket | Payment count | Delivery count |
|---|---:|---:|
| A: “Refund my payment” | 2 | 0 |
| B: “Payment failed” | 1 | 0 |
| C: “Parcel shipping delay” | 0 | 3 |
| D: “Delivery delay” | 0 | 2 |

Apply K-means with $k=2$:

1. Initialize two centers, say $(2,0)$ and $(0,3)$.
2. Assign each ticket to its nearest center using Euclidean distance.
3. Replace each center with the mean of its assigned tickets.
4. Repeat until assignments or centers stop changing substantially.

Here A/B produce center $(1.5,0)$ and C/D produce $(0,2.5)$. A new vector $(0,1)$ is 1.5 away from the second center and approximately 1.80 away from the first, so it joins the second cluster.

The algorithm returns **cluster IDs**, not business meanings. A human may inspect examples and name the groups “payment issues” and “delivery issues.” Setting $k=2$ already imposes a choice; the data has not independently proved that exactly two business categories exist. Real text usually needs richer features than these two counts. [Algorithm and assumptions: scikit-learn clustering](https://scikit-learn.org/stable/modules/clustering.html).

## Advantages and limitations

| Advantages | Limitations |
|---|---|
| Can explore a large collection before defining labels | Groups may reflect writing style rather than useful business topics |
| Useful for proposing categories for later annotation | Feature scaling, distance, and cluster-count choices affect results |
| Does not require manually labeling every training example | A mathematically compact cluster is not automatically meaningful |

For example, changing a feature from dollars to cents can make that feature dominate Euclidean distance unless scaling is handled. A “VIP complaint” ticket might contain both payment and shipping language, so a single cluster assignment may oversimplify it.

## What does it improve upon?

Compared with manually reading 10,000 tickets, clustering can suggest recurring themes to inspect. Compared with supervised learning, it removes the requirement to supply category labels up front, but also removes the direct training signal saying which category is correct. It solves a different problem rather than replacing classification.

## Evaluation and common mistakes

Check whether clusters are stable across seeds and samples; inspect representative and borderline examples. Silhouette scores describe separation under the chosen distance, not business usefulness. If trusted labels exist for evaluation, compare assignments with those labels using an appropriate external metric. [Evaluation guidance: scikit-learn clustering](https://scikit-learn.org/stable/modules/clustering.html).

An outlier is unusual under the chosen representation, not necessarily fraudulent or incorrect. A cluster is not proof of causation.

## Evidence and related notes

See the linked textbook and official clustering documentation. Related: [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Supervised Learning|Supervised Learning]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Self-Supervised Learning|Self-Supervised Learning]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Semi-Supervised Learning|Semi-Supervised Learning]].
