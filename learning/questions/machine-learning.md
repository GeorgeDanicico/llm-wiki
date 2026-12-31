# Machine learning

Review questions for the [Machine learning](../../wiki/machine-learning/index.md) topic.

## ML-BV-001 — What do bias and variance mean, and which one leads to underfitting and which to overfitting?

Source: [Bias and variance](../../wiki/machine-learning/bias-and-variance.md)

Expected points:

- Bias is error from assumptions too simple or rigid to represent the real pattern; high bias leads to underfitting.
- Variance is how much predictions would change if the model were trained on a different sample; high variance leads to overfitting.

## ML-BV-002 — A model has low training error but much higher validation error. What is the likely problem, and what could you try?

Source: [Bias and variance](../../wiki/machine-learning/bias-and-variance.md#telling-them-apart)

Expected points:

- High variance, meaning overfitting.
- Try more data, more regularization, a simpler model, or ensembling such as bagging.
- With high bias, training error would also be high and close to validation error.

## ML-BV-003 — Why does adding more data not fix a straight line fitted to curved data?

Source: [Bias and variance](../../wiki/machine-learning/bias-and-variance.md#bias)

Expected points:

- The problem is bias: a straight line cannot represent the curve.
- The line stays wrong in the same systematic way however much data is added.
- A more flexible model or better features would help.

## ML-BV-004 — A classifier recognizes cows by the grass behind them. Why is this not what bias means here?

Source: [Bias and variance](../../wiki/machine-learning/bias-and-variance.md#common-misconception)

Expected points:

- It relies on a real but misleading correlation, called a spurious correlation or shortcut learning.
- Bias is being unable to represent the real pattern because the model's assumptions are too simple.
- If the unimportant pattern were random noise in the training set, the problem would be closer to variance.

## ML-BV-005 — How does expected squared error decompose, and how does model flexibility affect the parts?

Source: [Bias and variance](../../wiki/machine-learning/bias-and-variance.md#the-tradeoff)

Expected points:

- Expected error is bias squared plus variance plus irreducible noise.
- More flexibility usually lowers bias and raises variance, so choose the lowest total error on validation data.
- It is not absolute: very large neural networks can sometimes fit training data perfectly and still generalize well (double descent).

## ML-BV-006 — What do underfitting, good fit, and overfitting describe, and how do they differ?

Source: [Bias and variance](../../wiki/machine-learning/bias-and-variance.md#underfitting-good-fit-and-overfitting)

Expected points:

- They describe how well a model learns the real pattern versus memorizing random noise, and how well it performs on unseen data.
- Underfitting misses the real pattern and does poorly on both training and unseen data.
- A good fit learns the pattern without memorizing noise and also does well on unseen data.
- Overfitting memorizes noise, so it does well on training data but worse on unseen data.
