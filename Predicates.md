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
|           **is_blocked**(pair) | **pair**: `Pair` | Return `True` if pair appears in the same block |
|   **get_predicate_value**(row) | **row**: `pdSeries` | Calculate the predicate value for a given `row` |
|      **round_down**(value, dp) | **value**: `Union[float, pdSeries]`<br/>**dp**: `int`, _`default=0`_ | Round a float down to a specified number of decimal places (`dp`) |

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

`RoundPredicate(data_frame, column, offset, dp)`

| Parameter            | Type       | Purpose |
| ---                  | ---        | ---     |
|         `data_frame` | `pd.DataFrame` | Data frame to block |
|             `column` | `str`       | The column to apply the predicate calculation on |
|             `offset` | `bool`, _`default=False`_ | Whether or not to offset rounding |
|                 `dp` | `int`, _`default=0`_ | Number of decimal places to round to |

`LongLatPredicate(data_frame, offset, dp)`

| Parameter            | Type           | Purpose |
| ---                  | ---            | ---     |
|         `data_frame` | `pd.DataFrame` | Data frame to block |
|             `offset` | `bool`, _`default=False`_ | Whether or not to offset rounding |
|                 `dp` | `int`, _`default=0`_ | Number of decimal places to round to |

`DisjunctivePredicate(data_frame, predicates)`

| Parameter            | Type | Purpose |
| ---                  | ---        | ---     |
|         `predicates` | `list[Predicate]` | List of predicates to merge |

`PredicateFactory(data_frame, predicate_class, kwargs)`

| Parameter            | Type              | Purpose             |
| ---                  | ---               | ---                 |
|         `data_frame` | `pd.DataFrame`    | Data frame to block |
|    `predicate_class` | `Type[Predicate]` | The class of predicate to instantiate |
|             `kwargs` | `dict[str, Union[str, int, bool]]` | Key word arguments used to instantiate the predicate |

| Method                         | Parameters | Purpose |
| ---                            | ---        | ---     |
| **init_predicate**(data_frame) | **data_frame**: `pd.DataFrame` | Instantiate predicate based on stored information |

