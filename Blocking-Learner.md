The Classifying Learner (or classifier) assigns a probability of duplication to a given pair of records.

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

In isolation the classifier solves the classical machine learning problem of binary classification: "Does this instance belong to class 1 or class 2?". 
In Lithodupe's classifier, each instance corresponds to a pair of records. 
The dissimilarity across many features are calculated with [[Dissimilarity Measures|https://github.com/CameronChandler/lithodupe-wiki/wiki/Dissimilarity-Measures]] which are then fed into a [machine learning model](#regularised-logistic-regression). 
If passed in with labels, the model can be `fit`, otherwise the model can make probabilistic predications for those pairs of records. 
Both of these facets are required by the [[Active Learner|https://github.com/CameronChandler/lithodupe-wiki/wiki/Active-Learner]] during training, and only the predictive capabilities are required during deduplication.

In order to perform deduplication, the [[Matcher|https://github.com/CameronChandler/lithodupe-wiki/wiki/Matcher]] first gets blocks from the [[Blocker|https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner]], and then asks the Classifier to make predictions for all pairwise comparisons within each block. 
When making predictions, the Classifier assigns a probability between 0 and 1 that represents how likely the given pair is to be duplicate.

### Performance Tips

Matrix size considerations
Model changing out
Overfitting? Regularisation?
Model speed (runtime)?
Accuracy - Other models?
Fake duplicate tweaking here?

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

# Details

### What is Regularised Logistic Regression?
Logistic Regression is a Machine Learning model that can predict the probability of an outcome once given relevant information. The Classifier's Logistic Regression model takes in information about the dissimilarity between two records and outputs a probability (between 0 and 1) of the pair actually representing the same record (being duplicate).


- We chose a simple model such that it was interpretable if the client wanted to go looking around for how predictions were made.
- The regularisation should also help remove the impact of irrelevant features (since we have so many features) and reduce overfitting
- This model should also be blazingly fast compared to neural networks or complex tree methods such as XGBoost. Not super vital for final fits but during training it's nice for the human to not have to wait more than a second or two between labellings. (Remember that we're trying to make best use of the human's time as it is the bottleneck/most valuable resource here.)
- Mention `StandardScaler`
We chose a regularised logistic regressionfor several reasons1it naturally gives a probability output or an output that can be interpreted as a probability2the regularisation ensuresthat it does not overfit and we often have hundreds of features many of which will be useless3it's simple and interpretable in place in case the clientonce to look at themand understand the coefficientsinsert example of understanding coefficients herefullit is very fastand this is important to maintain engagementduring the active learning process
The logistic regression modelcan be swapped out for any other kind of machine learning model that can output of probability between zero and one of duplication. The logistic regressiontakes ina pair of recordscalculates dissimilarity measuresjust similarity featuresto determine how different these records areor in what ways are these records different

### Feature Selection
The current method of feature selection could certainly use some workessentially we calculateimportant scoreswhich are measured as absolute value of the classifier's coefficientsof the logistic regression's coefficientswe simply then maintainfeatures that were assigned coefficients greater than 0.01this is unfortunatelyrelatively arbitraryand could certainly be improved uponhoweverit appears to be a sufficient heuristic to cut down on the number of features that we havesome experimentation has gone into investigatinglasso logistic regression which would instead force coefficients to be zero and maywork betterwith this particular method of feature selection
Why do we want to do feature selectionwellfeature selection will yield a simpler modeland hopefully remove many irrelevant features that can confuse the modelif the model has too many featuresit can often overfit to the datathis means that it will find spurious trends and correlationswhichcoincidental occurrences in the data simply because there are so many different ways for this to occurwhen really we only want the strongest signalsofcorrelations to persistthis will ensure that our model is more robustjunyuan differentdomains of data

### Fake Duplicates
One potential weakness of life to dupe is that if the model does not see any duplicates during trainingthen it will have zero understandingof what a duplicate is and what did you pick it looks liketherefore during the duplication timeit won't be able to identify clear duplicates that the classifier comes acrossFor these reasons it's important that we ensure the model has seen duplicates at some point during trainingit is for this reason that we actuallyinvent artificial duplicates for the model to fit on during training time.
These are created by randomly sampling from the training dataand then performing random changes to these sampled recordsthe original sampled record and its changed copy can now be considered duplicates of each otherso how do we make these random changeswell it depends on the data type of each columnso if it's a stringthen we can randomly insert or remove values from that stringif it's a floatwe can randomly add or remove from that plateeach column is modified with a certain probabilityand the extent of the change switch columnis also dependenton randomnessthis ensures thatchangesdistributed randomlyand changes are made to differing extentssuch that the classifier is exposed to as many different kinds of duplication as possiblewe of course wish to emulate what real duplication looks likewhich is a difficult problem on its ownbut through empirical experiencefrom anecdotal experiencethis appears to be what triplicatestypically look likesome random changesthis is supported by our domain knowledge of how duplication occurs which is typically from humans making typos when copying data overor potentially from data being rounded in particular wayswhere it shouldn't have beenor can even be certain values with droppedwere all copied over to different columns when they shouldn't have been

### Standard Scaler
We are using regularise logistic regressionthis machine learning model penalises coefficientsthat are too bigso our features have values of different sizesthen this penalty will apply differently across features which we don't wantwe want this penalty to be consistently appliedfor exampleif we have values in the millions we will likely need coefficients that are very tinymeanwhile if we have values that are very tiny we may need coefficients in the millionsthese coefficients will be heavily penalised and biassed by the model if they are too bigor maybe even be pushed too close to zero if they're too smalleither way is vital that we normalise our data beforethe regularisation penalties are appliedfor this reason we fita scalara scikit learn scalarto the data during the fitthis is savedand during the deduplication on new and different data sets the same scalarthat was fit during training is applied to the new data such that the modelistakingdata that it's familiar withhow my heart

# Example Usage

Initialise Classifier with a [[Data|https://github.com/CameronChandler/lithodupe-wiki/wiki/Data]] object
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

What improvements are left to make?

- Dimensionality Reduction?
- Model is not calibrated but probably doesn't need to be unless someone wants to interpret probability as a probability
- Little experimentation was tried with different models. We chose 
Perhaps 
- Consider renaming Classifier to model or something

[activelearner]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Active-Learner
[blockinglearner]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner
[classifyinglearner]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner
[data]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Data
[deduper]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Deduper
[dissimilarity measures]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Dissimilarity-Measures
[gui]: https://github.com/CameronChandler/lithodupe-wiki/wiki/GUI
[home]: https://github.com/CameronChandler/lithodupe-wiki/wiki
[how it works]: https://github.com/CameronChandler/lithodupe-wiki/wiki/how-it-works
[matcher]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Matcher
[performance]: https://github.com/CameronChandler/lithodupe-wiki/wiki/performance
[predicates]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Predicates
[user guide]: https://github.com/CameronChandler/lithodupe-wiki/wiki/user-guide
