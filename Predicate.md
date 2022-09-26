# Predicate

# Purpose
This component contains multiple predicates, which specify different rules to block records with common features together.

# Overview

Bullet points that cover purpose of component and its role in the larger context

When is the component created? Used? Deleted?

What are the inputs/outputs of this component?
* Inputs: A DataFrame
* Outputs: A list of blocks by calling Predicate.blocks

Which other components does this component talk to? What do the interactions look like?
* Used by Blocking Learner, to generate a list of blocks with different predicates

What are the main technical underpinnings in its design?

# Details

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? What improvements are left to make?

## Predicate Base Class
* __init__
* max_block_size

  Returns the size of the largest block in a list of blocks.
* _gen_blocks

  Returns a list of blocks for a given predicate.
* is_blocked

  Given a pair of records, return True if a pair is ever blocked together.
* _gen_predicate_column
* get_predicate_value
* round_down(value, dp=0)

  Round down a value to given decimal places. Default decimal place is 0, a value is rounded down to the nearest integer.
* _shift(offset=False, dp=0)

  Rounds down a value to given decimal places and an offset.
### LongLatPredicate
Records with the same rounded longitude AND latitude will be blocked together.
* __init__

  Specifies offset and decimal places.
* _gen_predicate_column

  Returns the rounded values for columns of longitude and latitude in a dataframe.
* get_predicate_value

  Returns the rounded values for longitude and latitude of a given row.
* _predicate_calc

  Calculates the rounded value for a longitude value or a latitude value or a pd.Series of lon/lat values.
* __repr__

  Returns a string representation of an object as "LongLatPredicate(offset,dp)"

### RoundPredicate
For a chosen column,  records rounded to the same value will be blocked together.
* __init__

  Specifies offset and decimal places.
* _gen_predicate_column

  Returns the rounded values for a given column in a dataframe.
* get_predicate_value

  Returns the rounded values of predicate column for a given row.
* _predicate_calc

  Calculates the rounded value for a float.
* __repr__

  Returns a string representation of an object as "RoundPredicate(column,offset,dp)"


### EqualPredicate
For a chosen column, records with the same value will be blocked together.
* __init__

  Specifies predicate column.
* _gen_predicate_column

  Returns the column used as a predicate column.
* get_predicate_value

  Returns the predicate value in a given row.
* __repr__

  Returns a string representation of an object as "EqualPredicate(column)"


### PrefixPredicate
For a chosen column, records begin with the same several characters will be blocked together. Length of prefix can be changed.
* __init__

  Specifies predicate column and prefix length.
* _gen_predicate_column

  Returns the prefix of values in predicate column.
* get_predicate_value

  Returns the prefix of predicate value in a given row.
* __repr__

  Returns a string representation of an object as "PrefixPredicate(column)"

### DisjunctivePredicate
* __init__
* _gen_predicate_column
* get_predicate_value
* __repr__

### PredicateFactory
* __init__

  Stores information required for predicate initialisation.

* init_predicate

  Instantiates a predicate based on the stored information.
* __repr__

  Returns a string representation of an object as "PredicateFactory(Predicate, {arguments})"


# Example Use Cases

Some code blocks here showing the various ways to use the component may be nice

# See Also

Perhaps include some links to other wiki pages here that the reader may like to check out next

### References

(If there are any - otherwise just delete)