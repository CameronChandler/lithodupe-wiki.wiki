# Purpose

The Data class is responsible for loading csvs and allowing access to the data.

# Overview

## Loading Data


## Why not just use a pandas dataframe?
A pandas data_frame can indeed infer data types to some extent, however, not quite as specifically as Lithodupe requires. If pandas is given a column containing both a number and a name it will assign the column as a generic `object` dtype. Lithodupe needs to know instead if it should treat the column as a number or text.


can be thought of as a wrapper around a pandas dataframe object to allow extra functionality. allows access to the rows of data and associated data types.

Data takes a dictionary of file paths 

Bullet points that cover purpose of component and its role in the larger context

When is the component created? Used? Deleted?

What are the inputs/outputs of this component?

Which other components does this component talk to? What do the interactions look like?

What are the main technical underpinnings in its design?

# API Reference

| Parameter    | Type | Purpose |
| ---          | ---  | ---     |
| `file_paths` | `dict[str, str]`, _`default=dict()`_ | Dictionary containing the location of file paths |
| `data_types` | `dict[str, Union[Type[float], str]]]`, _`default=dict()`_ | Dictionary containing the data type for each column (`float` or `'string'`) |

| Attribute    | Type | Purpose |
| ---          | ---  | ---     |
| `data_frame` | percentage set to distinguish distinct and duplicated | |

| Method       | Parameters| Purpose |
| ---          | ---       | ---     |
| `test`       | **X** `data_frame` <br/> **y** example |  yes |

`test(X, y)`
Description
| Parameters | **X** example|
|            | **y** example|

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? What improvements are left to make?

## `Data.__post_init__`

## `Data._assert_data_types`

## Performance Tips
**Wherever possible, use data types when loading data.** Pandas is utilised to load the data from a csv file into a pandas dataframe. If pandas is not given data types in advance, it must inefficiently load all of the data and then infer the data type. If pandas is given the data types, then it knows in advance exactly what to expect so can load data much more quickly (on the order of 10x).

# Example Use Cases

Creating a data object using a file path
```py
data = Data(file_paths={'data_input': 'your/file/path/here.csv'})
```

If we have data types already defined, we can pass those in as well
```py
data = Data(file_paths, data_types)
```

If required, we can even initialise an empty Data object and load in whatever dataframe and data types we like
```py
data = Data()
data.data_frame = your_data_frame
data.data_types = your_data_types
```

Some code blocks here showing the various ways to use the component may be nice

# See Also

Perhaps include some links to other wiki pages here that the reader may like to check out next

# References

(If there are any - otherwise just delete)