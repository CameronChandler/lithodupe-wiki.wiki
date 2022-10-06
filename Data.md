# Purpose

The Data class is responsible for loading csvs and allowing the rest of Lithodupe access to the data.

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

For the most part Data is just a glorified pandas DataFrame; it has some extra bells and whistles regarding data types to enable consistent treatment of data (see [Why not just use a pandas DataFrame?](#why-not-just-use-a-pandas-dataframe)). Data will read a csv from a provided file path and will infer data types if not given. Almost all of Lithodupe's classes act on Data objects in both training and deduplication.

### Performance Tips
**Wherever possible, use data types when loading data.** Pandas is utilised to load the data from a csv file into a pandas data frame. If pandas is not given data types in advance, it must inefficiently load all of the data and then infer the data type. If pandas is given the data types, then it knows in advance exactly what to expect so can load data much more quickly (on the order of 10x).

# Code Documentation
[[See code|https://github.com/CameronChandler/lithodupe/blob/main/lithodupe/data.py]]

`Data(file_paths, data_types)`

| Parameter    | Type | Purpose |
| ---          | ---  | ---     |
| `file_paths` | `dict[str, str]`, _`default=dict()`_ | Dictionary containing the location of file paths |
| `data_types` | `dict[str, Union[Type[float], str]]]`, _`default=dict()`_ | Dictionary containing the data type for each column (`float` or `'string'`) |

| Attribute    | Type | Purpose |
| ---          | ---  | ---     |
| `data_frame` | `pd.DataFrame` |percentage set to distinguish distinct and duplicated |

| Method                         | Parameters | Purpose |
| ---                            | ---        | ---     |
| **get_rows**(idx) | **idx**: `Union[RecordID, list[RecordID]]` | Accessor to allow other objects to access data by `RecordID` |
| **sample_rows**(n_samples, random_state) | **n_samples**: `int`, _`default=1`_<br/>**random_state**: `Optional[int]`, _`default=None`_ | Returns a sample of rows from the `data_frame` (without replacement) |
| **to_csv**(file_path) | **file_path**: `str` | Saves the `data_frame` to file |

# Details

### Loading Data

Asserting Data Types process

### Why not just use a pandas DataFrame?

A pandas data_frame can indeed infer data types to some extent, however, not quite as specifically as Lithodupe requires. If pandas is given a column containing both a number and a name it will assign the column as a generic `object` dtype. Lithodupe needs to know instead if it should treat the column as a number or text.

The `data_types` are wrapped up in the object right with the associated `data_frame`.


can be thought of as a wrapper around a pandas data frame object to allow extra functionality. allows access to the rows of data and associated data types.

# Example Usage

Creating a data object using a file path
```py
data = Data(file_paths={'data_input': 'your/file/path/here.csv'})
```

If we have data types already defined, we can pass those in as well
```py
data = Data(file_paths, data_types)
```

If required, we can even initialise an empty Data object and load in whatever data frame and data types we like
```py
data = Data()
data.data_frame = your_data_frame
data.data_types = your_data_types
```

# Future Work

It is suspected that the Data class could be completely refactored out of the system architecture. Perhaps a simpler design would instead assert data types at reading time, and then pass a `data_frame` with set `data_types` around the system. This method may require more care to ensure that the `data_types` stay consistent, and would possibly be messier than the current design if `data_types` had to be passed as a separate object to the `data_frame`.

[activelearner]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Active-Learner
[blockinglearner]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner
[classifyinglearner]:https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner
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
