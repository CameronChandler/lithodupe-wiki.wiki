# Purpose

The Graphical User Interface (GUI) enables the human expert to interact with the [[Active Learner|https://github.com/CameronChandler/lithodupe-wiki/wiki/Active-Learner]] during the training process. This means that an expert geologist with no machine learning or programming knowledge is able impart their knowledge into Lithodupe.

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
[[See code|https://github.com/CameronChandler/lithodupe/blob/main/lithodupe/gui.py]] and code for `Window` components [[here|https://github.com/CameronChandler/lithodupe/blob/main/lithodupe/gui_components.py]]

`GUI(file_path)`

| Parameter    | Type             | Purpose |
| ---          | ---              | ---     |
| `file_paths` | `dict[str, str]` | Dictionary containing the location of file paths |

`Window(file_path)`

| Parameter    | Type             | Purpose |
| ---          | ---              | ---     |
| `file_paths` | `dict[str, str]` | Dictionary containing the location of file paths |

| Attribute  | Type       | Purpose |
| ---        | ---        | ---     |
| `header`   | `Header`   | Displays control buttons and labelling metrics |
| `terminal` | `Terminal` | Displays text, instructions and pairs for expert to evaluate |
| `form`     | `Form`     | A small text prompt |
| `table`    | `Table`    | Displays all of the data for pairs in the form of an Excel-like table |
| `footer`   | `Footer`   | Displays labelling buttons for expert to interact with |

# Details

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? 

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
