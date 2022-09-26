# Purpose

Classifying Learning is a trained LogisticRegression model used to decide weather two records in the dataset is distinct or duplicate.

# Overview

Bullet points that cover purpose of component and its role in the larger context

When is the component created? Used? Deleted?

What are the inputs/outputs of this component?

Which other components does this component talk to? What do the interactions look like?

What are the main technical underpinnings in its design?

Classifying Learning receives the output from Blocking Learning as input where rows are blocked together with similar longitude and latitude.
Classifying Learning then compares each row with the other rows in the same block and comes out with the possibility these two rows are distinct and duplicate records and gives them a label base on the possibility.

This component is consisted of functions listed below.

##**init**

Initialize the class and create initial fit

##**_gen_all_features**

Generate a list of all possible features (to be selected from)

##**fit**

Fit ClassifyingLearner to expert-labelled data

##**_feature_selection**

Select the features we will use to train the model according to their importance.

##**_gen_X**

Generate feature matrix (Nxk) for N pairs and k features

##**_gen_fake_dupes**

create some fake duplicate rows

##**_randomly_change**

Make random changes to a row such that it is a non-identical duplicate of the original

##**predict_label**

Predict label for each pair of two rows

##**predict_prob**

Predict probability of duplication for each pair

##**save**

Saves state of classifying learner

##**load**

Loads state of classifying learner

# Details

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? What improvements are left to make?

# Example Use Cases

Some code blocks here showing the various ways to use the component may be nice

# See Also

Perhaps include some links to other wiki pages here that the reader may like to check out next

# References

(If there are any - otherwise just delete)