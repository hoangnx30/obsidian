---
type: concept
status: active
created: 2026-11-30
updated: 2026-11-30
tags:
  - knowledge-base/personal
  - course/ai-engineer-bootcamp
  - ai/deep-learning
  - ai/architectures/cnn
  - ai/computer-vision
aliases:
  - "CNN"
  - "CNNs"
  - "Convolutional Neural Network"
---

# Convolutional Neural Networks

> Course map: [[Knowledge Base/02 Wiki/Personal/AI Engineering/index|AI Engineering Study Map]] · Sources: [[Knowledge Base/01 Sources/summaries/AI Engineer Bootcamp - Sources and Scope|Source register]]

## Core idea

A **Convolutional Neural Network (CNN)** learns filters that scan local neighborhoods of grid-like inputs. The same filter weights are reused at different positions. Images are a 2D example; sequences can use 1D convolutions. This is an architecture within [[Knowledge Base/02 Wiki/Personal/AI Engineering/Learning Paradigms/Deep Learning|Deep Learning]], not a separate learning paradigm. [Deep Learning, Chapter 9](https://www.deeplearningbook.org/contents/convnets.html).

## Worked example: apply a filter to an image

Treat the following numbers as a tiny grayscale image and a learned filter. Use stride 1, no padding, and bias 0:

```text
Image X:                  Filter K:
1  1  0  0                1  -1
1  1  0  0                1  -1
0  0  1  1
0  0  1  1
```

For each 2×2 image patch, multiply corresponding entries and sum:

```text
Top-left patch:          Patch one position to its right:
1  1                    1  0
1  1                    1  0

1×1 + 1×(-1)            1×1 + 0×(-1)
+ 1×1 + 1×(-1) = 0      + 1×1 + 0×(-1) = 2
```

The entire output feature map is:

```text
 0   2   0
 0   0   0
 0  -2   0
```

This filter responds to a left/right intensity difference. Apply ReLU, $\max(0,x)$, and the −2 becomes 0. Multiple filters learn different patterns; stacking layers expands the effective receptive field. The numbers here are hand-picked for teaching; training normally learns the filter weights.

Libraries commonly call this operation convolution while implementing cross-correlation, without flipping the filter. [Official Conv2d definition](https://docs.pytorch.org/docs/2.15/generated/torch.nn.Conv2d.html).

## Stride, padding, channels, and pooling

- **Stride:** distance the filter moves. A larger stride generally produces a smaller spatial output.
- **Padding:** added border values, often zeros, used to control output size and boundary handling.
- **Channels:** an RGB input has three; a standard filter combines information across all input channels.
- **Pooling:** summarizes neighborhoods. Max-pooling maps `[[1, 3], [2, 0]]` to 3. It can reduce resolution and sensitivity to small changes, while losing precise location information. Pooling is optional.

For dilation 1 and square dimensions, output width is:

$$O=\left\lfloor\frac{W+2P-K}{S}\right\rfloor+1$$

Our example gives $(4-2)/1+1=3$. A 32×32 RGB input with 16 standard 3×3 filters, stride 1, padding 1 produces 32×32×16 activations and has $(3\times3\times3+1)\times16=448$ trainable parameters including biases. Those weights are reused across the spatial grid. [Layer dimensions and parameter sharing: Stanford CS231n](https://cs231n.github.io/convolutional-networks/).

## What improves over a fully connected image layer?

Flattening a 32×32 RGB image gives 3,072 values. A dense layer with 100 units uses $3072\times100+100=307{,}300$ parameters. The convolution above uses 448. These layers produce different outputs, so this is a parameter-sharing illustration, not an equal-capability benchmark. CNNs encode a useful assumption: local patterns may be relevant at many positions.

## Advantages and limitations

| Advantages | Limitations |
|---|---|
| Local connections and shared filters reduce parameters | Local receptive fields need stacking or other mechanisms to connect distant regions |
| Good architectural fit for spatially local patterns | Downsampling can discard small details |
| Filters can detect similar patterns at different positions | Translation equivariance is approximate with boundaries/strides; it is not automatic invariance to rotation or scale |

A network can still learn shortcuts, such as recognizing a watermark instead of the pictured object. More filters do not guarantee meaningful features or better generalization.

## CNNs also work with text

For “the package arrived very late,” a 1D filter can scan short windows of token embeddings; pooling can retain a strong local signal for sentence classification. Kim's original text-CNN paper demonstrates convolution over word vectors for sentence classification. [Kim, 2014](https://arxiv.org/abs/1408.5882).

CNNs are not simply the next stage after LSTMs. A CNN emphasizes local shared patterns, an RNN carries a recurrent state, and a Transformer uses attention across allowed positions. The best architecture depends on the task.

## Evidence and related notes

Sources above accessed 2026-11-30. Examples and calculations are hypothetical. Related: [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/Recurrent Neural Networks|RNNs]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/NLP/Transformers|Transformers]], [[Knowledge Base/02 Wiki/Personal/AI Engineering/Practice and Recall|Practice and Recall]].
