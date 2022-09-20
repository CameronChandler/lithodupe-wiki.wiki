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
* _gen_blocks
* is_blocked
* round_down(value, dp=0)
* _shift(offset=False, dp=0)
### LongLatPredicate
### RoundPredicate
### EqualPredicate
### PrefixPredicate

# Example Use Cases

Some code blocks here showing the various ways to use the component may be nice

# See Also

Perhaps include some links to other wiki pages here that the reader may like to check out next

### References

(If there are any - otherwise just delete)