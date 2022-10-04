# Overview

Bullet points that cover purpose of component and its role in the larger context

When is the component created? Used? Deleted?

What are the inputs/outputs of this component?

Which other components does this component talk to? What do the interactions look like?

What are the main technical underpinnings in its design?

**inputs**: Pairs of data, each pair consists of two rows.

**outputs**: The label and possibility for each pair of data.

Classifying Learner receives the output from Blocking Learning as input where rows are blocked together with similar longitude and latitude.
Classifying Learner then compares each row with the other rows in the same block and comes out with the possibility these two rows are distinct and duplicate records and gives them a label base on the possibility.

Classifying Learner mainly uses the functions we define in dissimilarity_measures to transform the infomations contain in dataset to numerical data which could be used to train our LogisticRegression model.

The outputs of Classifying Learner are mainly used by Active Learner and Matcher.

Active Learner uses Classifying Learner to generate disagreement set where the labels from Classifying Learner and Blocking Learner are different, disagreement set will be used to further improve the profermance of our model. For more details, please refer to [Active Learner](https://github.com/CameronChandler/lithodupe-wiki/wiki/Active-Learner)

Matcher uses Classifying Learner to calculate the possibilities of pairs and classifies there pairs into different clusters base on the possibilities, each cluster contains rows are identified duplicate. For more details, please refer to [Matcher](https://github.com/CameronChandler/lithodupe-wiki/wiki/Matcher)

Main techinal methods involved in this class is LogisticRegression.

## This component is consisted of functions listed below.

**init**

Initialize the class and create initial fit

**_gen_all_features**

Generate a list of all possible features (to be selected from)

**fit**

Fit ClassifyingLearner to expert-labelled data

**_feature_selection**

Select the features we will use to train the model according to their importance.

**_gen_X**

Generate feature matrix (Nxk) for N pairs and k features

**_gen_fake_dupes**

create some fake duplicate rows

**_randomly_change**

Make random changes to a row such that it is a non-identical duplicate of the original

**predict_label**

Predict label for each pair of two rows

**predict_prob**

Predict probability of duplication for each pair

**save**

Saves state of classifying learner

**load**

Loads state of classifying learner

# Purpose

Classifying Learner is a trained LogisticRegression model used to decide weather two records in the dataset is distinct or duplicate.
The labels then are compared with the result of Blocking Learner, and the outputs of these two components will be sent to Active Learner to decide the final labels for those rows where Classifying Learner and Blocking Learning give different labels.

# Details

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? What improvements are left to make?

## init

Initialize the class and create initial fit

## _gen_all_features

Generate a list of all possible features (to be selected from)

## fit

Fit ClassifyingLearner to expert-labelled data

## _feature_selection

Select the features we will use to train the model according to their importance.

## _gen_X

Generate feature matrix (Nxk) for N pairs and k features

## _gen_fake_dupes

create some fake duplicate rows

## _randomly_change

Make random changes to a row such that it is a non-identical duplicate of the original

## predict_label

Predict label for each pair of two rows

## predict_prob

Predict probability of duplication for each pair

## save

Saves state of classifying learner

## load

Loads state of classifying learner

# Example Use Cases

Some code blocks here showing the various ways to use the component may be nice

# See Also

Perhaps include some links to other wiki pages here that the reader may like to check out next

# References

(If there are any - otherwise just delete)





# Purpose

One to two sentences on what the component does or is for.

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

Bullet points that cover purpose of component and its role in the larger context

When is the component created? Used? Deleted?

What are the inputs/outputs of this component?

Which other components does this component talk to? What do the interactions look like?

What are the main technical underpinnings in its design?

## Performance Tips

# Code Documentation
[See code](https://github.com/CameronChandler/lithodupe/blob/main/lithodupe/active_learner.py)

| Parameter            | Type | Purpose |
| ---                  | ---        | ---     |
|               `data` | `Data` |  |
|       `random_state` | `Optional[int]`, `default=None` |  |
|    `unlabelled_size` | `int`, `default=1_000` |  |

| Attribute       | Type | Purpose |
| ---             | ---  | ---     |
| `` |  |  |

| Method                         | Parameters | Purpose |
| ---                            | ---        | ---     |
|  `supplement_unlabelled_pairs` | **file_paths**: `dict[str, str]`<br/>**num_pairs**: `int`, `default=500` |  |
|                          `fit` | **pairs**: `list[Pair]`<br/>**labels**: `list[Label]` |  |
|         `gen_disagreement_set` | **ratio**: `float`, `default=1.5` |  |
|           `disagreement_score` | **triplet**: `tuple[Pair, Label, float]` |  |
|                          `pop` | **dupe_freq**: `int`, `default=5` |  |
|                         `save` | **file_paths**: `dict[str, str]` |  |
|                         `load` | **file_paths**: `dict[str, str]` |  |

# Details

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? 

# Example Usage

Some code blocks here showing the various ways to use the component may be nice
```py

```

# Future Work

What improvements are left to make?

# See Also

Perhaps include some links to other wiki pages here that the reader may like to check out next