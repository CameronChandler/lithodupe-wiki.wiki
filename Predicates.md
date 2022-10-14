<p align="left"> 
<img alt="Predicates" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/predicates.png" width="10%">
</p>

The Predicates block the data into disjoint sets such that records with similar attribute values are blocked together.

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

The [Blocker] works by choosing a set of predicates to segment the data according to certain rules. There are several types of predicate (as outlined in the [Code Documentation](#code-documentation)) that each group the data according to different rules. Each predicate will also act on specific data types and columns.

<p align="center"> 
<img alt="Predicates" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/diagram_predicates.png" width="40%">
</p>

### Performance Tips

# Code Documentation
[[See code|https://github.com/CameronChandler/lithodupe/blob/main/lithodupe/predicates.py]]

### Predicate

`Predicate(data_frame)` is an abstract base class that all other predicates inherit from

| Parameter    | Type           | Purpose |
| ---          | ---            | ---     |
| `data_frame` | `pd.DataFrame` | Data frame to block |

| Attribute       | Type                   | Purpose |
| ---             | ---                    | ---     |
| `blocks`        | `list[list[RecordID]]` | A disjoint partitioning of the data frame |

| Method                         | Parameters | Purpose |
| ---                            | ---        | ---     |
|           **max_block_size**() |  | Size of the largest block |
|           **is_blocked**(pair) | **pair**: `Pair` | Returns `True` if pair appears in the same block |
|   **get_predicate_value**(row) | **row**: `pdSeries` | Calculate the predicate value for a given `row` |
|      **round_down**(value, dp) | **value**: `Union[float, pdSeries]`<br/>**dp**: `int`, _`default=0`_ | Rounds a float down to a specified number of decimal places (`dp`) |

`LongLatPredicate(data_frame, offset, dp)`

| Parameter            | Type           | Purpose |
| ---                  | ---            | ---     |
|         `data_frame` | `pd.DataFrame` | Data frame to block |
|             `offset` | `bool`, _`default=False`_ | Whether or not to offset rounding |
|                 `dp` | `int`, _`default=0`_ | Number of decimal places to round to |

`RoundPredicate(data_frame, column, offset, dp)`

| Parameter            | Type       | Purpose |
| ---                  | ---        | ---     |
|         `data_frame` | `pd.DataFrame` | Data frame to block |
|             `column` | `str`       | The column to apply the predicate calculation on |
|             `offset` | `bool`, _`default=False`_ | Whether or not to offset rounding |
|                 `dp` | `int`, _`default=0`_ | Number of decimal places to round to |

`EqualPredicate(data_frame, column)`

| Parameter            | Type | Purpose |
| ---                  | ---        | ---     |
|         `data_frame` | `pd.DataFrame` | Data frame to block |
|             `column` | `str` | The column to apply the predicate calculation on |

`PrefixPredicate(data_frame, column, prefix_len)`

| Parameter            | Type       | Purpose |
| ---                  | ---        | ---     |
|         `data_frame` | `pd.DataFrame` | Data frame to block |
|             `column` | `str`      | The column to apply the predicate calculation on |
|         `prefix_len` | `int`, _`default=5`_ | Length of prefix to consider |

`DisjunctivePredicate(data_frame, predicates)`

| Parameter            | Type | Purpose |
| ---                  | ---        | ---     |
|         `predicates` | `list[Predicate]` | List of predicates to merge |

`PredicateFactory(data_frame, predicate_class, kwargs)`

| Parameter            | Type              | Purpose |
| ---                  | ---               | ---     |
|    `predicate_class` | `Type[Predicate]` | The class of predicate to instantiate |
|             `kwargs` | `dict[str, Union[str, int, bool]]` | Key word arguments used to instantiate the predicate |

| Method                         | Parameters | Purpose |
| ---                            | ---        | ---     |
| **init_predicate**(data_frame) | **data_frame**: `pd.DataFrame` | Instantiate predicate based on stored information |

# Details

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? 

### How do we Block?
Pandas groupby
Each predicate has a simple jobtake a rule apply it to certain columns to create what we call a predicate columna predicate column is what we used to then group the data into blocksso everyall the data thatsharesassertion predicate value will be blocked togethersee examplefor the equal predicateand a slightly more complicated example for the prefix predicate

### EqualPredicate
The equal predicate is the easiest to explainsimply block together values that are exactly equal

### PrefixPredicate
The prefix predicate is similarly simpleit will take in string valuesand we'll take the first N characters in each stringthis this is how the predicate column is createdand it will thenblock values together that have exactly equal prefixes of length N

### RoundPredicate
The rounding predicateessentially blocks together values that are numerically similarsee example of how offset is used

### LongLatPredicate
The longitute and latitude predicate is essentially a special case of the rounding predicate
The longitude and latitude predicateaims to block togetherrecords which are near each otherinspace. Like the long shooting latitude dissimilarity measureideally this would be calculated on XYZ coordinatesbut for simplicityis instead calculated directly on the raw longitude and latitude values. Ascentia Leethe predicate takes in a number of decimal placesto consider how much rounding to dobasically we place a square grid over the long shooting latitude planeand we snap all the pointsthat appear in the gridto the bottom left corner of any squares that they're insee examplehoweversee example for where this does not workfor this reason we require an offsetsuch that we offset this grid halfway between its originalpositionthis allows us to capture these extra points and also block them together such that the classifier has a chance of detecting them as duplicatesof analysing their duplication status


# Example Usage

Initialise predicates with a pandas `DataFrame`

`LongLatPredicate`
```py
from lithodupe.predicates import LongLatPredicate
from lithodupe.data import Data
data_frame = pd.DataFrame() # Should have data in it
predicate1 = LongLatPredicate(data_frame)
```

Get number of records in largest block
```py
>>> predicate1.max_block_size()
43
```

Determine if a pair is ever blocked together
```py
>>> predicate1.is_blocked((4, 2))
False
```

Get blocked records from predicate. Note that this will exclude records with nan values in relevant columns
```py
>>> predicate1.blocks
[[3, 1], [0, 4, 5], [2]]
```

# Future Work

Use disjunctive predicates

### Disjunctive Predicates
Another piece of the code that was implementedscratchthat was created but never used slash implementedwell the disjunctive predicatesa disjunctive predicateallows us to take two existing two or more existing predicatesand combine them together to make a narrower and more specific blocking rulethis is particularly useful2if if blocks are too big for either of the predicatesfor exampleconsider the casewhere longitude and latitudeI'm not producing small enough blocksperhaps because they have too many decimal placesnot enough decimal placesso I'm making two larger gridalso consider the case that the prefix predicate of links 3is notproducing small enough blockssince their blocks are too big either predicate is useless on its ownhowever if we combine the twothis will cut blocks into much smaller segmentswhich are thenwhich may then containstill which may then still cover all of the same duplicatesbut allow the classifier to look at smaller sections at a timeallowed the classifier to look at smaller blocks at a time which is faster or more efficientsee example below

What improvements are left to make?

[Active Learner]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Active-Learner
[Blocker]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner
[Classifier]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner
[data]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Data
[Data]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Data
[deduper]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Deduper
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
