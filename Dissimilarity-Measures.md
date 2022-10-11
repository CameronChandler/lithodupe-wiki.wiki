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

### Performance Tips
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

### LongLatDifference
The absolute difference the log absolute difference and the string length differencea very easy to explainin factI think then names alone give away their entire functionalityhowever the long longitude latitude difference classis a little more complicatedthe datathe daughterspositional coordinates are storedin longitude and latitude formso how do we calculate the distance between two pointsyou could of course calculates the euclidean or Manhattan distance between these two points on a flat 2D rectangular mathbutand this would even work even though of course the map is distorted so that distances near the poles are very different to distances near the equatorthat probably shouldn't matter too much the main problem is the edges of this mapfor instance the line in the Pacificwhere - 180 longitude becomes positive 180if you wanted to calculate the distance between these two pointsyeahroll longitude measure does not help you at allso a step beyond that in our dissimilarity measurewe convert long tude and latitude into XYZ coordinatesand even multiply itbyea radius of 6371to give some measure of XYZ coordinates in terms of kilometreson an earth sized spherewe can then simply calculatethe euclideandistanceyesbetween these two XYZ coordinates and this euclidean distance can be thought of a straight line distanceapproximatelymeasured in kilometres between any two points on a perfectly spherical globeagain there are small discrepancies to do with the particular way in which longshoot and latitude were measuredand of course that the earth is not a perfect spherebut these points make relatively little impactto the practical application of this dissimilarity measure2to text duplication of records


# Example Usage

`AbsoluteDifference`
```py
from lithodupe.dissimilarity_measures import AbsoluteDifference
AbsoluteDifference().dissimilarity(1.0, 2)
>>> 1.0
AbsoluteDifference().dissimilarity(
    pd.Series([-1, 2]),
    pd.Series([ 1, 1])
)
>>> 0    1.0
>>> 1    2.0
>>> dtype: float64
```

`LogAbsoluteDifference`
```py
from lithodupe.dissimilarity_measures import LogAbsoluteDifference
LogAbsoluteDifference().dissimilarity(0, 1)
>>> 0.0
LogAbsoluteDifference().dissimilarity(
    pd.Series([1, 10]),
    pd.Series([1.1, 20])
)
>>> 0   -1.0
>>> 1    1.0
>>> dtype: float64
>>> # These values have been rounded to simplify the example
```

`StringLengthDifference`
```py
from lithodupe.dissimilarity_measures import StringLengthDifference
StringLengthDifference().dissimilarity('12', 'a')
>>> 1
StringLengthDifference().dissimilarity(
    pd.Series(['12345', 'abc']),
    pd.Series(['123', '123'])
)
>>> 0    2
>>> 1    0
>>> dtype: float64
```

`LogLongLatDifference`
```py
from lithodupe.dissimilarity_measures import LogLongLatDifference
LogLongLatDifference().dissimilarity(1, 2, 1, 2.1)
>>> 1.0460
LogLongLatDifference().dissimilarity(
    pd.Series([1,  180]),
    pd.Series([2,    0]),
    pd.Series([1,    0]),
    pd.Series([2.1, 90])
)
>>> 0    1.0460
>>> 1    3.9547
>>> dtype: float64
>>> # These values have been rounded to simplify the example
```

# Future Work

### Levenshtein Distance
Currently our only string to similarity measureis the string length difference dissimilarity measurethis is actually a fairly weak measure of dissimilarityas it makes no attempt to analyse the content of the textthat it is comparingoriginallywe hadanother destring dissimilarity measurebased on the levinstein distance between two stringsthis is easily thought of as a kind of edit differencedistancebeing the number of edits that you would need to make to convert 1 string into anotherthis could be changing a character from one character to anotherit could be adding a characteror it could be deleting a characterwe found that this edit distance gave a highly accurateintuitive kualiti measure of the difference between any two stringsand particularlywe used a measure called normalised levinstein distancewhich divided the edit distance by the length of the largest stringthis allowed us to quantifythe diffs this allowed us to consider differences between very long stringsand short strings on the same kind of scalethe edit distance as a percentage of charactersotherwise longer strings would always just have large edit distancesthe downside with thisdissimilarity measurewas that it took upwards of 1000 times longer to calculatethen other dissimilarity measuresand this only gets worse and worse as the text gets longer and longerascentia Lee it is a very expensive dissimilarity measure to calculateeven though it is so high qualityfor this reason and this reason alonewe've removed itfrom the classifying learner however the code remains in case anyone wants to have a goit is writtenit uses the levinstein distance functionfrom a library that has written it in C++ so it is unlikely that the same algorithm can be usedbut more efficientlywhat's more likelyis that a simpler less informative algorithm could be implemented but perhaps one that is much much fasterfor examplewe could make use of bloom philtresand then calculate the euclidean or cosine distance between the bloom philtres of each stringhere's an example below of what that could look like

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
