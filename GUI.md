# GUI
The gui...
# Table of Contents
- [Interface](#interface)
  * [GUI Components](#components)     
     - [Header](#header)
     - [Terminal](#terminal)
     - [Form](#form)
     - [Table](#table)
  * [Workflow](#workflow)
  * [Future improvements](#future-improvements)
 

### Interface  
... 

[Back to top](#table-of-contents)


### Components  
#### *Header*  
Some python code example
```python
    def update_target(self, state):
        self.rootState = deepcopy(state)
        self.update_target_nobles(state)
        self.update_target_cards(state)
        self.update_target_gems(state)
```

...


#### *Terminal*
...

#### *Form*
...

#### *Table*
..

[Back to top](#table-of-contents)

### Workflow  

...


[Back to top](#workflow)

### Future improvements  

...



# Purpose

One to two sentences on what the component does or is for.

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
|       `random_state` | `Optional[int]`, `default=None` |  |
|    `unlabelled_size` | `int`, `default=1_000` |  |

| Attribute       | Type | Purpose |
| ---             | ---  | ---     |
| `` |  |  |

| Method                         | Parameters | Purpose |
| ---                            | ---        | ---     |
|  `supplement_unlabelled_pairs` | **file_paths**: `dict[str, str]`<br/>**num_pairs**: `int`, `default=500` |  |
|                          `fit` | **pairs**: `list[Pair]`<br/>**labels**: `list[Label]` |  |
|         `gen_disagreement_set` | **ratio**: `float`, `default=1.5` |  |
|           `disagreement_score` | **triplet**: `tuple[Pair, Label, float]` |  |
|                          `pop` | **dupe_freq**: `int`, `default=5` |  |
|                         `save` | **file_paths**: `dict[str, str]` |  |
|                         `load` | **file_paths**: `dict[str, str]` |  |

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


[Back to top](#table-of-contents)
