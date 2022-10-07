# Purpose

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

## Performance Tips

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
The 
* This method is the main one of this class. It returns the data frame of deduplicated records and dropped records. 
* It calls method **_pick_survivor()** to pick up survior in each cluster that `Matcher.py` divides into. 
* It also add one column in dropped records data frame to show the corresponding survivor records:

### Why not Merge Records?
This is a separate problem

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
