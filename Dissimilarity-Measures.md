# Dissimilarity Measures

# Purpose
This component contains various dissimilarity measures working on different data types.

# Overview

Bullet points that cover purpose of component and its role in the larger context

When is the component created? Used? Deleted?

What are the inputs/outputs of this component?

## Input and Output

### Input

The input of `dissimilarity_measures.py`:

| Name                 | Description                                                                  | Type       |
|----------------------|------------------------------------------------------------------------------|------------|
| value1, value2 | two pdSeries of data  | pdSeries   | 


### Output

The output of `dissimilarity_measures.py`:
| Name          | Description                                                      | Type   |
| --------------|------------------------------------------------------------------| -------|
| A pdSeries of dissimilarity scores| each dissimilarity score corresponds to a pair of data from value1 and value2| pdSeries |


Which other components does this component talk to? What do the interactions look like?
* Called by Classifying Learner to calculate dissimilarity scores and generate labels of a pair of records.

What are the main technical underpinnings in its design?
* A default dissimilarity of 1 is set to handle nan values in float type.

# Details

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? What improvements are left to make?

## DissimilarityMeasure Base Class
### dissimilarity(value1, value2)
* abstract method
* `value1` and `value2` are pdSeries of same length
* Returns a pdSeries of dissimilarity scores between `value1` and `value2`.

## AbsoluteDifference(DissimilarityMeasure)
* type: float

### dissimilarity(value1, value2)
* Calculate the absolute value of the difference between two values. 

### \_____repr_____()
* Returns a string representation of an object as "AbsoluteDifference".

## LogAbsoluteDifferene(AbsoluteDifference)
* Inherit from `AbsoluteDifference`.

### dissimilarity(value1, value2)
* Take log base 10 on the absolute difference between two values.

### \_____repr_____()
* Returns a string representation of an object as "LogAbsoluteDifference"

## StringLengthDifference(DissimilarityMeasure)
* type: string

### dissimilarity(value1, value2)
* Calculates the absolute value of length difference of two strings.

### \_____repr_____()
* Returns a string representation of an object as "StringLengthDifference"

## LogLongLatDifference(DissimilarityMeasure)
### dissimilarity(value1, value2)
* Take log base 10 on difference between two points with xyz coordinates.

### lonlat2xyz(lon, lat, radius)
* Converts longitude and latitude into xyz coordinates.

### rad(deg)
* Converts degrees into radians.
### \_____repr_____()

* Returns a string representation of an object as "LogLongLatDifference"

# Example Use Cases

Some code blocks here showing the various ways to use the component may be nice

# See Also

Perhaps include some links to other wiki pages here that the reader may like to check out next

### References

(If there are any - otherwise just delete)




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