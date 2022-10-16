<p align="left"> 
<img alt="Deduper" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/deduper.png" width="10%">
</p>

The Deduper deduplicates the data, partitioning it into deduplicated records and dropped (duplicate) records.

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

The deduplication script instantiates the Deduper with file paths to the trained [Blocker] and [Classifier]. The Deduper will immediately instantiate a [Matcher] to cluster the data into disjoint groups of duplicates. The role of the Deduper is then to decide which record should "survive" in each cluster; all other records in each cluster are denoted as duplicates to drop. 

<p align="center"> 
<img alt="Deduper" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/diagram_deduper.png" width="40%">
</p>

Finally, two new pandas data frames are returned as output: One clean deduplicated dataset, and one containing all of the rows that were dropped. Every row in the original dataset will appear in one of these tables, meaning that no data is literally dropped during the process.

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

### Performance Tips
The Deduper does not perform any computationally exhaustive tasks itself, instead deferring these to the [Matcher]. 

# Details

### How to Choose the Surviving Record?
The Deduper's main functionality is to take cluster from the [Matcher] and pick a surviving record that acts as a representative for the entire cluster of duplicate data. A very simple method is currently implemented for this task: the row with the most data is picked as the survivor (being the record with the least amount of missing data). This is because we wish to retain as much information as possible.

This method may be overly simplistic as some columns such as longitude and latitude are clearly more important than others. This means that a weighted sum could be taken to score each record. Consider the following example where "Longitude not nan" means that the Longitude value is not missing etc.

$$\text{Survivor Score }= 10\times\text{Longitude not nan} + 10\times \text{Latitude not nan} + 1\times \text{li ppm not nan} + 2\times \text{au ppm not nan} + \cdots$$

Although this hardcoded formula is likely to yield slightly better results, nothing like it has been implemented thus far to ensure that Lithodupe is robust to any kind of incoming dataset.

### Why not Merge Records Instead of Picking a Survivor?
Merging records is an independent problem that Lithodupe was never aimed to solve. This isn't to say that it could be integrated into the system, however it is a dangerous task. Consider the case where the Matcher mistakenly clusters records that are not actually duplicate. Merging these records could produce entirely nonsensical results representing samples that could never exist in reality.

# Example Usage

Initialise Deduper with file paths and a [Data] object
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
>>> deduper.deduplicate()
# Output not displayed here, but returns two pandas DataFrames
```

# Future Work

What improvements are left to make?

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
