# Purpose

The Predicates
This component contains multiple predicates, which specify different rules to block records with common features together.

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

Used by Blocking Learner, to generate a list of blocks with different predicates

Bullet points that cover purpose of component and its role in the larger context

When is the component created? Used? Deleted?

What are the inputs/outputs of this component?

Which other components does this component talk to? What do the interactions look like?

What are the main technical underpinnings in its design?

## Performance Tips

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

LongLatPredicate

RoundPredicate

EqualPredicate

PrefixPredicate

# Example Usage

Some code blocks here showing the various ways to use the component may be nice
```py

```

# Future Work

Use disjunctive predicates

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
