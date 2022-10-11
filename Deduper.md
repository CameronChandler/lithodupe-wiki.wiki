The Deduper deduplicates the data, partitioning it into deduplicated records and dropped (duplicate) records.

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

The deduplication script instantiates the Deduper with file paths to the trained [[Blocker|https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner]] and [[Classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]]. The Deduper will immediately instantiate a [[Matcher|https://github.com/CameronChandler/lithodupe-wiki/wiki/Matcher]] to cluster the data into disjoint groups of duplicates. The role of the Deduper is then to decide which record should "survive" in each cluster; all other records in each cluster are denoted as duplicates to drop. 

Finally, two new pandas data frames are returned as output: One clean deduplicated dataset, and one containing all of the rows that were dropped. Every row in the original dataset will appear in one of these tables, meaning that no data is literally dropped during the process.

### Performance Tips

# Code Documentation
[[See code|https://github.com/CameronChandler/lithodupe/blob/main/lithodupe/deduper.py]]

`Deduper(file_paths, data, verbose)`

| Parameter            | Type | Purpose |
| ---                  | ---        | ---     |
| `file_paths` | `dict[str, str]` | Dictionary containing the location of file paths |
| `data` | `Data` | Data to be deduplicated |
| `verbose` | `bool`, _`default=False`_ | Whether or not to print to terminal |

| Attribute | Type      | Purpose |
| ---       | ---       | ---     |
| `matcher` | `Matcher` | Clusters the `data` into groups of duplicates |

| Method            | Parameters | Purpose |
| ---               | ---        | ---     |
| **deduplicate**() |            | Returns the deduplicated data frame and dropped data frame |

# Details

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? 

* For each cluster, pick one record with the most information (the number of columns that are not empty)
Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? What improvements are left to make?

### How to Choose the Surviving Record?
The dedup's main functionality is to take clusters from the matcher of duplicate records and pick a survivingrecord to act as a representative of that entire clusterso the question ariseshow do we determinewhat's thatbest record is to be a representative for the rest of the datawe currently use a very simple methodbeing that we just pick the row that has the most data in itthat is we picked the recordwith the least amount of missing datathis may indeed be overly simplistic as we clearly care about columns such as longitute and latitude more than we care about columns such assource year or traces of leadhoweverto to ensure that our code remains robust to as many differentdata sources as possiblewe have not hardcoded in any such logic although this could certainly be done quite easilywe would recommend that if such action was to beimplemented that if such logic were to be implemented that he simply takea weighted linear combinationofwhich columns contain dataso this could belong as she didn't latitude have a score of 1000the geochemistry columns have a score of1and perhaps the authorship columns have scores of 0.1as an example
* This method is the main one of this class. It returns the data frame of deduplicated records and dropped records. 
* It calls method **_pick_survivor()** to pick up survior in each cluster that `Matcher.py` divides into. 
* It also add one column in dropped records data frame to show the corresponding survivor records:

### Why not Merge Records?
This is a separate problem
Why don't we just merge all of the records in a given cluster of duplicateswell we certainly could attempt to do thatand in fact in many cases we do see records where two records between themhavelots of data that could easily be mergedhowever this is a very dangerous practisebecauseif our system ever makes a mistake inclustering together some duplicatesincorrectly that are actually different records then we can quickly come up with samplesafter merging thatcould never exist in reality and don't make any senseso to avoid constructingnonsensical sampleswe instead take the pragmatic approachof never merging recordseven when we could be extremely confident that this would be a sensible thing to dolither jupe was never designed to solve this problem

# Example Usage

Initialise Deduper with file paths and a [[Data|https://github.com/CameronChandler/lithodupe-wiki/wiki/Data]] object
```py
from lithodupe.deduper import Deduper
from lithodupe.data import Data
file_paths = {
    'blocking_learner': 'your_blocking_learner.pkl',
    'classifying_learner': 'your_classifying_learner.pkl',
}
data = Data(file_paths={'data_input': 'your/file/path/here.csv'})
deduper = Deduper(file_paths, data)
```

Deduplicate Data
```py
deduper.deduplicate()
>>> # Not displayed here, but returns two pandas DataFrames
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
