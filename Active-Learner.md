# Purpose

The Active Learner is responsible for controlling the active learning process with the human expert. It decides what pairs to present to the expert and manages the [[blocker|https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner]] and [[classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]].

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

When training begins the [[GUI|https://github.com/CameronChandler/lithodupe-wiki/wiki/GUI]] is created which instantiates an Active Learner. The Active Learner is passed all of the training [[data|https://github.com/CameronChandler/lithodupe-wiki/wiki/Data]] and immediately starts preparing for learning. Learning preparation involves sampling pairs of records for human labelling, initialising the [[blocker|https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner]] and [[classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]], and generating the initial disagreement set.

Bullet points that cover purpose of component and its role in the larger context

When is the component created? Used? Deleted?

What are the inputs/outputs of this component?

Which other components does this component talk to? What do the interactions look like?

What are the main technical underpinnings in its design?

## Performance Tips

# Code Documentation
[[See code|https://github.com/CameronChandler/lithodupe/blob/main/lithodupe/active_learner.py]]

| Parameter            | Type | Purpose |
| ---                  | ---        | ---     |
|               `data` | `Data` |  |
|       `random_state` | `Optional[int]`, _`default=None`_ |  |
|    `unlabelled_size` | `int`, `default=1_000` |  |

| Attribute       | Type | Purpose |
| ---             | ---  | ---     |
| `` |  |  |

| Method                         | Parameters | Purpose |
| ---                            | ---        | ---     |
| **supplement_unlabelled_pairs**(file_paths, num_pairs) | **file_paths**: `dict[str, str]`<br/>**num_pairs**: `int`, `default=500` |  |
|         **fit**(pairs, labels) | **pairs**: `list[Pair]`<br/>**labels**: `list[Label]` |  |
| **gen_disagreement_set**(ratio) | **ratio**: `float`, `default=1.5` |  |
| **disagreement_score**(triplet) | **triplet**: `tuple[Pair, Label, float]` |  |
|             **pop**(dupe_freq) | **dupe_freq**: `int`, `default=5` |  |
|           **save**(file_paths) | **file_paths**: `dict[str, str]` |  |
|           **load**(file_paths) | **file_paths**: `dict[str, str]` |  |

# Details

### How to sample unlabelled pairs?

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? 

# Example Usage

Some code blocks here showing the various ways to use the component may be nice
```py

```

# Future Work

What improvements are left to make?

# See Also

Perhaps include some links to other wiki pages here that the reader may like to check out next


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
