# Purpose

* Final deduplication according to existing models
* Results presenting
As `Matcher.py` executes, the input of records has been divided into clusters based on existing models. The records are potentially duplicated if they are in the same cluster while they are distinct if they are in different clustes. `Deduper.py` will pick up one survivor among each cluster as the deduplicated record. The rule of pick-up is based on *_score* method. All survuiors form the final deduplicated output.
# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview
* For each cluster, pick one record with the most informatin (the number of columns that are not empty)
Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? What improvements are left to make?


1. Created when running `lithodupe_dedupe.py` or command ```Python3 lithodupe/lithodupe_dedupe```;
2. [Input variable **marginal_probability** and dirctionary **file_paths**](https://github.com/CameronChandler/lithodupe-wiki/wiki/Deduper#input);
3. [Call `Matcher.py` to get clusters](https://github.com/CameronChandler/lithodupe-wiki/wiki/Matcher);
4. [Run main method **deduplicate**](https://github.com/CameronChandler/lithodupe-wiki/wiki/Deduper#deduplicate);
5. [Return result data](https://github.com/CameronChandler/lithodupe-wiki/wiki/Deduper#output)
Bullet points that cover purpose of component and its role in the larger context

> **classifying_learner** and **blocking_learner** are the direactions of existing trained model. **data_output** and **dropped_output** are the paths to save the output csv files. **data_input** is the raw data csv file. You can modify the paths in `config.yml` with your loacl directions of files.
* Marginal probability is important to determine the duplication. It represents to what degree/percentage two records are considered as duplicated. By default, it is set as 0.5 (50%), which means two records are supposed to be distinct if their similarity rate is lower than 50% 
and vice versa. You can edit it under **\_init_** method:
```
marginal_probability: float=0.5
```
* `Matcher.py` will be initialised with these input. (Details see [Matcher](https://github.com/CameronChandler/lithodupe-wiki/wiki/Matcher))

## deduplicate()
* This method is the main one of this class. It returns the dataframe of deduplicated records and dropped records. 
* It calls method **_pick_survivor()** to pick up survior in each cluster that `Matcher.py` divides into. 
* The survivors are listed in IDs out of order, so it sorts the IDs by raw data order and it also implements **Data.get_rows(ids)** method (Details see [Data](https://github.com/CameronChandler/lithodupe-wiki/wiki/Data)) to generate the details of the survivor records into data frames.
* It also add one column in dropped records dataframe to show the corresponding survivor records:
```
dropped_data.insert(loc=1, column='SURVIVOR_' + column.upper(), value=deduplicated_data.loc[dropped_survivors, column].to_list())
``` 

When is the component created? Used? Deleted?

What are the inputs/outputs of this component?

Which other components does this component talk to? What do the interactions look like?

What are the main technical underpinnings in its design?

## Performance Tips

# Code Documentation
[See code](https://github.com/CameronChandler/lithodupe/blob/main/lithodupe/active_learner.py)

| Parameter            | Type | Purpose |
| ---                  | ---        | ---     |
|                   `` |  |  |

| Attribute       | Type | Purpose |
| ---             | ---  | ---     |
| `` |  |  |

| Method                         | Parameters | Purpose |
| ---                            | ---     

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