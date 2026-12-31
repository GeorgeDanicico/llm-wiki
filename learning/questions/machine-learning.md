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

## ML-REG-001 — What do L1 and L2 regularization add to the loss function, and which problem are they meant to reduce?

Source: [L1 and L2 regularization](../../wiki/machine-learning/regularization.md)

Expected points:

- They add λ times a penalty on the size of the weights to the prediction error.
- They are meant to reduce overfitting.
- Underfitting is a side effect of too much regularization, not something it fixes.

## ML-REG-002 — How do L1 and L2 differ in their penalty and their effect on the weights?

Source: [L1 and L2 regularization](../../wiki/machine-learning/regularization.md#l1-versus-l2)

Expected points:

- L1 (lasso) penalizes the sum of absolute weights and can push some weights to exactly 0, effectively selecting features.
- L2 (ridge) penalizes the sum of squared weights and shrinks them towards 0, rarely exactly 0.
- L1 suits cases where few features matter; L2 suits many small contributions or correlated features.

## ML-REG-003 — What happens when lambda is 0 and when it is too large, and how do you choose a value?

Source: [L1 and L2 regularization](../../wiki/machine-learning/regularization.md#choosing-lambda)

Expected points:

- At 0 there is no penalty, so the model is more prone to overfitting but does not necessarily overfit.
- Too large a value squeezes the weights towards 0 and the model underfits.
- Try non-negative values on a log scale and keep the one with the lowest validation error, not training error.
- Raising lambda usually lowers variance and raises bias.

## ML-CV-001 — What happens in each round of k-fold cross-validation, and what do you do with the results?

Source: [Cross-validation](../../wiki/machine-learning/cross-validation.md#how-k-fold-works)

Expected points:

- The data is split once into k equal folds.
- Each round trains a new model from scratch on k − 1 folds and validates it on the remaining fold.
- Each example is used for validation exactly once and for training k − 1 times.
- The k validation scores are averaged.

## ML-CV-002 — Why use cross-validation instead of a single training and validation split, and what does it cost?

Source: [Cross-validation](../../wiki/machine-learning/cross-validation.md)

Expected points:

- It estimates performance on unseen data without relying on one lucky or unlucky split.
- It requires training k times, so it is less common for very large models.

## ML-CV-003 — How would you use cross-validation to choose lambda, and why keep a separate test set?

Source: [Cross-validation](../../wiki/machine-learning/cross-validation.md#using-it-to-choose-a-model)

Expected points:

- Run cross-validation for each candidate value and pick the one with the best average score.
- Usually retrain on all the training data with the chosen value.
- The winning validation score is slightly optimistic because it was used to make the choice, so the test set stays outside the loop.

## ML-CV-004 — When can random folds give misleading results, and what should you do instead?

Source: [Cross-validation](../../wiki/machine-learning/cross-validation.md#costs-and-limits)

Expected points:

- For time-ordered data, validate on later data than the model was trained on.
- For related records, such as several from one patient, keep them in the same fold.

## ML-RF-001 — How does a random forest combine its trees for classification and for regression?

Source: [Random forests](../../wiki/machine-learning/random-forests.md#classification-and-regression-side-by-side)

Expected points:

- Every tree answers the same question.
- Classification takes a vote; scikit-learn does this by averaging class probabilities and picking the highest.
- Regression averages the trees' numeric predictions.

## ML-RF-002 — What makes the trees in a random forest different, and why does that help?

Source: [Random forests](../../wiki/machine-learning/random-forests.md#how-the-forest-works)

Expected points:

- Each tree trains on a random sample of rows drawn with replacement.
- Many forests also consider only a random subset of features at each split.
- Single deep trees tend to overfit, but different trees make different mistakes that partly cancel out when combined.

## ML-RF-003 — How does a decision tree choose its splits?

Source: [Random forests](../../wiki/machine-learning/random-forests.md#how-one-tree-is-built)

Expected points:

- It tries thresholds on the available features and keeps the best-scoring split, then repeats in each child until a stopping rule applies.
- Regression looks for the largest drop in squared error; classification looks for purer groups, usually measured with Gini impurity.
- The search is greedy: it does not check whether another split would lead to a better tree later.

## ML-RF-004 — What determines how deep a tree grows, and how can you limit it?

Source: [Random forests](../../wiki/machine-learning/random-forests.md#depth-and-features-used)

Expected points:

- By default, scikit-learn trees grow until leaves have identical targets or too few rows to split.
- `max_depth`, `min_samples_leaf`, and `min_samples_split` limit growth.
- Too shallow underfits, while very deep individual trees overfit.

## ML-RF-005 — What does a random forest's feature importance tell you, and what are its limits?

Source: [Random forests](../../wiki/machine-learning/random-forests.md#feature-importance)

Expected points:

- It reflects how much a feature's splits reduced error across all the trees.
- It does not show causation.
- Related features can share credit, and features with many distinct values can be favoured.
- Permutation importance on the test set is a useful cross-check.
