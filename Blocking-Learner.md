<p align="left"> 
<img alt="Blocking Learner" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/blocker.png" width="10%">
</p>

The Blocking Learner (or blocker) enables Lithodupe's runtime to scale linearly with the size of the dataset. It blocks records with shared features that the [Classifier] can then perform a more fine-grained analysis on.

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

During training the Blocking Learner aims to find a minimal set of rules by which it groups (blocks) the training data. Each rule is enacted by a [Predicate] and corresponds to one disjoint partitioning of the data (into blocks). Below we see a dataset of shapes that are blocked by two predicates: colour and type. Note that each predicate creates a disjoint partitioning of the data, but the blocks from different predicates can overlap. A geologically-related example could be blocking records that share long-lat coordinates, and also blocking data that share sample names.

<p align="center"> 
<img alt="Blocking Learner" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/blocks.PNG" width="35%">
</p>

It is computationally intractable for the [Classifier] to make predictions for all possible pairs of data in a given dataset. However, it can make predictions for all possible pairs in smaller blocks of data. This is the primary motivation for blocking. (For more details see [Why Block the Data?](#why-block-the-data))

<p align="center"> 
<img alt="Blocking Learner" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/diagram_blocker.png" width="46%">
<img alt="Blocking Learner" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/Line.png" width="6%">
<img alt="Blocking Learner" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/diagram_blocker2.png" width="46%">
</p>

During deduplication the [Matcher] gets all of the unique blocks from the Blocker and forms clusters of duplicates from these blocks. Therefore each block ideally contains potential duplicates.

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

### Performance Tips
When initialised, the Blocker will generate all possible predicates in the `_init_predicates` method. This is the reason for the large initial wait time after the data is loaded in the GUI. A less diverse set of predicates can be generated in the `_gen_all_factories` method if this is unbearably slow.

If the Blocker is very slow during block time it is usually because blocks are too big. The `threshold` in `_trim` can be adjusted to reduce the max size of blocks that can be selected during training.

To deal with bigger data (beyond 1,000,000 records) it is possible that [Disjunctive Predicates](#future-work) are required to maintain the roughly linear runtime scaling. That is because they can ensure block sizes remain smaller.

# Details

### Why Block the Data?
The [Classifier] is able to predict the probability of duplication for any given pair, although this comes at the cost of time and computation. Without blocking, the Classifier must make predictions for every single possible pair. In a dataset of $n$ records there are $n(n-1)/2$ comparisons to make. This is feasible for $n$ as small as 500: $500\times 499 / 2 \approx 125,000$. But for large $n$ such as $1,000,000$ this becomes completely intractable: $1,000,000\times 999,999 / 2 \approx 500,000,000,000$. With a super computer able to make predictions for $10,000$ pairs a second, this would still take over a year to finish. A visual analogy of this explosive growth is found below:

<p align="center"> 
<img alt="Complete Graph" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/complete_6.png" width="30%">
<img alt="Complete Graph" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/complete_10.png" width="30%">
<img alt="Complete Graph" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/complete_50.png" width="30%">
</p>

The above graphs have 6, 10 and 50 nodes respectively. Each node represents a record, each edge represents a pairwise comparison. For 6 records there are only 15 comparisons to make, for 10 records there are 45. Once we get to as few as 50 records there are already 1225 comparisons to make.

So what's the alternative? In the aforementioned 500 billion comparisons there are probably many that never needed to be made. For example, consider a pair of records from opposite sides of the planet: these are almost always not going to be duplicates. Reversing this example, consider a pair of records that were supposedly taken metres away from each other: these should definitely be investigated more closely. Essentially, if we can block records that share similar values along some specific features, then the Classifier need only perform pairwise comparisons within each block.

Now let's consider the hypothetical performance of this method. Consider a dataset made up of $10,000$ clusters of duplicates (each cluster being $100$ records). This dataset has $1,000,000$ ( $10,000 \times 100$ ) records as before, but we can now try blocking it before the Classifier makes predictions. Supposing that blocking was perfectly discriminatory, we now have $10,000$ blocks for the Classifier to check out. Therefore the Classifier makes $10,000 \times 100 \times 99 / 2 \approx 50,000,000$ comparisons all up: 0.01% of the 500 billion from before. In practice blocks tend to be much smaller which further improves performance.

In summary, blocking permits Lithodupe to scale roughly linearly with the size of the data rather than quickly exploding into the realm of computational intractability. See [[Experimental Runtime Results|https://github.com/CameronChandler/lithodupe-wiki/wiki/performance#experiment-3-how-long-will-this-take]].

### What Makes a Good Block?
Perfect blocks would exactly group together all duplicates and never block non-duplicates. The Blocker instead uses fast and simple [predicate] rough rules to block records. In practice the most important measure of a block's quality is duplicate coverage. Ideally, all duplicates of the same record will at some point be blocked together such that the [Classifier] can detect the duplication. Having many non-duplicate records also blocked is not a problem as the Classifier should separate them out.

At the same time, we want small blocks to reduce the number of pairs the the Classifier must compare. This introduces two conflicting goals: Large blocks are necessary to capture more duplicates, but enormous blocks will make Lithodupe unbearably slow. Likewise small blocks make a fast system, but tiny blocks will miss many duplicates.

### How to Choose the Best Blocking Rules?
The Blocking Learner will generate every possible blocking so that it can accurately evaluate which [predicates] to choose. During this process the Blocker immediately disqualifies predicates that create too large blocks as these will make Lithodupe too slow.

During the `fit` method, the Blocker runs a greedy (fast but not necessarily optimal) algorithm to determine which predicates to retain:

1. Store all labelled duplicates in the list `uncovered_dupes`. This list will contain duplicates not yet blocked together, hence not "covered" by any predicates
2. Store all predicates in the list `unused_predicates`
3. While there are still `uncovered_dupes` and `unused_predicates` remaining, perform the following:
    - Determine which unused predicate covers the most `uncovered_dupes`
    - Add this predicate to the list of `active_predicates` and remove relevant duplicates from `uncovered_dupes`

This process aims to cover all the duplicates with as few predicates as possible. The idea is that fewer predicates are faster, and predicates covering more duplicates are likely to be more robust and performant with new unseen data.

### Saving and Loading with Factories
As predicates are defined in relation to a specific `Data` object, the Blocker does not save the predicates directly during the `save` method. Instead, it saves the relevant information required to recreate each predicate on a new dataset. These predicates can then be initialised with different data using this information inside of a `PredicateFactory`, (see [[PredicateFactory|https://github.com/CameronChandler/lithodupe-wiki/wiki/Predicates#code-documentation]])

# Example Usage

Initialise Blocking Learner with a [Data] object
```py
from lithodupe.blocking_learner import BlockingLearner
from lithodupe.data import Data
data = Data(file_paths={'data_input': 'your/file/path/here.csv'})
blocker = BlockingLearner(data)
```

Initialise the learning capabilities of the Blocker if training
```py
blocker.learning_init()
```

Fit Blocker with training pairs and labels
```py
from lithodupe._typing import Label
pairs = [(0, 1), (0, 2), (4, 3)]
labels = [Label.DISTINCT, Label.DUPLICATE, Label.DISTINCT]
blocker.fit(pairs, labels)
```

Get blocked records from Blocker
```py
>>> blocker.get_blocks()
[[0, 1], [1, 2, 3], [4, 5], [2]]
```

Determine if a pair was ever blocked together (duplicate) or not (distinct)
```py
>>> blocker.label(pair)
Label.DUPLICATE
```

Save the Blocker
```py
file_paths = {'blocking_learner': 'your_blocking_learner.pkl'}
blocker.save(file_paths)
```

Load the Blocker
```py
file_paths = {'blocking_learner': 'your_blocking_learner.pkl'}
blocker.load(file_paths)
```

# Future Work

### Improve Default Predicate Selection
The default predicates are designed to enforce sensible initial choices for predicates. However, it is possible that these predicates will create large, inefficient blocks, particularly for large datasets. A better implementation would allow for these default predicates to be replaced with more efficient predicates. [[Disjunctive predicates|https://github.com/CameronChandler/lithodupe-wiki/wiki/Predicates#disjunctive-predicates]] are likely required for such cases.

### Improve Fit Method
Currently the `fit` method greedily picks predicates that cover the most duplicate pairs. There are likely simple heuristics that can give far better results. It may also be beneficial to consider minimising the number of non-duplicates blocked together to ensure faster performance in both training and deduplication.


[Active Learner]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Active-Learner
[Blocker]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner
[Classifier]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner
[data]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Data
[Data]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Data
[deduper]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Deduper
[Deduper]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Deduper
[Dissimilarity Measures]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Dissimilarity-Measures
[GUI]: https://github.com/CameronChandler/lithodupe-wiki/wiki/GUI
[home]: https://github.com/CameronChandler/lithodupe-wiki/wiki
[how it works]: https://github.com/CameronChandler/lithodupe-wiki/wiki/how-it-works
[Matcher]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Matcher
[performance]: https://github.com/CameronChandler/lithodupe-wiki/wiki/performance
[predicates]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Predicates
[Predicates]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Predicates
[predicate]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Predicates
[Predicate]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Predicates
[User Guide]: https://github.com/CameronChandler/lithodupe-wiki/wiki/user-guide
