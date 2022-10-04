# Purpose

Classifying Learner is a trained LogisticRegression model used to decide weather two records in the dataset is distinct or duplicate.
The labels then are compared with the result of Blocking Learner, and the outputs of these two components will be sent to Active Learner to decide the final labels for those rows where Classifying Learner and Blocking Learning give different labels.

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

**inputs**: Pairs of data, each pair consists of two rows.

**outputs**: The label and possibility for each pair of data.

Classifying Learner receives the output from Blocking Learning as input where rows are blocked together with similar longitude and latitude.
Classifying Learner then compares each row with the other rows in the same block and comes out with the possibility these two rows are distinct and duplicate records and gives them a label base on the possibility.

Classifying Learner mainly uses the functions we define in dissimilarity_measures to transform the infomations contain in dataset to numerical data which could be used to train our LogisticRegression model.

The outputs of Classifying Learner are mainly used by Active Learner and Matcher.

Active Learner uses Classifying Learner to generate disagreement set where the labels from Classifying Learner and Blocking Learner are different, disagreement set will be used to further improve the profermance of our model. For more details, please refer to [Active Learner](https://github.com/CameronChandler/lithodupe-wiki/wiki/Active-Learner)

Matcher uses Classifying Learner to calculate the possibilities of pairs and classifies there pairs into different clusters base on the possibilities, each cluster contains rows are identified duplicate. For more details, please refer to [Matcher](https://github.com/CameronChandler/lithodupe-wiki/wiki/Matcher)

Main techinal methods involved in this class is LogisticRegression.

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
|                  `C` | `float`, `default=1.0` |  |
|       `random_state` | `Optional[int]`, `default=None` |  |

| Attribute       | Type | Purpose |
| ---             | ---  | ---     |
| `` |  |  |

| Method                         | Parameters | Purpose |
| ---                            | ---        | ---     |
| **fit**(pairs, labels, num_fake_dupes) | **pairs**: `list[Pair]`<br/>**labels**: `list[Label]`<br/>**num_fake_dupes**: `int`, `default=10` |  |
| **random_str_change**(val, prob) | **val**: `str`<br/>**prob**: `float`, `default=0.05` |  |
|     **random_flt_change**(val) | **val**: `float` |  |
| **predict_label**(pairs, threshold) | **pairs**: `list[Pair]`<br/>**threshold**: `float`, `default=0.5` |  |
|  **predict_prob**(pairs, size) | **pairs**: `list[Pair]`<br/>**size**: `int`, `default=10_000` |  |
|           **save**(file_paths) | **file_paths**: `dict[str, str]` |  |
|           **load**(file_paths) | **file_paths**: `dict[str, str]` |  |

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