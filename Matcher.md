# Motivation

The idea of `Matcher.py` is divided records into clusters so that the duplicated records are in the same cluster. The clustering is based on the **sklearn.cluster.AgglomerativeClustering**. The trained model from `classifying_learner.py' is implemented to calculate the distance in the clustering process. However, it takes time and space to conduct clustering through the whole dataset. Therefore, the trained model from `blcoking_learner.py` is applied to group big dataset into small blocks. The clustering can be conduct in each block. There are two issues, one is that a cluster can be a subset of another cluster and another is grouping duplicates. **Connected components graph algorithm** is implemented to handle both of them.

# Overview

## Purpose
* Applying trained models to conduct clustering
* Providing clusters to `deduper.py`

## Process
1. [Implemented when executing `deduper.py`](https://github.com/CameronChandler/lithodupe-wiki/wiki/Deduper);
2. Load trained models and call `blocking_learner.py` and `classifying_learner.py`;
3. Cluster in each block;
4. Merge clusters;
5. Return final clusters

## Input and Output

### Input

The input of `Matcher.py`:

| Name                 | Description                                                                  | Type       | Default   |
| :------------------: |------------------------------------------------------------------------------| :---------:| :--------:|
| marginal_probability | percentage set to distinguish distinct and duplicated                        | variable   | 50% (0.5) |
| file_paths           | directions to read existing models and raw data as well as to write results  | dictionary | config.yml|

### Output

The output of `Matcher.py`:
| Name          | Description                                                        | Type     |
| :------------:|--------------------------------------------------------------------| :-------:|
| final clusters|each cluster (ideally) contains duplicate data. /n  any two clusters also represent two different sets of duplicate data | list[listp[RecordID] |


What are the inputs/outputs of this component?

Which other components does this component talk to? What do the interactions look like?

What are the main technical underpinnings in its design?

# Details

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? What improvements are left to make?

1. _init_
2. cluster()
3. distance()
4. cluster_each_block()
5. _merge_clusters()
6. _to_graph()
7. _to_edges()

# Example Use Cases

Some code blocks here showing the various ways to use the component may be nice

# See Also

Perhaps include some links to other wiki pages here that the reader may like to check out next

[Blockinglearner](https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner)

[Classifyinglearner](https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner)

### References

[sklearn.cluster.AgglomerativeClustering](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.AgglomerativeClustering.html)