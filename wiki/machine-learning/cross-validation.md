# Cross-Validation

Cross-validation repeatedly trains a model on one part of the data and validates it on the rest, rotating the parts and averaging the scores. It estimates performance on unseen data without relying on one lucky or unlucky split. [Source](../../sources/notes/machine-learning/cross-validation-conversation.md#1-assistant)

The explanations on this page come from an AI assistant's general knowledge and are **unverified**; see [source status](#source-status-and-related-knowledge).

## How k-fold works

K-fold is the most common form. The data is split once into k equal parts, called folds. Each round trains a new model from scratch on k − 1 folds and validates it on the remaining one. With k = 5:

| Round | Train on | Validate on |
| --- | --- | --- |
| 1 | folds 2, 3, 4, 5 | fold 1 |
| 2 | folds 1, 3, 4, 5 | fold 2 |
| 3 | folds 1, 2, 4, 5 | fold 3 |
| 4 | folds 1, 2, 3, 5 | fold 4 |
| 5 | folds 1, 2, 3, 4 | fold 5 |

The k validation scores are then averaged. Each example is used for validation exactly once and for training k − 1 times. [Source](../../sources/notes/machine-learning/cross-validation-conversation.md#1-assistant)

Repeated random splitting also exists, and is called *Monte Carlo* or *shuffle-split* cross-validation. [Source](../../sources/notes/machine-learning/cross-validation-conversation.md#1-assistant)

## Using it to choose a model

The main use is comparing models or settings. To [choose lambda](regularization.md#choosing-lambda), for example:

- Run cross-validation for each candidate λ.
- Pick the value with the best average score.
- Usually, retrain on all the training data with that value.

Keep a separate test set outside the loop. Once the validation scores have been used to choose a setting, the winning score is slightly optimistic. [Source](../../sources/notes/machine-learning/cross-validation-conversation.md#1-assistant)

## Costs and limits

- **Cost:** k folds means training k times, so it is less common for very large models.
- **Time-ordered data:** validate on later data than the model was trained on, because random folds can mislead.
- **Related records:** keep them in the same fold, such as several records from one patient.

[Source](../../sources/notes/machine-learning/cross-validation-conversation.md#1-assistant)

## Refining the first definition

The user first described cross-validation as dividing the training and validation sets multiple times in a loop. The repeated splitting is right. The conversation added that a new model is trained each round, that the scores are averaged, and that in k-fold the splits come from rotating fixed folds rather than from independent random divisions. [User's wording](../../sources/notes/machine-learning/cross-validation-conversation.md#1-user) [Additions](../../sources/notes/machine-learning/cross-validation-conversation.md#1-assistant)

## Source status and related knowledge

This page synthesizes one user–AI assistant conversation. No external source was consulted, so its claims still need checking against a reference. No conflicting wiki claims were found. Cross-validation gives a more trustworthy validation error for the comparisons in [Bias and variance](bias-and-variance.md#telling-them-apart) and [L1 and L2 regularization](regularization.md#choosing-lambda).

Sources: [captured cross-validation conversation](../../sources/notes/machine-learning/cross-validation-conversation.md), library entry [Cross-validation — conversation](../library/notes/cross-validation.md)
