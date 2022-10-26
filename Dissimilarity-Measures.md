<p align="left"> 
<img alt="Dissimilarity Measures" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/dissimilarity_measures2.PNG" width="10%">
</p>

The Dissimilarity Measures perform feature engineering to provide the [Classifier] with quality information to make predictions.

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

The raw values of a given record should hold no sway over a decision to whether or not it is a duplicate. Instead, we are interested in how similar the values of a record are to another; this is where Dissimilarity Measures come in.

<p align="center"> 
<img alt="Dissimilarity Measures" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/diagram_dissimilarity_measures.png" width="40%">
</p>

The [Classifier] generates feature vectors for each pair of records to quantify their dissimilarity across many different facets. It uses Dissimilarity Measures to perform all of these calculations by passing in values from each record.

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

### Performance Tips
One particular weakness of the Dissimilarity Measures is what to do about missing values. At the moment all missing values are invoking a default dissimilarity (of 1). This is a very crude method and can likely be improved upon substantially. It's quite possible that even something as equally crude as mean/mode imputation would out-perform this. For now, the `DEFAULT_DISSIMILARITY` can be adjusted in the global scope of `dissimilarity_measures.py`.

# Details

### LongLatDifference
The `AbsoluteDifference`, `LogAbsoluteDifference` and `StringLengthDifference` measures have self-explanatory names. However, the `LogLongLatDifference` Dissimilarity Measure is not as straight-forward. We could certainly calculate the Euclidean distance between longitude and latitude pairs on a rectangular, 2D map. This would even give good results for the most part despite the distortions towards the poles. The main issue with this method is the line that partitions the Pacific ocean where longitude 180 becomes -180. Calculating the distance between points over this line completely breaks down, so we instead turn to 3D geometry.

Using trigonometry, longitude and latitude coordinates are mapped onto a 3D sphere with radius 6371 to give xyz coordinates on an Earth-sized sphere. Euclidean distances between these points then correspond to straight-line distances in kilometres (that cut through Earth). Of course this mapping is not perfectly accurate on account of different ways of measuring longitude and latitude, and that Earth is not a perfect sphere. But these differences make no practical impact for Lithodupe's purposes.

# Example Usage

`AbsoluteDifference`
```py
>>> from lithodupe.dissimilarity_measures import AbsoluteDifference
>>> AbsoluteDifference().dissimilarity(1.0, 2)
1.0
>>> AbsoluteDifference().dissimilarity(
...     pd.Series([-1, 2]),
...     pd.Series([ 1, 1])
... )
0    1.0
1    2.0
dtype: float64
```

`LogAbsoluteDifference`
```py
>>> from lithodupe.dissimilarity_measures import LogAbsoluteDifference
>>> LogAbsoluteDifference().dissimilarity(0, 1)
0.0
>>> LogAbsoluteDifference().dissimilarity(
...     pd.Series([1, 10]),
...     pd.Series([1.1, 20])
... )
0   -1.0
1    1.0
dtype: float64
# These values have been rounded to simplify the example
```

`StringLengthDifference`
```py
>>> from lithodupe.dissimilarity_measures import StringLengthDifference
>>> StringLengthDifference().dissimilarity('12', 'a')
1
>>> StringLengthDifference().dissimilarity(
...     pd.Series(['12345', 'abc']),
...     pd.Series(['123', '123'])
... )
0    2
1    0
dtype: float64
```

`LogLongLatDifference`
```py
>>> from lithodupe.dissimilarity_measures import LogLongLatDifference
>>> LogLongLatDifference().dissimilarity(1, 2, 1, 2.1)
1.0460
>>> LogLongLatDifference().dissimilarity(
...     pd.Series([1,  180]),
...     pd.Series([2,    0]),
...     pd.Series([1,    0]),
...     pd.Series([2.1, 90])
... )
0    1.0460
1    3.9547
dtype: float64
# These values have been rounded to simplify the example
```

# Future Work

### Levenshtein Distance
The only string similarity currently in place is the `StringLengthDifference`: A relatively weak measure of dissimilarity as it makes no attempt to account for the characters contained within the text. Originally, the Levenshtein Distance was used to fill this gap and measure the "edit distance" between two words. An edit could be the addition, deletion or change of a character. "Basalt" $\rightarrow$ "basalt" is distance 1, as is "Basalt" $\rightarrow$ "asalt". This measure yields highly accurate and intuitive measures of dissimilarity between any two strings, however, was extremely slow to compute. It could be up to 1000x slower, and even worse for longer strings. Once possible way to bring this high quality measure back could be to calculate the Levenshtein distance for the first 10 characters of each string.

### Other String Dissimilarity Measures
There are many other string dissimilarity measures that are quite efficient that could be implemented. One such method could be using cosine similarity: Text values to be compared are converted into integer vectors of character counts, normalised, and then the cosine between these vectors represents a measure of dissimilarity. Other measures include the [[Dice Coefficient|https://en.wikipedia.org/wiki/S%C3%B8rensen%E2%80%93Dice_coefficient]] and [[Jaccard Index|https://en.wikipedia.org/wiki/Jaccard_index]] methods.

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
