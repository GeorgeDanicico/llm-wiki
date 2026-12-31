# Random Forests

A random forest trains many decision trees on the same question and combines their answers. Classification forests vote and regression forests average. Prediction is the main job; feature importance is a useful by-product. [Source](../../sources/notes/machine-learning/random-forests-conversation.md#1-assistant)

The explanations on this page come from an AI assistant's general knowledge and are **unverified**; see [source status](#source-status-and-related-knowledge).

## Classification and regression side by side

```text
        CLASSIFICATION                         REGRESSION
 Will this house sell quickly?         What price will it sell for?
     |         |         |                |         |         |
  Tree 1    Tree 2    Tree 3           Tree 1    Tree 2    Tree 3
     |         |         |                |         |         |
    Yes        No       Yes             $300k     $340k     $320k
     |         |         |                |         |         |
     +---------+---------+                +---------+---------+
               |                                    |
          Take a vote                        Take the average
          2 yes, 1 no                        $960k / 3 trees
               |                                    |
        Prediction: yes                     Prediction: $320k
```

The vote is a simplification: scikit-learn's classifier averages the trees' class probabilities and picks the highest. [Source](../../sources/notes/machine-learning/random-forests-conversation.md#1-assistant)

## How the forest works

1. Each tree gets a random sample of the training rows, drawn with replacement, so some rows repeat and others are left out.
2. Each tree is grown by repeatedly choosing the split that best separates the answers. Many forests consider only a random subset of features at each split, which makes the trees more varied.
3. A new row follows the questions in each tree down to a leaf. A regression leaf gives the average target of its training rows; a classification leaf gives their class proportions.
4. The trees' answers are combined. A single deep tree tends to overfit, but different trees make different mistakes, which partly cancel out.

[Source](../../sources/notes/machine-learning/random-forests-conversation.md#1-assistant)

## How one tree is built

A decision tree is a set of nested if/else questions learned from the data. Starting with all of the tree's rows in one node, the algorithm:

1. Tries thresholds on the available features, such as `income <= 4.5`.
2. Scores each split. Regression looks for the largest drop in squared error; classification looks for purer groups, usually measured with Gini impurity.
3. Keeps the best split and sends the rows left or right.
4. Repeats in each child until a stopping rule applies.

For example, splitting these districts at `income <= 4.5` puts similar values together. If the tree stopped there, it would predict $110k on the left and $310k on the right.

| Income | Value | Side |
| --- | --- | --- |
| 2 | $100k | Left |
| 3 | $120k | Left |
| 6 | $300k | Right |
| 8 | $320k | Right |

The search is *greedy*: it takes the best split now without checking whether another would lead to a better tree later. [Source](../../sources/notes/machine-learning/random-forests-conversation.md#2-assistant)

## Depth and features used

Training determines which features a tree uses and, unless limited, how deep it grows. By default, scikit-learn trees grow until their leaves have identical targets or too few rows to split, which usually makes them deep. These settings limit growth:

- `max_depth`: the maximum number of questions from root to leaf.
- `min_samples_leaf`: the minimum number of rows in each leaf.
- `min_samples_split`: the minimum number of rows needed to split a node.

Too shallow underfits, while very deep individual trees overfit. To inspect a fitted scikit-learn forest:

```python
from sklearn.tree import export_text

tree = forest.estimators_[0]
print(tree.get_depth(), tree.get_n_leaves())
print({X.columns[i] for i in tree.tree_.feature if i >= 0})
print(export_text(tree, feature_names=list(X.columns), max_depth=2))
```

The set shows which features the tree uses, and `export_text` prints its questions; here `max_depth=2` only shortens the printout. [Source](../../sources/notes/machine-learning/random-forests-conversation.md#2-assistant)

In scikit-learn, `RandomForestRegressor` considers all features at every split by default, so its trees differ mainly through their row samples. Setting `max_features="sqrt"` or `max_features=1/3` adds variety. [Source](../../sources/notes/machine-learning/random-forests-conversation.md#1-assistant)

## Feature importance

`feature_importances_` reflects how much each feature's splits reduced error across all the trees, and the scores add up to 1. Read them with care:

- Important does not mean causal; the feature only helped this model predict.
- Related features can share credit, so each may look less important than it is.
- The scores can favour features with many distinct values. As a cross-check, `permutation_importance` on the test set shuffles one feature at a time and measures how much the score drops.

[Source](../../sources/notes/machine-learning/random-forests-conversation.md#1-assistant)

## Refining the first definition

The user first described random forests as creating decision trees to find out different things and reveal the most important features. The conversation confirmed that forests can report feature importance, but corrected the first part: every tree answers the same question from a slightly different view of the data. [User's wording](../../sources/notes/machine-learning/random-forests-conversation.md#1-user) [Correction](../../sources/notes/machine-learning/random-forests-conversation.md#1-assistant)

## Source status and related knowledge

This page synthesizes one user–AI assistant conversation. No external source was consulted and the example code was not run, so the claims, especially scikit-learn's defaults, still need checking against its documentation. The house and district figures are invented illustrations. No conflicting wiki claims were found. [Bias and variance](bias-and-variance.md#telling-them-apart) lists ensembling such as bagging as a fix for high variance; a random forest applies that idea to decision trees (**agent synthesis**).

Sources: [captured random forests conversation](../../sources/notes/machine-learning/random-forests-conversation.md), library entry [Random forests — conversation](../library/notes/random-forests.md)
