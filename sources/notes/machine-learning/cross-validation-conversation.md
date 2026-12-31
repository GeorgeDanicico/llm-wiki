# Capture metadata

- Title: Cross-validation — conversation
- Captured: 2026-12-31
- Source type: User–AI assistant conversation (user's explanation, assistant's additions)
- Origin: Claude Code conversation in this repository on 2026-12-31. The user explained their understanding of cross-validation and then asked to save the result.
- Provenance note: The user's message is preserved verbatim. The assistant's reply is preserved verbatim except that its two wiki link targets were adjusted to resolve from this file and its closing remarks about saving were omitted. The part marked "Beyond the wiki" comes from the assistant's general knowledge, and no external source was consulted.

---

## 1. User

> cross validation is the process of dividing the training and validation sets, multiple times in a loop.

## 1. Assistant

> Mostly right: the repeated splitting is the core mechanism. Two things are missing: **you train a new model from scratch each round**, and **you average the validation scores** at the end. The purpose is to estimate how well your approach performs on unseen data, without relying on one lucky or unlucky split.
>
> **What the wiki has:** nothing on cross-validation yet. It does say to choose λ by the lowest *validation* error ([regularization](../../../wiki/machine-learning/regularization.md#choosing-lambda)) and to compare training and validation error to spot overfitting ([bias and variance](../../../wiki/machine-learning/bias-and-variance.md#telling-them-apart)). Cross-validation is a way to make that validation error more trustworthy.
>
> **Beyond the wiki** (general knowledge, not checked against a source):
>
> The most common form is **k-fold**. With k = 5, you split the data once into 5 equal parts (folds), then loop:
>
> | Round | Train on | Validate on |
> | --- | --- | --- |
> | 1 | folds 2, 3, 4, 5 | fold 1 |
> | 2 | folds 1, 3, 4, 5 | fold 2 |
> | ... | ... | ... |
> | 5 | folds 1, 2, 3, 4 | fold 5 |
>
> So the splits are usually not independent random divisions: each example is used for validation exactly once and for training k − 1 times. Repeated random splitting also exists, and is called *Monte Carlo* or *shuffle-split* cross-validation.
>
> - **Main use:** comparing models or settings. For example, run it for each λ, pick the one with the best average score, then usually retrain on all the training data.
> - **Test set:** keep it outside the loop. Once you use the validation scores to choose a setting, the winning score is slightly optimistic.
> - **Cost:** k folds means training k times, so it is less common for very large models.
> - **When random folds mislead:** time-ordered data should be validated on later data than it was trained on, and related records (such as several from one patient) should stay in the same fold.
>
> A tighter version of your definition: *cross-validation repeatedly trains a model on one part of the data and validates it on the rest, rotating the parts and averaging the scores to estimate performance on unseen data.*

## 2. User

> Capture it
