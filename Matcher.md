# Matcher

# Purpose

Group duplicated record IDs into one cluster so that records in the same cluster mean they are duplicated while records in different clusters mean they are distinct

# Overview

Bullet points that cover purpose of component and its role in the larger context

When is the component created? Used? Deleted?

What are the inputs/outputs of this component?

Which other components does this component talk to? What do the interactions look like?

What are the main technical underpinnings in its design?

# Details

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? What improvements are left to make?

1. _init_
2. cluster()
3. distance()
4. cluster_each_block()
5. _merge_clusters()
6. _to_graph()
7. _to_edges()

# Example Use Cases

Some code blocks here showing the various ways to use the component may be nice

# See Also

Perhaps include some links to other wiki pages here that the reader may like to check out next

[blockinglearner]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner

[classifyinglearner]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner

### References

[(sklearn.cluster.AgglomerativeClustering)](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.AgglomerativeClustering.html)