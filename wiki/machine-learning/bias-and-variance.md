# Bias and Variance

Bias is being consistently wrong because the model is too simple. Variance is being inconsistent because the model is too sensitive to its particular training data. High bias leads to underfitting and high variance leads to overfitting. [Source](../../sources/notes/machine-learning/bias-and-variance-conversation.md#1-assistant)

The explanations on this page come from an AI assistant's general knowledge and are **unverified**; see [source status](#source-status-and-related-knowledge).

## Bias

Bias is error from assumptions that are too simple or too rigid, so the model cannot represent the real pattern. Fitting a straight line to data that follows a curve is an example: however much data is added, the line stays wrong in the same systematic way. [Source](../../sources/notes/machine-learning/bias-and-variance-conversation.md#1-assistant)

## Variance

Variance is how much the model's predictions would change if it were trained on a different sample of data. A high-variance model fits the noise as well as the signal, so small changes in the training data produce a noticeably different model. [Source](../../sources/notes/machine-learning/bias-and-variance-conversation.md#1-assistant)

## Underfitting, good fit, and overfitting

These three terms describe how well a model learns the real pattern in its training data versus memorizing random noise, and how well it performs on unseen data. [Source](../../sources/notes/machine-learning/model-fit-note.md)

The note does not define each term separately. Combined with the definitions above, they can be read as follows (**agent synthesis**):

- **Underfitting:** misses the real pattern, so it does poorly on both training and unseen data.
- **Good fit:** learns the real pattern without memorizing the noise, so it also does well on unseen data.
- **Overfitting:** memorizes noise along with the pattern, so it does well on training data but worse on unseen data.

## Telling them apart

| | High bias (underfitting) | High variance (overfitting) |
| --- | --- | --- |
| Training error | High | Low |
| Validation error | High, close to training error | Much higher than training error |
| Typical fixes | More flexible model, better features, less regularization | More data, more regularization, simpler model, ensembling such as bagging |

[Source](../../sources/notes/machine-learning/bias-and-variance-conversation.md#1-assistant)

## The tradeoff

For squared error, the expected error splits into three parts:

```text
expected error = bias² + variance + irreducible noise
```

Making a model more flexible usually lowers bias and raises variance, so the goal is the lowest total error on validation data. This is not absolute: very large neural networks can sometimes fit their training data perfectly and still generalize well, a behavior called *double descent*. [Source](../../sources/notes/machine-learning/bias-and-variance-conversation.md#1-assistant)

## Common misconception

The user first described bias as the model choosing a pattern that is not important for identifying or classifying something. The conversation corrected this, because relying on an unimportant pattern is a different problem from bias:

- If the pattern is random noise in the training set, the problem is closer to variance.
- If it is a real but misleading correlation, such as recognizing cows by the grass behind them, it is usually called a *spurious correlation* or *shortcut learning*.

The user's description of variance, learning so much from the training data that every small detail matters, was close to the definition above. [User's wording](../../sources/notes/machine-learning/bias-and-variance-conversation.md#1-user) [Correction](../../sources/notes/machine-learning/bias-and-variance-conversation.md#1-assistant)

## Source status and related knowledge

This page synthesizes one user–AI assistant conversation and one short user-supplied note whose original source was not stated. No external source was consulted, so the definitions, the error decomposition, the fixes, and the double-descent remark still need checking against a reference. No conflicting wiki claims were found. Related pages: [L1 and L2 regularization](regularization.md), which explains the regularization fixes listed above, [Cross-validation](cross-validation.md), which gives a more trustworthy validation error, and [Random forests](random-forests.md), which combine many decision trees.

Sources: [captured bias and variance conversation](../../sources/notes/machine-learning/bias-and-variance-conversation.md), [captured model-fit note](../../sources/notes/machine-learning/model-fit-note.md), library entry [Bias and variance — conversation](../library/notes/bias-and-variance.md)
