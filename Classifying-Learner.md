<p align="left"> 
<img alt="Classifying Learner" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/classifier.png" width="10%">
</p>

The Classifying Learner (or classifier) assigns a probability of duplication to a given pair of records.

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

The classifier tackles the classical machine learning problem of binary classification: "Does this instance belong to class 1 or class 2?". 
In Lithodupe each instance corresponds to a pair of records. 
Feature dissimilarities are calculated with [Dissimilarity Measures] which are then fed into the [machine learning model](#regularised-logistic-regression). 
If passed in with labels the model can be `fit`, otherwise the model can make probabilistic predictions for pairs of records. Both of these capabilities are utilised by the [Active Learner] during training, and only the predictive capabilities are required during deduplication.

<p align="center"> 
<img alt="Classifying Learner" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/diagram_classifier.png" width="46%">
<img alt="Classifying Learner" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/Line.png" width="6%">
<img alt="Classifying Learner" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/diagram_classifier2.png" width="46%">
</p>

In order to perform deduplication, the [Matcher] first gets blocks from the [Blocker], and then asks the Classifier to make predictions for all pairwise comparisons within each block. 
The Classifier assigns a probability between 0 and 1 that represents how likely a given pair of records is to be duplicate.

<p align="center"> 
<img alt="Classifying Learner" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/prediction.png" width="60%">
</p>

# Code Documentation
[[See code|https://github.com/CameronChandler/lithodupe/blob/main/lithodupe/classifying_learner.py]]

`ClassifyingLearner(data, C, random_state)`

| Parameter            | Type | Purpose |
| ---                  | ---        | ---     |
|               `data` | `Data` | Data object |
|                  `C` | `float`, _`default=1.0`_ | Regularisation hyperparameter for the Logistic Regression |
|       `random_state` | `Optional[int]`, _`default=None`_ | Can be set to fix randomness such that learning is repeatable |

| Attribute       | Type | Purpose |
| ---             | ---  | ---     |
| `classifier` | `LogisticRegression` | This is the machine learning "classifier" part of the class |
| `all_features` | `list[Feature]` | This is a list of all possible features, (a `Feature` is the combination of a `DissimilarityMeasure` and a `str` column name) |
| `selected_features` | `list[Feature]` | List of currently used features |
| `scaler` | `StandardScaler` | Scales data before it is fed into the `classifier` |

| Method                         | Parameters | Purpose |
| ---                            | ---        | ---     |
| **fit**(pairs, labels, num_fake_dupes) | **pairs**: `list[Pair]`<br/>**labels**: `list[Label]`<br/>**num_fake_dupes**: `int`, _`default=10`_ | Fits the `classifier` to the expert-provided `pairs` and `labels`. Also creates `num_fake_dupes` artificial duplicates to supplement the training |
| **predict_label**(pairs, threshold) | **pairs**: `list[Pair]`<br/>**threshold**: `float`, _`default=0.5`_ | Predict duplication label for each pair according to a given probability `threshold` |
|  **predict_prob**(pairs, size) | **pairs**: `list[Pair]`<br/>**size**: `int`, _`default=10_000`_ | Predict probability of duplication, will make predictions in chunks of a given `size` to avoid Memory Errors |
|           **save**(file_paths) | **file_paths**: `dict[str, str]` | Saves current model |
|           **load**(file_paths) | **file_paths**: `dict[str, str]` | Loads a model |

### Performance Tips

There is a lot of room for performance improvements here.
- If `_gen_X` is generating MemoryErrors then the `size` in `predict_prob` may need to be reduced. It chunks predictions into batches of the given `size` so reducing it can avoid using too much memory.
- Fake duplicates are generated under the assumption that any column can be modified and two records can still be duplicates. If this assumption is false then `_randomly_change` will need to be adjusted to reflect that.
- Many considerations can be made with improving the classifier model itself (which is currently a scikit-learn `LogisticRegression`):
    - The regularisation parameter `C` should be chosen through thorough hyperparameter tuning
    - A different model altogether could likely yield much better results (see [Investigate Other Machine Learning Models](#investigate-other-machine-learning-models))

# Details

### Why Create Fake Duplicates?
One key weakness in Lithodupe is that if it does not see any duplicates during training, then it has little understanding of what duplicates look like. This means that at deduplication time it won't be able to identify duplicates very well. For this reason it is important that the model always sees some duplicates during training. This motivates the creation of artificial duplicates.

If less than 10 duplicates exist in the training set, the Classifier will create some fake duplicates to supplement training. Seed records are sampled from the data, and then undergo random changes to create a new record that should still be considered duplicate of the original. This involves randomly adding and removing characters from strings, and adding noise to numeric columns. Chance dictates how many columns are modified, which columns are modified, and the extent to which modification occurs. This encourages a diverse gallery of what duplication can look like such that the Classifier has more information to learn from.

### Feature Selection
Every time the Classifier is `fit` it performs a round of feature selection. The current feature selection process is very rudimentary and could certainly be improved upon. The absolute value of the Logistic Regression's weights are taken proxy importance scores for each feature. The Classifier then retains features with scores above 0.01. This value is relatively arbitrary, however appears to work as a sufficient heuristic for this use case. Some experimentation has gone into investigating Lasso rather than the implemented Ridge Regression as it would push coefficients to exactly zero and act as feature selection directly: Results were inconclusive.

### What is Regularised Logistic Regression?
Logistic Regression is a Machine Learning model that can predict the probability of an outcome once given relevant information. The Classifier's Logistic Regression model takes in information about the dissimilarity between two records and outputs a probability (between 0 and 1) of the pair actually representing the same record (being duplicate).

Lithodupe's Logistic Regression takes $n$ [Dissimilarity Measures] between a given pair, and puts these in a list called a "feature vector" (below denoted as $x$). It will then calculate a weighted sum of these features to create a "Total Dissimilarity":

$$\text{Total Dissimilarity }=x_0\beta_0 + x_1\beta_1 + \cdots + x_n\beta_n = \sum_{i=1}^n x_i\beta_i = x'\beta$$

Note that the model learns the weights ( $\beta$ ) during training. This Total Dissimilarity can now be converted directly into a predicted probability of duplication. High dissimilarities indicate a low probability of duplication, low dissimilarities indicate high probabilities of duplication (read more at [[Wikipedia|https://en.wikipedia.org/wiki/Logistic_regression]]).

<p align="center"> 
<img alt="Classifying Learner" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/dissim2prob.PNG" width="60%">
</p>

The word "regularised" indicates that a **penalty** is applied to the model to help avoid **overfitting** **Overfitting** is when a model fits too strongly to the training data, so strongly that it fails to make good predictions. A classic example of overfitting is given on the right below where a model can fit well to given data points, but will not perform well on future predictions. 

<p align="center"> 
<img alt="Classifying Learner" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/overfit1.png" width="40%">
<img alt="Classifying Learner" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/overfit2.png" width="40%">
</p>

To avoid overfitting we can apply a complexity **penalty**, thus encouraging simpler models. In Lithodupe overfitting can pose a large problem. Because there are so many variables the Logistic Regression is prone to pick up spurious relationships in the training data and make bad future predictions. The added regularisation penalty should help avoid this and ensure that predictions are robust. With regularisation, the simpler model on the left above can be attained.

### Why Use Regularised Logistic Regression?
- Logistic Regression is a very simple and **interpretable** model. This means that we can look directly at the coefficients of the model to see how it works. For example, the weight associated with the long-lat distance feature should be negative to indicate that greater distances decrease the probability of duplication. If it was positive then this indicates a problem with the labelling or training procedure.
- Since the model is so simple it should be **very fast**, especially as compared to neural networks or advanced tree-based methods such as XGBoost. This characteristic is not particularly important for a final fit, but during training it is key that the human expert is not waiting around for the model to fit in between providing labels. Remember that Lithodupe aims to efficiently utilise the human expert's time.
- The regularised form of the model was selected to reduce the impact of **overfitting** on **irrelevant features**. This is especially important since there are so many features for the model to consider.

### Standard Scaler
The nature of Regularised Logistic Regression's penalty is that coefficients are pulled towards 0. Consider two hypothetical features that have equal importance: Feature 1 contains values up to 1.0; Feature 2 contains values up to 1,000,000. Logistic Regression would likely give Feature 1 a large weight and Feature 2 a small weight such that they give equal contribution to the Total Dissimilarity, (recall that the contribution looks like $x_i \times \beta_i$). The regularisation would then have a large effect on the large coefficient and a small effect on the small coefficient - this is not desirable. For this reason it is important the the data is normalised before entering the model. A `StandardScaler` is fit during training and saved with the Logistic Regression for deduplication on test data.

# Example Usage

Initialise Classifier with a [Data] object
```py
from lithodupe.classifying_learner import ClassifyingLearner
from lithodupe.data import Data
data = Data(file_paths={'data_input': 'your/file/path/here.csv'})
classifier = ClassifyingLearner(data)
```

Fit Classifier with training pairs and labels
```py
from lithodupe._typing import Label
pairs = [(0, 1), (0, 2), (4, 3)]
labels = [Label.DISTINCT, Label.DUPLICATE, Label.DISTINCT]
classifier.fit(pairs, labels)
```

Predict the duplication probability of pairs
```py
pairs = [(0, 1), (0, 2), (4, 3)]
classifier.predict_prob(pairs)
>>> array([0.1, 0.8, 0.4])
```

Predict the labels of pairs
```py
pairs = [(0, 1), (0, 2), (4, 3)]
classifier.predict_label(pairs)
>>> [Label.DISTINCT, Label.DUPLICATE, Label.DISTINCT]
```

Save the Classifier
```py
file_paths = {'classifying_learner': 'your_classifying_learner.pkl'}
classifier.save(file_paths)
```

Load the Classifier
```py
file_paths = {'classifying_learner': 'your_classifying_learner.pkl'}
classifier.load(file_paths)
```

# Future Work

### Investigate Other Machine Learning Models
Regularised Logistic Regression was selected as the classifying model for many reasons (see [Why Use Regularised Logistic Regression](#why-use-regularised-logistic-regression)), however it is not necessarily the best in terms of performance. Anecdotally, it appears that many of the key factors in determining the duplication of a given pair have non-linear effects. For example, the jump in dissimilarity from 0 to 0.1 is huge as it signifies the difference between being exactly identical and not. This small jump is probably more significant that a jump in dissimilarity from 0.1 to 10. For this reason a non-linear machine learning classifier such as [[Random Forest|https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html]] may greatly improve the Classifier's performance.

### Dimensionality Reduction
With so many features the classifier is prone to overfitting despite strong regularisation. Dimensionality reduction could be considered to remove irrelevant features from ever being considered. This was not implemented as it would likely first require major refactoring of the Classifying class to allow arbitrary pipeline changes. Note that any such transformations must be able to be saved and loaded consistently.

### Rename Classifier
As a miniscule almost irrelevant side note: The `ClassifyingLearner` currently has a classifier (being the `LogisticRegression`). This is potentially confusing for developers coming onto the project and should likely be changed to `ClassifyingLearner` having a `model`. This has not been done thus far to avoid introducing bugs.

### Model Calibration
As another unimportant note, the output of a logistic regression is not really a good measure of duplication probability. This is because the model has not been calibrated. This means that a prediction of 0.5 may really correspond to a 90% probability of duplication, or even 10%. This should not really effect model performance, but for consistency and interpretability it may be worth calibrating the classifier. (See [[this link|https://scikit-learn.org/stable/modules/calibration.html]] for more information).

[Active Learner]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Active-Learner
[Blocker]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner
[Classifier]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner
[data]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Data
[Data]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Data
[deduper]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Deduper
[Deduper]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Deduper
[Dissimilarity Measures]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Dissimilarity-Measures
[GUI]: https://github.com/CameronChandler/lithodupe-wiki/wiki/GUI
[home]: https://github.com/CameronChandler/lithodupe-wiki/wiki
[how it works]: https://github.com/CameronChandler/lithodupe-wiki/wiki/how-it-works
[Matcher]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Matcher
[performance]: https://github.com/CameronChandler/lithodupe-wiki/wiki/performance
[predicates]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Predicates
[Predicates]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Predicates
[predicate]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Predicates
[Predicate]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Predicates
[User Guide]: https://github.com/CameronChandler/lithodupe-wiki/wiki/user-guide
