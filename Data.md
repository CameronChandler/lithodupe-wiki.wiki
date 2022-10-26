<p align="left"> 
<img alt="Data" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/data.png" width="10%">
</p>

The Data class is responsible for loading csvs and allowing the rest of Lithodupe access to the data.

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

For the most part Data is just a glorified pandas DataFrame; it has some extra bells and whistles regarding data types to enable consistent treatment of data (see [Why not just use a pandas DataFrame?](#why-not-just-use-a-pandas-dataframe)). Data will read a csv from a provided file path and will infer data types if not given. Almost all of Lithodupe's classes act on Data objects in both training and deduplication.

# Code Documentation
[[See code|https://github.com/CameronChandler/lithodupe/blob/main/lithodupe/data.py]]

`Data(file_paths, data_types)`

| Parameter    | Type | Purpose |
| ---          | ---  | ---     |
| `file_paths` | `dict[str, str]`, _`default=dict()`_ | Dictionary containing the location of file paths |
| `data_types` | `dict[str, Union[Type[float], str]]]`, _`default=dict()`_ | Dictionary containing the data type for each column (`float` or `'string'`) |

| Attribute    | Type | Purpose |
| ---          | ---  | ---     |
| `data_frame` | `pd.DataFrame` | Data frame containing data |

| Method                         | Parameters | Purpose |
| ---                            | ---        | ---     |
| **get_rows**(idx) | **idx**: `Union[RecordID, list[RecordID]]` | Accessor to allow other objects to access data by `RecordID` |
| **sample_rows**(n_samples, random_state) | **n_samples**: `int`, _`default=1`_<br/>**random_state**: `Optional[int]`, _`default=None`_ | Returns a sample of rows from the `data_frame` (without replacement) |
| **to_csv**(file_path) | **file_path**: `str` | Saves the `data_frame` to file |

### Performance Tips
**Wherever possible, use data types when loading data.** If not given data types in advance, it must inefficiently load all of the data and then infer the data type. When given the data types, it knows in advance exactly what to expect so can load data much more quickly (on the order of 10x faster).

# Details

### Loading Data
When loading in data we can pass in a dictionary of data types. This allows efficient reading of the data and enables the correct predicates and dissimilarity measures to be applied to each column. If no data types are provided then the Data class will perform a simple analysis to guess the type of each column. The guessed data types are then saved and used for all future datasets of the same schema.

If the column is completely empty then it is safer to assume that the column should contain string data types. If it is incorrectly assumed to be a float then this can cause critical errors when new data comes in with string values in these columns. If the column is not empty then Data will first attempt to convert it to a float, failing that it will then leave it as a string.

There is still one way that this method can cause critical errors. If the initial dataset has a string column that happens to contain only numeric values then the assertion process will mistakenly assert that the column contains floats. A new dataset with non-numeric string values in this column will then fail to be loaded. For this reason it is important to train on a large dataset such that Lithodupe is exposed to a diversity of possible values in each column and can make an accurate assertion about the associated data types.

### Why not just use a pandas DataFrame?

A pandas data frame can indeed infer data types to some extent, however, not quite as specifically as Lithodupe requires. If pandas is given a column containing both a number and a name it will assign the column as a generic `object` dtype. Lithodupe needs to know instead if it should treat the column as a number or text.

The `data_types` are wrapped up in the Data object right with the associated `data_frame`. It is possible that pandas data frames can be used in the same way with more caution and testing. With a future refactoring the Data class could become redundant and replaced with a simple pandas data frame.

# Example Usage

Initialise a data object with file paths
```py
from lithodupe.classifying_learner import ClassifyingLearner
from lithodupe.data import Data
file_paths = {'data_input': 'your/file/path/here.csv'}
data = Data(file_paths)
```

If we have data types already defined, we can pass those in as well
```py
data_types = {
    'sample_name': 'string',
    'longitude': float,
    'latitude': float,
    'your_col1': float,
    'your_col2': 'string',
    'your_col3': float
}
data = Data(file_paths, data_types)
```

If required, we can even initialise an empty Data object and load in whatever data frame and data types we like
```py
import pandas as pd
data_frame = pd.DataFrame() # Should have data in it
data = Data()
data.data_frame = data_frame
data.data_types = data_types
```

# Future Work

### Refactor

It is suspected that the Data class could be completely refactored out of the system architecture. Perhaps a simpler design would instead assert data types at reading time, and then pass a `data_frame` with set `data_types` around the system. This method may require more care to ensure that the `data_types` stay consistent, and would possibly be messier than the current design if `data_types` had to be passed as a separate object to the `data_frame`.

### Improve Data Assertion

There is a possibility of critical errors as a result of incorrect data type assertions as discussed in [Loading Data](#loading-data). One solution is just to allow the user to specify data types through Lithodupe in advance. This is already possible through the code constructs: Simply pass a dictionary of `data_types` into `Data`.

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
