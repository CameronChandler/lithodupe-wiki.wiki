# Purpose

Block records with shared features together given a set of predicates.

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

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
|               `data` | `Data` |  |

| Attribute       | Type | Purpose |
| ---             | ---  | ---     |
| `` |  |  |

| Method                         | Parameters | Purpose |
| ---                            | ---        | ---     |
|            **learning_init**() |  |  |
|               **get_blocks**() |  |  |
|           **is_blocked**(pair) | **pair**: `Pair` |  |
|                **label**(pair) | **pair**: `Pair` |  |
|         **fit**(pairs, labels) | **pairs**: `list[Pair]`<br/>**labels**: `list[Label]` |  |
|           **save**(file_paths) | **file_paths**: `dict[str, str]` |  |
|           **load**(file_paths) | **file_paths**: `dict[str, str]` |  |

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