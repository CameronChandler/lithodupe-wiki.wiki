# Deduper

# Motivation

As `Matcher.py` executes, the input of records has been divided into clusters based on existing models. The records are potentially duplicated if they are in the same cluster while they are distinct if they are in different clustes. `Deduper.py` will pick up one survivor among each cluster as the deduplicated record. The rule of pick-up is based on `_score` method. All survuiors form the final deduplicated output.

# Overview

## Purpose

* Final deduplication according to existing models
* Results presenting

## Process

Created when running `lithodupe_dedupe.py`

## Input and Output
### Input
The input of 'Deduper.py':

| Name                 | Description                                           | Type       | Default   |
| :------------------: |-------------------------------------------------------| :---------:| :--------:|
| marginal probability | percentage set to distinguish distinct and duplicated | variable   | 50% (0.5) |
| file_paths           | directions to read existing models and write results  | dictionary | config.yml|

### Output
The output of 'Deduper.py':
| Name                           | Description                                                        | Type     | Path          |
| :-----------------------------:|--------------------------------------------------------------------| :-------:| :------------:|
| date time data_output          | deduplicated records                                               | CSV file | ../save/data/ |
| date time dropped_output       | records dropped with indexes showing corrsponding surviors results | CSV file | ../save/data/ |
| number of dropped records      | how many records have been dropped by 'Deduper.py'                 | value    | show on screen|

1. CSV file for deduplicated records

2. CSV file for dropped records

3. Show the number of dropped records on screen

Which other components does this component talk to? What do the interactions look like?

* Matcher.py : call it when initial deduper, providing final clusters

* Data.py: read data into deduper and get the whole role by entering the record ID

What are the main technical underpinnings in its design?

* For each cluster, pick one record with the most informatin (the number of columns that are not empty)

# Details

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? What improvements are left to make?

1. _init_
2. deduplicate()
3. _pick_survivor()
4. _score()

# Example Use Cases

Some code blocks here showing the various ways to use the component may be nice

# See Also

Perhaps include some links to other wiki pages here that the reader may like to check out next

[Matcher](https://github.com/CameronChandler/lithodupe-wiki/wiki/Matcher)

### References

[sklearn.cluster.AgglomerativeClustering](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.AgglomerativeClustering.html)