### Performance Tips
The pandas groupby to form blocks is already very efficient. Better performance can likely only be achieved by integrating the [Disjunctive Predicates](#disjunctive-predicates) into the [Blocker].

# Details

### How do we Block?
Each predicate has a simple job: Apply a rule to certain columns to create a "predicate column". As an example, the `PrefixPredicate` may take the first 5 characters from the sample name column to create a predicate column. A simple pandas groupby is then applied to this new column of predicate values. The indexes of groups formed by this operation are now called "blocks", and represent records with something in common. Please observe some of the following examples to make this concept concrete.

### EqualPredicate
The `EqualPredicate` is the easiest to explain: Simply block values that are exactly equal.

Here is `EqualPredicate(column="sample_name")` - it will block records with identical sample names
| Index | Sample Name | Predicate Value | BlockID
| ---   | ---         | ---             | ---
| 0     | Samp101     | Samp101         |    0
| 1     | samp101     | samp101         |    1
| 2     | Samp102     | Samp102         |    2
| 3     | Rock238b    | Rock238b        |    3
| 4     | Samp101     | Samp101         |    0

**Blocks:** (0, 4), (1), (2), (3)

### PrefixPredicate
The `PrefixPredicate` is similarly simple: It will block string values with identical prefixes of a given length.

Here is `PrefixPredicate(column="sample_name", prefix_len=5)` - it will block records with identical sample name prefixes (of length 5)
| Index | Sample Name | Predicate Value | BlockID
| ---   | ---         | ---             | ---
| 0     | Samp101     | Samp1           |    0
| 1     | samp101     | samp1           |    1
| 2     | Samp102     | Samp1           |    0
| 3     | Rck2        | Rck2            |    2
| 4     | Samp101     | Samp1           |    0

**Blocks:** (0, 2, 4), (1), (3)

### RoundPredicate
The `RoundPredicate` blocks together values that are identical to a certain number of decimal places (dp). The offset allows full coverage of rounding errors. Consider the three values \[9.9, 10.1, 10.6\] and `dp=0`. If we round down with no offset then the predicate values will be \[9, 10, 10\]. If we round down with offset then they will be \[9.5, 9.5, 10.5\]. Notice how this permits the value 10.1 to be blocked with both 9.9 and 10.6.

Here is `RoundPredicate(column="sample_name", offset=False, dp=1)`
| Index | MgO  | Predicate Value | BlockID
| ---   | ---  | ---             | ---
| 0     | 0.04 | 0.0        |    0
| 1     | 0.11 | 0.1        |    1
| 2     | 0.14 | 0.1        |    1
| 3     | 0.16 | 0.1        |    1
| 4     | 0.24 | 0.2        |    2

**Blocks:** (0), (1, 2, 3), (4)

Here is `RoundPredicate(column="mgo", offset=True, dp=1)`
| Index | MgO  | Predicate Value | BlockID
| ---   | ---  | ---             | ---
| 0     | 0.04 | -0.05        |    0
| 1     | 0.11 |  0.05        |    1
| 2     | 0.14 |  0.05        |    1
| 3     | 0.16 |  0.15        |    2
| 4     | 0.24 |  0.15        |    2

**Blocks:** (0), (1, 2), (3, 4)

### LongLatPredicate
The `LongLatPredicate` is just a special case of the `RoundPredicate` where there are two numeric values to consider. It aims to block together records that are nearby in coordinate space. Ideally this would be calculated in xyz coordinates but this is yet to be implemented. A more detailed example of how offset works will be given here:

When blocking by longitude and latitude we can equivalently imagine places a grid over the records. Points in the same square are then blocked together. Increasing the number of decimal places that we consider is equivalent to reducing the size of the grid by a factor of 10.

Consider the difference between `LongLatPredicate(dp=0, offset=False)` and `LongLatPredicate(dp=0, offset=True)` for the four blue duplicate records in the below diagram (and tables). They happen to have slightly different long-lat coordinates that go over major long-lat lines (black) so are not blocked together without offset. However, if we offset those lines (red) we can successfully block all records together.

<p align="center"> 
<img alt="Predicates" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/grid1.PNG" width="40%">
<img alt="Predicates" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/grid2.PNG" width="40%">
</p>

Here is `LongLatPredicate(dp=0, offset=False)`
| Index | Longitude  | Latitude | Predicate Value | BlockID
| ---   | ---        | ---      | ---             | ---  
| 0     | 19.8       | 42.7     | (19, 42)        |   0 
| 1     | 19.6       | 43.2     | (19, 43)        |   1
| 2     | 20.4       | 42.9     | (20, 42)        |   2
| 3     | 20.3       | 43.1     | (20, 43)        |   3

**Blocks:** (0), (1), (2), (3)

Here is `LongLatPredicate(dp=0, offset=True)`
| Index | Longitude  | Latitude | Predicate Value | BlockID
| ---   | ---        | ---      | ---             | ---  
| 0     | 19.8       | 42.7     | (19.5, 42.5)    |   0 
| 1     | 19.6       | 43.2     | (19.5, 42.5)    |   0
| 2     | 20.4       | 42.9     | (19.5, 42.5)    |   0
| 3     | 20.3       | 43.1     | (19.5, 42.5)    |   0

**Blocks:** (0, 1, 2, 3)


# Example Usage

Initialise predicates with a pandas `DataFrame`

```py
from lithodupe.predicates import LongLatPredicate
from lithodupe.data import Data
data_frame = pd.DataFrame() # Put your data in here
predicate = LongLatPredicate(data_frame)
```

Get number of records in largest block
```py
>>> predicate.max_block_size()
43
```

Determine if a pair is ever blocked together
```py
>>> predicate.is_blocked((4, 2))
False
```

Get blocked records from predicate. Note that this will exclude records with nan values in relevant columns
```py
>>> predicate.blocks
[[3, 1], [0, 4, 5], [2]]
```

# Future Work

### Disjunctive Predicates
Disjunctive Predicates are the union of two or more existing predicates to create smaller, more specific blocking rules. They are already implemented, but currently unused. They are particularly useful when blocks are too big for any individual predicate. See the following example for how they would work.

Here is `DisjunctivePredicate([PrefixPredicate(column="sample_name", prefix_len=5), RoundPredicate(column="mgo", offset=False, dp=1)])`
| Index | Sample Name | Predicate Value1 | MgO  | Predicate Value2 | Final Predicate Value | BlockID
| ---   | ---         | ---              | ---  | ---              | ---                   | ---
| 0     | Samp101     | Samp1            | 0.04 |  0.0             | (Samp1, 0.0)          |      0
| 1     | samp101     | samp1            | 0.11 |  0.1             | (samp1, 0.1)          |      1
| 2     | Samp102     | Samp1            | 0.14 |  0.1             | (Samp1, 0.1)          |      2
| 3     | Rck2        | Rck2             | 0.16 |  0.1             | (Rck2, 0.1)           |      3
| 4     | Samp101     | Samp1            | 0.24 |  0.2             | (Samp1, 0.2)          |      4
| 5     | Samp10001   | Samp1            | 0.08 |  0.0             | (Samp1, 0.0)          |      0

**Blocks:** (0, 5), (1), (2), (3), (4)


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
