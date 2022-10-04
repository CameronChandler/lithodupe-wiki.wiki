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

DissimilarityMeasure
AbsoluteDifference
LogAbsoluteDifference
StringLengthDifference
LevenshteinDistance
NormalizedLevenshtein
LogLongLatDifference
| Attribute       | Type | Purpose |
| ---             | ---  | ---     |
| `` |  |  |

| Method                         | Parameters | Purpose |
| ---                            | ---        | ---     |
| **dissimilarity**(lon1, lat1, lon2, lat2) | **lon1**: `pdSeries`<br/>**lat1**: `pdSeries`<br/>**lon2**: `pdSeries`<br/>**lat2**: `pdSeries` |  |
|              **distance**(row) | **row**: `tuple[str, str]` |  |
| **lonlat2xyz**(lon, lat, radius) | **lon**: `pdSeries`<br/>**lat**: `pdSeries`<br/>**radius**: `float`, `default=6371` |  |
|                   **rad**(deg) | **deg**: `pdSeries` |  |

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