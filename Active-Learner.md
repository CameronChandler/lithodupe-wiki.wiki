# Purpose

One to two sentences on what the component does or is for.

# Overview

Bullet points that cover purpose of component and its role in the larger context

When is the component created? Used? Deleted?

What are the inputs/outputs of this component?

Which other components does this component talk to? What do the interactions look like?

What are the main technical underpinnings in its design?

# Details

| Method       | Parameters| Purpose |
| ---          | ---       | ---     |
|                     `__init__` | **data**: `Data`<br/>**random_state**: `Optional[int]`, `default=None`<br/>**unlabelled_size**: `int`, `default=1_000` |  |
|                  `_get_sample` | **pairs**: `list[Pair]` |  |
|        `_gen_unlabelled_pairs` | **num_pairs**: `int`<br/>**chunk_size**: `int`, `default=5`<br/>**num_seeds**: `int`, `default=30` |  |
|  `supplement_unlabelled_pairs` | **file_paths**: `dict[str, str]`<br/>**num_pairs**: `int`, `default=500` |  |
|               `_init_learners` |  |  |
|                          `fit` | **pairs**: `list[Pair]`<br/>**labels**: `list[Label]` |  |
|         `gen_disagreement_set` | **ratio**: `float`, `default=1.5` |  |
|           `_sort_disagreement` | **disagreement_set**: `list[tuple[Pair, Label, float]]`<br/>**ratio**: `float` |  |
|           `disagreement_score` | **triplet**: `tuple[Pair, Label, float]` |  |
|             `_is_disagreement` | **blocker_label**: `Label`<br/>**classifier_prob**: `float`<br/>**threshold**: `float`, `default=0.5` |  |
|                          `pop` | **dupe_freq**: `int`, `default=5` |  |
|                         `save` | **file_paths**: `dict[str, str]` |  |
|                         `load` | **file_paths**: `dict[str, str]` |  |

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? What improvements are left to make?

# Example Use Cases

Some code blocks here showing the various ways to use the component may be nice

# See Also

Perhaps include some links to other wiki pages here that the reader may like to check out next

### References

(If there are any - otherwise just delete)