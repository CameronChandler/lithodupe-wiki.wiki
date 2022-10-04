# Purpose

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
[See code](https://github.com/CameronChandler/lithodupe/blob/main/lithodupe/active_learner.py)

### Predicate
| Parameter            | Type | Purpose |
| ---                  | ---        | ---     |
|         `data_frame` | `pd.DataFrame` |  |

| Method                         | Parameters | Purpose |
| ---                            | ---        | ---     |
|       **`max_block_size`**`()` |  |  |
|       **`is_blocked`**`(pair)` | **pair**: `Pair` |  |
| **`get_predicate_value`**`(row)` | **row**: `pdSeries` |  |
|  **`round_down`**`(value, dp)` | **value**: `Union[float, pdSeries]`<br/>**dp**: `int`, `default=0` |  |
| **`init_predicate`**`(data_frame)` | **data_frame**: `pd.DataFrame` |  |

### LongLatPredicate
| Parameter            | Type | Purpose |
| ---                  | ---        | ---     |
|         `data_frame` | `pd.DataFrame` |  |
|             `offset` | `bool`, `default=False` |  |
|                 `dp` | `int`, `default=0` |  |

### RoundPredicate
| Parameter            | Type | Purpose |
| ---                  | ---        | ---     |
|         `data_frame` | `pd.DataFrame` |  |
|             `column` | `str` |  |
|             `offset` | `bool`, `default=False` |  |
|                 `dp` | `int`, `default=0` |  |

### EqualPredicate
| Parameter            | Type | Purpose |
| ---                  | ---        | ---     |
|         `data_frame` | `pd.DataFrame` |  |
|             `column` | `str` |  |

### PrefixPredicate
| Parameter            | Type | Purpose |
| ---                  | ---        | ---     |
|         `data_frame` | `pd.DataFrame` |  |
|             `column` | `str` |  |
|         `prefix_len` | `int`, `default=5` |  |

### DisjunctivePredicate
| Parameter            | Type | Purpose |
| ---                  | ---        | ---     |
|         `predicates` | `list[Predicate]` |  |

### PredicateFactory:
| Parameter            | Type | Purpose |
| ---                  | ---        | ---     |
|    `predicate_class` | `Type[Predicate]` |  |
|             `kwargs` | `dict[str, Union[str, int, bool]]` |  |

Type[Predicate]):
=
| Attribute       | Type | Purpose |
| ---             | ---  | ---     |
| `` |  |  |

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