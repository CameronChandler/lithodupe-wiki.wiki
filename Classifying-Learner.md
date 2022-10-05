# Purpose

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

In order to perform deduplication, the [[Matcher|https://github.com/CameronChandler/lithodupe-wiki/wiki/Matcher]] first gets blocks from the [[Blocker|https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner]], and then asks the Classifier to make predictions for all pair-wise comparisons within each block. 
When making predictions, the Classifier assigns a probability between 0 and 1 that represents how likely the given pair is to be duplicate.

Bullet points that cover purpose of component and its role in the larger context

When is the component created? Used? Deleted?

What are the inputs/outputs of this component?

Which other components does this component talk to? What do the interactions look like?

What are the main technical underpinnings in its design?

## Performance Tips

# Code Documentation
[[See code|https://github.com/CameronChandler/lithodupe/blob/main/lithodupe/classifying_learner.py]]

| Parameter            | Type | Purpose |
| ---                  | ---        | ---     |
|               `data` | `Data` |  |
|                  `C` | `float`, _`default=1.0`_ |  |
|       `random_state` | `Optional[int]`, _`default=None`_ |  |

| Attribute       | Type | Purpose |
| ---             | ---  | ---     |
| `` |  |  |

| Method                         | Parameters | Purpose |
| ---                            | ---        | ---     |
| **fit**(pairs, labels, num_fake_dupes) | **pairs**: `list[Pair]`<br/>**labels**: `list[Label]`<br/>**num_fake_dupes**: `int`, _`default=10`_ |  |
| **random_str_change**(val, prob) | **val**: `str`<br/>**prob**: `float`, _`default=0.05`_ |  |
|     **random_flt_change**(val) | **val**: `float` |  |
| **predict_label**(pairs, threshold) | **pairs**: `list[Pair]`<br/>**threshold**: `float`, _`default=0.5`_ |  |
|  **predict_prob**(pairs, size) | **pairs**: `list[Pair]`<br/>**size**: `int`, _`default=10_000`_ |  |
|           **save**(file_paths) | **file_paths**: `dict[str, str]` | Saves current model |
|           **load**(file_paths) | **file_paths**: `dict[str, str]` | Loads a model |

# Details

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? 

### Regularised Logistic Regression
- We chose a simple model such that it was interpretable if the client wanted to go looking around for how predictions were made.
- The regularisation should also help remove the impact of irrelevant features (since we have so many features) and reduce overfitting
- This model should also be blazingly fast compared to neural networks or complex tree methods such as XGBoost. Not super vital for final fits but during training it's nice for the human to not have to wait more than a second or two between labellings. (Remember that we're trying to make best use of the human's time as it is the bottleneck/most valuable resource here.)

# Example Usage

Some code blocks here showing the various ways to use the component may be nice
```py

```

# Future Work

What improvements are left to make?

- Model is not calibrated but probably doesn't need to be unless someone wants to interpret probability as a probability
- Little experimentation was tried with different models. We chose 
Perhaps 

[activelearner]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Active-Learner
[blockinglearner]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner
[classifyinglearner]:https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner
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
