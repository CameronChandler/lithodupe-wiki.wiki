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

# Details

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? What improvements are left to make?

## DissimilarityMeasures Base Class
### dissimilarity(value1, value2)
* abstract method

## AbsoluteDifference
* works on float
### dissimilarity(value1, value2)
* 
  Calculates the absolute value of the difference between two values. The dissimilarity measure between 2.1 and 2.2 is 0.1.

### \_____repr_____()
* Returns a string representation of an object as "AbsoluteDifference"
## LogAbsoluteDifferene

### dissimilarity

  Takes log base 10 on the absolute value of the difference between two values.
### \_____repr_____()

  Returns a string representation of an object as "LogAbsoluteDifference"

## StringLengthDifference

### dissimilarity

  Calculates the absolute value of difference between lengths of two strings.
### \_____repr_____()

  Returns a string representation of an object as "StringLengthDifference"
## LogLongLatDifference
### dissimilarity

  Returns dissimilarity score between two points with longitude and latitude.
### lonlat2xyz

  Converts longitude and latitude into xyz coordinates.
### rad

  Converts degrees into radians
### \_____repr_____()

  Returns a string representation of an object as "LogLongLatDifference"

# Example Use Cases

Some code blocks here showing the various ways to use the component may be nice

# See Also

Perhaps include some links to other wiki pages here that the reader may like to check out next

### References

(If there are any - otherwise just delete)