# Purpose

Classifying Learning is a trained LogisticRegression model used to decide weather two records in the dataset is distinct or duplicate.

# Overview

Bullet points that cover purpose of component and its role in the larger context

When is the component created? Used? Deleted?

What are the inputs/outputs of this component?

Which other components does this component talk to? What do the interactions look like?

What are the main technical underpinnings in its design?

Classifying Learning receives the output from Blocking Learning where rows are blocked together with similar longitude and latitude.
Classifying Learning then compares each row with the other rows in the same block and comes out with the possibility these two rows are distinct and duplicate records and gives them a label base on the possibility.

This component is consisted of functions listed below.

##**init**

##**_gen_all_features**

##**fit**

##**_feature_selection**

##**_gen_X**

##**_gen_fake_dupes**

##**_randomly_change**

##**predict_label**

##**predict_prob**

##**save**

##**load**


# Details

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? What improvements are left to make?

# Example Use Cases

Some code blocks here showing the various ways to use the component may be nice

# See Also

Perhaps include some links to other wiki pages here that the reader may like to check out next

# References

(If there are any - otherwise just delete)