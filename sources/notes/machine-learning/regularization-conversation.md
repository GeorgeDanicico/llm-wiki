# Capture metadata

- Title: L1 and L2 regularization — conversation
- Captured: 2026-12-31
- Source type: User–AI assistant conversation (user's explanation, assistant's corrections)
- Origin: Claude Code conversation in this repository on 2026-12-31. The user explained their understanding of L1 and L2 regularization and then asked to save the result.
- Provenance note: The user's message is preserved verbatim, including typos. The assistant's reply is preserved verbatim except that its one wiki link target was adjusted to resolve from this file and its closing remarks about saving were omitted. The part marked "Beyond the wiki" comes from the assistant's general knowledge, and no external source was consulted.

---

## 1. User

> regularization l1 and l2 are some rules that are added to the loss function so that the model is not overfitting or underfitting, by chosing usually a lambda between 0 and some numbers. if it is 0, it is prone to overfitting as the rule does not add any penalty, and the if the penalty is too big it might make the model underfit

## 1. Assistant

> Your understanding is mostly right, including what happens at both ends of lambda. One point needs correcting: regularization fights **overfitting**, not underfitting. Underfitting is the side effect of using too much of it.
>
> **What the wiki says:** [Bias and variance](../../../wiki/machine-learning/bias-and-variance.md#telling-them-apart) lists more regularization as a fix for high variance and less as a fix for high bias, which matches your lambda reasoning. It doesn't explain L1 or L2.
>
> **Beyond the wiki** (general knowledge, not checked against a reference):
>
> The "rule" is a penalty on the size of the model's weights, added to the loss:
>
> ```text
> total loss = prediction error + λ × penalty
> ```
>
> The model now has to fit the data *and* keep its weights small, so a large weight must earn its place by reducing the error enough.
>
> | | L1 (lasso) | L2 (ridge) |
> |---|---|---|
> | Penalty | Sum of absolute weights, Σ\|w\| | Sum of squared weights, Σw² |
> | Effect | Can push some weights to exactly 0 | Shrinks weights towards 0, rarely exactly 0 |
> | Useful when | You expect only a few features to matter, as it effectively selects them | Many features each contribute a little, or features are correlated |
>
> **Choosing lambda**
> - **λ = 0:** there is no penalty, so you get the original model. It is *more prone* to overfitting, but won't necessarily overfit: a simple model with plenty of data may be fine.
> - **λ too large:** the weights are squeezed towards 0, so the model becomes too simple and underfits.
> - **In between:** λ can be any non-negative number, with no fixed upper limit. You usually try values on a log scale (0.001, 0.01, 0.1, 1, ...) and keep the one with the lowest validation error, not training error.
>
> In bias and variance terms, raising λ usually lowers variance and raises bias.
>
> **In one sentence:** L1 and L2 add a penalty on weight size to the loss to reduce overfitting, and λ controls how strong that penalty is.

## 2. User

> Save it
