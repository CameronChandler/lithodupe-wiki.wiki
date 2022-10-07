# Purpose

The Blocking Learner (or blocker) enables Lithodupe to scale to datasets of any size. It blocks records with shared features that the [[classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]] can then perform a more fine-grained analysis on.

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

During training the Blocking Learner aims to find a minimal set of rules by which it groups (blocks) the training data. Each rule is enacted by a [[Predicate|https://github.com/CameronChandler/lithodupe-wiki/wiki/Predicates]] and corresponds to one disjoint partitioning of the data (into blocks). This means that with many different rules, there will be many disjoint partitionings which when pooled together create many overlapping blocks.

It is computationally intractable for the [[Classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]] to make predictions for all possible pairs of data in a given dataset. However, it can make predication for all possible pairs in smaller blocks of data. This is the primary motivation for blocking. (For more details see [Why Block the Data?](#why-block-the-data))

During deduplication the [[Matcher|https://github.com/CameronChandler/lithodupe-wiki/wiki/Matcher]] gets all of the unique blocks from the Blocker and forms clusters of duplicates from these blocks. Therefore each block ideally contains potential duplicates.

## Performance Tips

# Code Documentation
[[See code|https://github.com/CameronChandler/lithodupe/blob/main/lithodupe/blocking_learner.py]]

`BlockingLearner(data)`

| Parameter            | Type   | Purpose |
| ---                  | ---    | ---     |
|               `data` | `Data` | Data object |

| Attribute           | Type | Purpose |
| ---                 | ---  | ---     |
| `default_factories` | `list[PredicateFactory]` | Factories that are always included in `active_factories` |
| `all_factories`     | `list[PredicateFactory]` | All possible predicate factories |
| `all_predicates`    | `list[Predicate]`        | Instantiated predicates from `all_factories` |
| `active_factories`  | `list[PredicateFactory]` | Factories for predicates used for deduplication |
| `active_predicates` | `list[Predicate]`        | Instantiated predicates from `active_factories` |

| Method                         | Parameters | Purpose |
| ---                            | ---        | ---     |
|            **learning_init**() |  | Initialise all aforementioned predicate and factory attributes to enable learning |
|               **get_blocks**() |  | Get all blocks from all predicates |
|                **label**(pair) | **pair**: `Pair` | Labels `pair` as duplicate or not |
|         **fit**(pairs, labels) | **pairs**: `list[Pair]`<br/>**labels**: `list[Label]` | Fits the `blocker` to the expert-provided `pairs` and `labels` |
|           **save**(file_paths) | **file_paths**: `dict[str, str]` | Saves current model |
|           **load**(file_paths) | **file_paths**: `dict[str, str]` | Loads a model |

# Details

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? 

### Why Block the Data?

### What makes a good block?
- We don't care so much about blocking too much, we care about coverage. Coverage is definitely the key term.

### How to choose the best blocks
Greedily, not necessarily optimal

### Saving and Loading with Factories

# Example Usage

Some code blocks here showing the various ways to use the component may be nice
```py

```

# Future Work

What improvements are left to make?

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
