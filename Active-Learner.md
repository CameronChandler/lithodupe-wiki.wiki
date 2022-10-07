# Purpose

The Active Learner should be viewed as a manager of sorts; it is responsible for controlling the active learning process with the human expert. It decides what pairs to present to the expert and manages the [[blocker|https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner]] and [[classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]].

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

When training begins the [[GUI|https://github.com/CameronChandler/lithodupe-wiki/wiki/GUI]] is created which instantiates an Active Learner. The Active Learner is passed all of the training [[data|https://github.com/CameronChandler/lithodupe-wiki/wiki/Data]] and immediately starts preparing for learning. Learning preparation involves sampling pairs of records for human labelling, initialising the [[blocker|https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner]] and [[classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]], and generating the initial disagreement set.

During the training process, the Active Learner iteratively fits better models as more labels come in, and uses those better models to find better labels to present to the human. This is what makes the learning "active". At each step of the learning process the [[GUI|https://github.com/CameronChandler/lithodupe-wiki/wiki/GUI]] will pass labels to the Active Learner which then passes the next pair back to the [[GUI|https://github.com/CameronChandler/lithodupe-wiki/wiki/GUI]].

## Performance Tips

# Code Documentation
[[See code|https://github.com/CameronChandler/lithodupe/blob/main/lithodupe/active_learner.py]]

`ActiveLearner(data, random_state, unlabelled_size)`

| Parameter            | Type | Purpose |
| ---                  | ---        | ---     |
|               `data` | `Data` | Training data |
|       `random_state` | `Optional[int]`, _`default=None`_ | Can be set to fix randomness such that learning is repeatable |
|    `unlabelled_size` | `int`, _`default=1_000`_ | Initial number of unlabelled pairs to sample from the data. The disagreement set is formed from these pairs |

| Attribute       | Type | Purpose |
| ---             | ---  | ---     |
| `all_data`   | `Data` | This is all of the training data |
| `all_pairs`  | `list[Pair]` | All pairs (unlabelled or not) to be used in the training process - this is appended to throughout training |
| `data`       | `Data` | This is a subset of the data that is passed on to the classifier and blocker. It corresponds to the records in `all_pairs` |
| `unlabelled_pairs` | `list[Pair]` | Just the pairs from `all_pairs` that are currently unlabelled (and therefore candidates for the `disagreement_set`) |
| `classifier` | `ClassifyingLearner` | Assigns a probability of duplication to a given pair |
| `blocker`    | `BlockingLearner` | Segments the `data` into small blocks |
| `disagreement_set` | `list[Pair]` | A sorted list of pairs that the `blocker` and `classifier` "disagree" on. This is a subset of `unlabelled_pairs` |

| Method                         | Parameters | Purpose |
| ---                            | ---        | ---     |
|         **fit**(pairs, labels) | **pairs**: `list[Pair]`<br/>**labels**: `list[Label]` | Fits the `blocker` and `classifier` to the expert-provided `pairs` and `labels`. Recalculates `unlabelled_pairs` and `disagreement_set` |
| **gen_disagreement_set**(ratio) | **ratio**: `float`, _`default=1.5`_ | Generates the disagreement set consisting of pairs that the `blocker` and `classifier` disagree on. Sorts the pairs such that pairs with the most disagreement are first (weighted by the `ratio` of distinct:duplicate labelled pairs) |
|             **pop**(dupe_freq) | **dupe_freq**: `int`, _`default=5`_ | Return the next pair to be presented to the human expert. Normally this is the pair with the most disagreement, but every `dupe_freq` method calls it will instead return the pair with the highest probability of duplication (according to the `classifier`) |
| **supplement_unlabelled_pairs**(file_paths, num_pairs) | **file_paths**: `dict[str, str]`<br/>**num_pairs**: `int`, _`default=500`_ | Saves current model and instantiates a `Matcher` to find potential duplicates. These pairs are then added to `unlabelled_pairs` |
|           **save**(file_paths) | **file_paths**: `dict[str, str]` | Saves current model |
|           **load**(file_paths) | **file_paths**: `dict[str, str]` | Loads a model |

# Details

### How to sample unlabelled pairs?

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? 

# Example Usage

Some code blocks here showing the various ways to use the component may be nice
```py

```

# Future Work

What improvements are left to make?

Refactoring `supplement_unlabelled_pairs`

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
