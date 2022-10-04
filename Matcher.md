# Motivation

The idea of `Matcher.py` is divided records into clusters so that the duplicated records are in the same cluster. The clustering is based on the **sklearn.cluster.AgglomerativeClustering**. The trained model from `Classifying_learner.py` is implemented to calculate the distance in the clustering process. However, it takes time and space to conduct clustering through the whole dataset. Therefore, the trained model from `Blcoking_learner.py` is applied to group big dataset into small blocks. The clustering can be conduct in each block. There are two issues, one is that a cluster can be a subset of another cluster and another is grouping duplicates. **Connected components graph algorithm** is implemented to handle both of them.

# Overview

## Purpose
* Applying trained models to conduct clustering
* Providing clusters to `deduper.py`

## Process
1. [Implemented when executing `deduper.py`](https://github.com/CameronChandler/lithodupe-wiki/wiki/Deduper);
2. Load trained models and call [`Blocking_learner.py`](https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner) 
and [`Classifying_learner.py`](https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner);
3. [Run main method **cluster()**](https://github.com/CameronChandler/lithodupe-wiki/wiki/Matcher#cluster);
4. [Return final clusters](https://github.com/CameronChandler/lithodupe-wiki/wiki/Matcher#output)
## Input and Output

### Input

The input of `Matcher.py`:

| Name                 | Description                                                                  | Type       | Default   |
|----------------------|------------------------------------------------------------------------------|------------|--------|
| marginal_probability | percentage set to distinguish distinct and duplicated                        | variable   | 50% (0.5) |
| file_paths           | directions to read existing models and raw data <br> directions to write results  | dictionary | config.yml|

### Output

The output of `Matcher.py`:
| Name          | Description                                                      | Type   |
| --------------|------------------------------------------------------------------| -------|
| final clusters| each cluster (ideally) contains duplicate data; <br>any two clusters also represent two different sets of duplicate data | list[list[RecordID] |

# Details

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? What improvements are left to make?

## \_init_
* This method loads pre-trained blocker and classifier based on **file_paths** input from `Deduper.py`.
* Variable **$\epsilon$** is set as 0.01 by default.
* **margin** is calculated with **marginal_probability** input. The calculation aligns [**distance()**](https://github.com/CameronChandler/lithodupe-wiki/wiki/Matcher#distance) calculation from probabilties. By default, it is
```
self.margin = 1/(marginal_probability + self.epsilon) - 1 + self.epsilon
```
* Both of **$\epsilon$** and **margin** determine the benchmark of duplication. (Detail see in **cluster_each_block()**) Therefore, you can tune them to increase the accuracy.


## cluster()
* This is the main method of `Matcher.py`. It aims to group data into clusters. Clusters form a disjoint partitioning of the data such that each cluster ideally contains duplicate data. Ideally, any two clusters also represent two different sets of duplicate data.
* It gets the blocks from `Blocking_learner.py` and break larger blocks up by calling **break_blocks**.
* The orginal clusters are obtained by [**cluster_each_block()**](https://github.com/CameronChandler/lithodupe-wiki/wiki/Matcher#cluster_each_block).
* Clusters are merged by some rules in[**_merge_clusters()**](https://github.com/CameronChandler/lithodupe-wiki/wiki/Matcher#_merge_clusters) to get the final clusters.
## distance()
## cluster_each_block()
## _merge_clusters()
## _to_graph()
## _to_edges()

# Example Use Cases

Some code blocks here showing the various ways to use the component may be nice

# See Also

Perhaps include some links to other wiki pages here that the reader may like to check out next

[Blockinglearner](https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner)

[Classifyinglearner](https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner)

### References

[sklearn.cluster.AgglomerativeClustering](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.AgglomerativeClustering.html)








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