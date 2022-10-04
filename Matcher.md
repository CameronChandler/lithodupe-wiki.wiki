# Purpose

* Applying trained models to conduct clustering
* Providing clusters to `deduper.py`
The idea of `Matcher.py` is divided records into clusters so that the duplicated records are in the same cluster. The clustering is based on the **sklearn.cluster.AgglomerativeClustering**. The trained model from `Classifying_learner.py` is implemented to calculate the distance in the clustering process. However, it takes time and space to conduct clustering through the whole dataset. Therefore, the trained model from `Blcoking_learner.py` is applied to group big dataset into small blocks. The clustering can be conduct in each block. There are two issues, one is that a cluster can be a subset of another cluster and another is grouping duplicates. **Connected components graph algorithm** is implemented to handle both of them.

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

1. [Implemented when executing `deduper.py`](https://github.com/CameronChandler/lithodupe-wiki/wiki/Deduper);
2. Load trained models and call [`Blocking_learner.py`](https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner) 
and [`Classifying_learner.py`](https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner);
3. [Run main method **cluster()**](https://github.com/CameronChandler/lithodupe-wiki/wiki/Matcher#cluster);
4. [Return final clusters](https://github.com/CameronChandler/lithodupe-wiki/wiki/Matcher#output)
## Input and Output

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
|                   `` |  |  |

| Attribute       | Type | Purpose |
| ---             | ---  | ---     |
| `` |  |  |

| Method                         | Parameters | Purpose |
| ---                            | ---        | ---     |
|                  **cluster**() |  |  |
| **break_blocks**(blocks, max_block_size) | **blocks**: `list[list[RecordID]]`<br/>**max_block_size**: `int`, `default=300` |  |
|    **distance**(probabilities) | **probabilities**: `list[float]` |  |
|  **cluster_each_block**(block) | **block**: `list[RecordID]` |  |
|         **add_diag**(array, n) | **array**: `ArrayLike`<br/>**n**: `int` |  |
|    **square_symmetric**(array) | **array**: `ArrayLike` |  |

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