# L1 and L2 Regularization

L1 and L2 regularization add a penalty on the size of a model's weights to its loss function. The purpose is to reduce overfitting, and λ (lambda) controls how strong the penalty is. [Source](../../sources/notes/machine-learning/regularization-conversation.md#1-assistant)

The explanations on this page come from an AI assistant's general knowledge and are **unverified**; see [source status](#source-status-and-related-knowledge).

## How the penalty works

```text
total loss = prediction error + λ × penalty
```

The model has to fit the data and also keep its weights small, so a large weight must earn its place by reducing the error enough. [Source](../../sources/notes/machine-learning/regularization-conversation.md#1-assistant)

## L1 versus L2

| | L1 (lasso) | L2 (ridge) |
| --- | --- | --- |
| Penalty | Sum of the absolute values of the weights | Sum of the squared weights |
| Effect | Can push some weights to exactly 0 | Shrinks weights towards 0, rarely exactly 0 |
| Useful when | Only a few features are expected to matter, as it effectively selects them | Many features each contribute a little, or features are correlated |

[Source](../../sources/notes/machine-learning/regularization-conversation.md#1-assistant)

## Choosing lambda

- **λ = 0:** there is no penalty, so the result is the original model. It is more prone to overfitting but does not necessarily overfit; a simple model with plenty of data may be fine.
- **λ too large:** the weights are squeezed towards 0, so the model becomes too simple and underfits.
- **In between:** λ can be any non-negative number, with no fixed upper limit. Values are usually tried on a log scale (0.001, 0.01, 0.1, 1) and the one with the lowest validation error is kept, not the lowest training error.

In terms of [bias and variance](bias-and-variance.md), raising λ usually lowers variance and raises bias. [Source](../../sources/notes/machine-learning/regularization-conversation.md#1-assistant)

## Common misconception

The user first described regularization as preventing both overfitting and underfitting. The conversation corrected this: regularization fights overfitting, and underfitting is the side effect of using too much of it. The user's account of the two extremes, no penalty at λ = 0 and possible underfitting when the penalty is too big, was right. [User's wording](../../sources/notes/machine-learning/regularization-conversation.md#1-user) [Correction](../../sources/notes/machine-learning/regularization-conversation.md#1-assistant)

## Source status and related knowledge

This page synthesizes one user–AI assistant conversation. No external source was consulted, so the comparison of L1 and L2 and the advice on choosing λ still need checking against a reference. No conflicting wiki claims were found; [Bias and variance](bias-and-variance.md#telling-them-apart) also lists more regularization as a fix for high variance and less as a fix for high bias. [Cross-validation](cross-validation.md#using-it-to-choose-a-model) describes how to compare λ values across several splits.

Sources: [captured regularization conversation](../../sources/notes/machine-learning/regularization-conversation.md), library entry [L1 and L2 regularization — conversation](../library/notes/regularization.md)
