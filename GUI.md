# Purpose

The gui...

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
[See code](https://github.com/CameronChandler/lithodupe/blob/main/lithodupe/gui.py)
 
### Header
Some python code example
```python
    def update_target(self, state):
        self.rootState = deepcopy(state)
        self.update_target_nobles(state)
        self.update_target_cards(state)
        self.update_target_gems(state)
```

...


### Terminal
...

### Form
...

### Table
..

### GUI
| Parameter            | Type | Purpose |
| ---                  | ---        | ---     |
|         `file_paths` | `dict[str, str]` |  |

### Window
| Parameter            | Type | Purpose |
| ---                  | ---        | ---     |
|         `file_paths` | `dict[str, str]` |  |

| Method                         | Parameters | Purpose |
| ---                            | ---        | ---     |
|            **create_window**() |  |  |
|             **file_clicked**() |  |  |
|                     **stop**() |  |  |
|              **save_labels**() |  |  |
|                     **undo**() |  |  |
|      **run_active_learning**() |  |  |
|     **button_clicked**(button) | **button**: `LabelButton` |  |
|       **present_first_pair**() |  |  |
|        **present_next_pair**() |  |  |
|         **fit**(pairs, labels) | **pairs**: `list[Pair]`<br/>**labels**: `list[Label]` |  |
|  **print_pair**(pair, max_len) | **pair**: `Pair`<br/>**max_len**: `int`, `default=20` |  |
|                 **get_pair**() |  |  |
|                   **wait**(ms) | **ms**: `int`, `default=100` |  |
|           **enableResponse**() |  |  |
|          **disableResponse**() |  |  |
|              **updateCount**() |  |  |
|              **exit**(seconds) | **seconds**: `int`, `default=5` |  |
|  **timestamp**(file_path, now) | **file_path**: `str`<br/>**now**: `datetime` |  |
|              **valuechange**() |  |  |
|    **learnerThreadFunction**() |  |  |
|           **threadFunction**() |  |  |
| **progressbar**(it, prefix, size, file) | **it**: `Iterable[Any]`<br/>**prefix**: `str`, `default=""`<br/>**size**: `int`, `default=60`<br/>**file**: `Any`, `default=sys.stdout` |  |
|                    **show**(j) | **j**: `int` |  |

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