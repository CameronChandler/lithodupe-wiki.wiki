# Purpose

The Matcher applies trained machine learning models to cluster records into groups of duplicates.

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

The [[Deduper|https://github.com/CameronChandler/lithodupe-wiki/wiki/Deduper]] relies on the Matcher to find all groups of duplicates such that it can perform deduplication. The Matcher in turn relies on a good quality [[blocker|https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner]] and [[classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]] to make sense of the data. The [[Blocker|https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner]] of course grouping together potential duplicates that the [[Classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]] then inspects more closely.

The Matcher takes each block, and retrieves all pairwise probabilities of duplication from the [[Classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]]. It will then convert these probabilities to "distances" that quantify how dissimilar each pair is. Lastly, these distances are run through a clustering algorithm to form groups of duplicates (See [What is Clustering?](#what-is-clustering)). There are more steps outlined in [Details](#details), but essentially the output of the clustering process is taken as the final grouping of duplicates.

## Performance Tips
Clustering may take a very long time with large blocks -> break blocks can be tweaked with, but if there are truly 1000 duplicates for example, this can become intractable :/

# Code Documentation
[[See code|https://github.com/CameronChandler/lithodupe/blob/main/lithodupe/matcher.py]]

`Matcher(file_paths, data, marginal_probability, verbose)`

| Parameter            | Type | Purpose |
| ---                  | ---        | ---     |
| `file_paths` | `dict[str, str]` | Dictionary containing the location of file paths |
|               `data` | `Data` | Data to be clustered |
| `marginal_probability` | `float`, _`default=0.5`_ | Probability threshold for clustering |
| `verbose`    | `bool`, _`default=False`_ | Whether or not to print to terminal |

| Attribute    | Type | Purpose |
| ---          | ---  | ---     |
| `classifier` | `ClassifyingLearner` | Trained classifier to assign a probability of duplication to a given pair |
| `blocker`    | `BlockingLearner` | Trained blocker to segments the `data` into small blocks |
| `epsilon`    | `float` | Parameter effecting the conversion from probability to distance. Higher epsilon implies higher base distance for all probabilities |
| `margin`     | `float` | Distance threshold for clustering |

| Method                         | Parameters | Purpose |
| ---                            | ---        | ---     |
| **cluster**() |  | Retrives blocks from `blocker` and uses these to cluster duplicates into disjoint groups |
| **break_blocks**(blocks, max_block_size) | **blocks**: `list[list[RecordID]]`<br/>**max_block_size**: `int`, _`default=300`_ | Breaks up large blocks into smaller blocks for faster cluster computation |
| **cluster_each_block**(block) | **block**: `list[RecordID]` | Detects clusters of duplicates within a single block |

# Details

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? 

### What is Clustering?
Unsupervised learning process to determine duplicates

### Clustering Process

There are two issues, one is that a cluster can be a subset of another cluster and another is grouping duplicates. **Connected components graph algorithm** is implemented to handle both of them.

### How to Convert a Probability into a Distance?

# Example Usage

Some code blocks here showing the various ways to use the component may be nice
```py

```

# Future Work

What improvements are left to make?

Linkage methods?

$$\text{dist} = \frac{\alpha(\alpha+1)(D-d)}{\text{prob}+\alpha} + d - \alpha(D-d)$$

a(a+1)(D-d) / (x+a) + d - a(D-d)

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
