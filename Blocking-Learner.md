# Blocking Learner

# Purpose
Block records with shared features together given a set of predicates.

# Overview

Bullet points that cover purpose of component and its role in the larger context

When is the component created? Used? Deleted?

What are the inputs/outputs of this component?

### Input

The input of `blocking_learner.py`:

| Name                 | Description                                                                  | Type       |
|----------------------|------------------------------------------------------------------------------|------------|
| data | samples selected by Active Learner/ expert labelled data/ final dataset for deduplication    | dataframe   | 


### Output

The output of `blocking_learner.py`:
| Name          | Description                                                      | Type   |
| --------------|------------------------------------------------------------------| -------|
| |  |  |

Which other components does this component talk to? What do the interactions look like?
* Uses Predicate to create predicates on different columns and generate blocks of records.
* Used by Active Learner to generate disagreement set.
* Used by Matcher to generate clusters.

What are the main technical underpinnings in its design?

# Details

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? What improvements are left to make?
* __init__

  Initialize data used for blocking.
* learning_init
* _trim

  Removes predicates that are ineffective.
* gen_all_factories

  
* init_predicates

  Initialize all predicates in a list of PredicateFactory.
* _list2set

  Converts a list of lists to a set of tuples.
* _set2list

  Converts a set of tuples to a list of lists.
* get_blocks

  Given a set of predicates, returns a list of blocks, plus samples that never blocks with others.
* is_blocked

  Given a pair of records, returns TRUE if two records are ever blocked together.
* label

  Given a pair of records, if is_blocked(pair) returns TRUE, label the pair as DUPLICATE, otherwise label the pair as DISTINCT.
* fit

  Given expert-labelled data, find a small subset of all predicates that covers all labeled duplicated pairs.
* gen_pair_predicate_matrix
* save

  Save the state of Blocking Learner.
* load

  Load the state of Blocking Learner
# Example Use Cases

Some code blocks here showing the various ways to use the component may be nice

# See Also

Perhaps include some links to other wiki pages here that the reader may like to check out next

### References

(If there are any - otherwise just delete)