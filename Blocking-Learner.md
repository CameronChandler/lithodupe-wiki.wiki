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

### Performance Tips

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

### Why Block the Data?
The [[Classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]] is able to predict the probability of duplication for any given pair, although this comes at the cost of time and computation. Without blocking, the [[Classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]] must make predictions for every single possible pair. In a dataset of $n$ records $\sum_i$

DIAGRAM of complete graphs
So why do we even want to block the data in the first placewell the alternative is that the classifier compares every pair to every other pair
This is feasible for small numbers of records let's say500the number of pairwise comparisons to makein a data set of N recordsisn * n - 1all divided by twothis grows very quicklyso if we have a data set with 1,000,000 records that we would like to deduplicatethis means that the classifier would need to make 500 billion comparisonsthis is completely computationally intractableand insert calculation hereabout how long that would take even if we had a blazingly fast computerso what's the alternativewell in these 500 billion comparisonsthere are probably many that were makingthat really there was no way that the records were going to be duplicatemaybe they've got longitude and latitudes on completely opposite sides of the planet for exampletaking the reverse of thiswhat if we only had to compare records that have some features in common so have a possibility of being duplicatedthis would dramatically reduce the number of pairwise comparisons we had to make4 al million road data setif we could split it up into blocksof 100 points that are all close to each otherthen we only need to makean insert calculation hereit will be 1,000,000divided by 100 recordsherblocktimes 100 * 99 / 2for that complexitycalculationthis is vastly more efficientand will scale linearlywith the size of the data set as long as we can make surethat our blocks stay nice and smallso in conclusionblocking out dataallows us to scalethe deduplication processlinearly much more efficientlythen if we didn't if we couldn't block our data

### What makes a good block?
In a perfect worldthe blocks that come out of the blocking learner would beable to exactly block together all the duplicatesand would never block together pairs of data that were not duplicateunfortunatelythe blocker uses very simple rules in the predicatesand it does this so it could be very fast agreeing together at blocking together many recordsso in practise what makes a good blockwellideally all of our blocks togetherwill ensure that all duplicates are at some point in the same blockthe blocker is really enabling the classifier to do its workand identify duplicatesumbut at the same time we want to reduce the number of pairs that the classifier seesso there's conflict hereand two goals that we want to balancewe want to reduce the work of the classifierwhich means we want really small blocksbut if our blocks are too small then we we may miss blocking a lot of duplicates togetheron the other handthis means that we want to have big blockshas bigger blocksmake it really likelythat we will block together all these duplicates so that the classifier can then identify thema good blocksatisfies both of these criteria to some extentandis small enough such that the classifier can still work efficientlybut big enough such that we cover as many duplicatessuch that we block as many duplicates together as possible
- We don't care so much about blocking too much, we care about coverage. Coverage is definitely the key term.

### How to choose the best blocks
Greedily, not necessarily optimal
How to choose the best blocksso the blocking learner actually generates every possibleblock every possible predicatesuch that it can accuratelymeasure the performance of each predicatethe performance being how many duplicates it blocks togetherthe blocking learner will actuallyignore predicatesthat give blocks that are too bigthis happens when it generatesthe predicatesit has a method called trimand it will removeblocks that are over a certain thresholdit will remove predicatesthat create blocks over a certain size thresholdso out of the remaining predicates that give good sized blocksit then runs a greedy algorithm to decide which predicates to keepso it's going to create a matrixinsert diagram herethe rows of the matrix at each labelledduplicatethe columns of the matrix are each unusedpredicatethe rows are each uncovered duplicateeach round while they're still uncovered duplicatesand UN used predicateswe will We will calculate which predicatecovers the most of these duplicatesthis predicate is then selectedas one that we want to keepandwe then say that these duplicates that it covershave been coveredand we repeat this processuntil all the duplicates have been covered or until we run out of predicates

### Saving and Loading with Factories
It is a little difficultto save and load the blocking learnerthis is becausetheblocking leniz predicatesum only function with daughter in themso when we savethe blocking letter I will load it we instead of saving the predicates we save predicate factoriesthese predicate factoriesonce loadedcan then be used to instantiate predicates with gnu and different data

# Example Usage

Initialise Blocking Learner with a [[Data|https://github.com/CameronChandler/lithodupe-wiki/wiki/Data]] object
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
blocker.get_blocks()
>>> [[0, 1], [1, 2, 3], [4, 5], [2]]
```

Determine if a pair was ever blocked together (duplicate) or not (distinct)
```py
blocker.label(pair)
>>> Label.DUPLICATE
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

What improvements are left to make?

Currently `fit` does not account for the default predicates covering some of the duplicates -> This means fit tries to find predicates to cover duplicates that are already covered. This is not desired behaviour but has not been fixed.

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
