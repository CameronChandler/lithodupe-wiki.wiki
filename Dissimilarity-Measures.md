# Purpose

The Dissimilarity Measures perform feature engineering to provide the [[Classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]] with quality information to make predictions.

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

The raw values of a given record should hold no sway over a decision to whether or not it is a duplicate. Instead, we are interested in how similar the values of a record are to another; this is where Dissimilarity Measures come in.

The [[Classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]] generates feature vectors for each pair of records to quantify their dissimilarity across many different facets. It uses Dissimilarity Measures to perform all of these calculations by passing in values from each record.

## Performance Tips
Default dissimilarity

# Code Documentation
[[See code|https://github.com/CameronChandler/lithodupe/blob/main/lithodupe/dissimilarity_measures.py]]

`DissimilarityMeasure` is an abstract base class that all other dissimilarity measures inherit from

| Attribute           | Type | Purpose |
| ---                 | ---  | ---     |
| `type_` | `Union[Type[float], str]` | The `type_` of a dissimilarity measure informs the Classifier what kind of data can be passed in |

| Method                         | Parameters | Purpose |
| ---                            | ---        | ---     |
| **dissimilarity**(value1, value2) | **value1**: `pdSeries`<br/>**value2**: `pdSeries` | This method returns a numeric measure of the dissimilarity between two values |

| Dissimilarity Measure    | Value Type |  |
| ---                      | ---        | ---     |
| `AbsoluteDifference`     | `float`    | Absolute difference between two numbers |
| `LogAbsoluteDifference`  | `float`    | Log absolute difference between two numbers |
| `StringLengthDifference` | `str`      | Difference in length between two strings |
| `LogLongLatDifference`   | `tuple[float, float]` | Log difference between the xyz coordinates of two points |

# Details

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? 

### Levenshtein Distance

# Example Usage

Some code blocks here showing the various ways to use the component may be nice
```py

```

# Future Work

LevenshteinDistance
NormalizedLevenshtein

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
