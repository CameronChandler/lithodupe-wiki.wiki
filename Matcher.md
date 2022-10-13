<p align="left"> 
<img alt="Matcher" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/matcher.png" width="10%">
</p>

The Matcher applies trained machine learning models to cluster records into groups of duplicates.

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

The [[Deduper|https://github.com/CameronChandler/lithodupe-wiki/wiki/Deduper]] relies on the Matcher to find all groups of duplicates such that it can perform deduplication. The Matcher in turn relies on a good quality [[blocker|https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner]] and [[classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]] to make sense of the data. The [[Blocker|https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner]] of course grouping together potential duplicates that the [[Classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]] then inspects more closely.

<p align="center"> 
<img alt="Matcher" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/diagram_matcher.png" width="40%">
</p>

The Matcher takes each block, and retrieves all pairwise probabilities of duplication from the [[Classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]]. It will then convert these probabilities to "distances" that quantify how dissimilar each pair is. Lastly, these distances are run through a clustering algorithm to form groups of duplicates (See [What is Clustering?](#what-is-clustering)). There are more steps outlined in [Details](#details), but essentially the output of the clustering process is taken as the final grouping of duplicates.

### Performance Tips
Clustering may take a very long time with large blocks -> break blocks can be tweaked with, but if there are truly 1000 duplicates for example, this can become intractable :/

# Code Documentation
[[See code|https://github.com/CameronChandler/lithodupe/blob/main/lithodupe/matcher.py]]

`Matcher(file_paths, data, marginal_probability, verbose)`

| Parameter            | Type | Purpose |
| ---                  | ---        | ---     |
| `file_paths` | `dict[str, str]` | Dictionary containing the location of file paths |
|               `data` | `Data` | Data to be clustered |
| `marginal_probability` | `float`, _`default=0.5`_ | Probability threshold for clustering |
| `verbose`    | `bool`, _`default=False`_ | Whether or not to print to terminal |

| Attribute    | Type | Purpose |
| ---          | ---  | ---     |
| `classifier` | `ClassifyingLearner` | Trained classifier to assign a probability of duplication to a given pair |
| `blocker`    | `BlockingLearner` | Trained blocker to segments the `data` into small blocks |
| `epsilon`    | `float` | Parameter effecting the conversion from probability to distance. Higher epsilon implies higher base distance for all probabilities |
| `margin`     | `float` | Distance threshold for clustering |

| Method                         | Parameters | Purpose |
| ---                            | ---        | ---     |
| **cluster**() |  | Retrieves blocks from `blocker` and uses these to cluster duplicates into disjoint groups |
| **break_blocks**(blocks, max_block_size) | **blocks**: `list[list[RecordID]]`<br/>**max_block_size**: `int`, _`default=300`_ | Breaks up large blocks into smaller blocks for faster cluster computation |
| **cluster_each_block**(block) | **block**: `list[RecordID]` | Detects clusters of duplicates within a single block |

# Details

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? 

### What is Clustering?
Unsupervised learning process to determine duplicates
But what even is clusteringclustering is an unsupervised machine learning methodwhere the system aims to group together the model aims to group together instances that are very similar in their featuresin our casethematcher takes in probabilities of duplication between pairsclusteringresults in a set of clustersof highly similar recordsin our case each cluster is said to contain duplicate records

### Clustering Process
Al clustering methodworks in two stepsfirst of all it gets all of the blocks from the blockerrecalled that each block containspotential duplicates and together all the blocks will ideallyat some point block every duplicate togetherhowever in each block there are many records that are not duplicates as wellhence the need for the classifierthe matcher will iterate through each blockand cluster each blockthis means it will ask the classifier2try to process and analyse every single pairevery possible pair within each blockit will need to assign a probability of duplication to every pair in each blockthe matcher will then take these probabilities and convert them into distancesso a high probabilitymeans that pair is very similarso in our feature space they should be close together and have a low distanceif a given pair is nothing like each otherthen the classifier will have assigned a near 0 probability of duplicationin our new distant space these dissimilar pairs should be placed very far apartwith all of these distances we can feed them into an agglomerative clustering algorithmthis is an algorithmthat is explained in this sectionthe agglomerative clustering algorithmis able to predict where clusters of duplicates appearin the given block using the distances between pairsas a way to measure similarityat the end of clusteringthe block has been divided into disjoint setswhere each set is a cluster of duplicatesOKsowe do one round of clustering on all of the blocking learners blocksso the problem isthat syncs the blockssince a single record can be contained in many of the blocking learners blocks since it has many different predicates and rules for blockingthis means that each record can also appear in many different clustersthis is a problemSo what we do is we merge clusters together that contain any duplicatethat contain anyof the same recordssee exampleOKso now we've got these larger merged clustersbut againthe classifier should evaluate these new clusters to see if all of the pairs in there are all duplicate or notso we take each of these new blocks merged clustersand rerun the clustering algorithm on themthis gives us a final clusteringwhich is a disjoint partitioning of the original data setand ideally has placed the data into clustersof duplicate records

There are two issues, one is that a cluster can be a subset of another cluster and another is grouping duplicates. **Connected components graph algorithm** is implemented to handle both of them.

### How to Convert a Probability into a Distance?


### Agglomerative Clustering


### Connected Components


# Example Usage

Initialise Matcher with file paths and a [[Data|https://github.com/CameronChandler/lithodupe-wiki/wiki/Data]] object
```py
from lithodupe.matcher import Matcher
from lithodupe.data import Data
file_paths = {
    'blocking_learner': 'your_blocking_learner.pkl',
    'classifying_learner': 'your_classifying_learner.pkl'
}
data = Data(file_paths={'data_input': 'your/file/path/here.csv'})
matcher = Matcher(file_paths, data)
```

Cluster records into predicted duplicates
```py
>>> matcher.cluster()
[[2, 4, 5], [0, 3], [1]]
```

Break blocks into smaller chunks for faster computation
```py
>>> blocks = [[0, 1, 2, 3, 4], [4, 3]]
>>> matcher.break_blocks(blocks, max_block_size=3)
[[0, 1, 2], [3, 4], [4, 3]]
```

Detect clusters of duplicates within a single block
```py
>>> block = [0, 1, 3, 4, 7, 5]
>>> matcher.cluster_each_block(block)
[[3, 4, 7], [0], [1, 5]]
```

# Future Work

What improvements are left to make?

Linkage methods?

$$\text{dist} = \frac{\alpha(\alpha+1)(D-d)}{\text{prob}+\alpha} + d - \alpha(D-d)$$

a(a+1)(D-d) / (x+a) + d - a(D-d)

[activelearner]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Active-Learner
[blockinglearner]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner
[classifyinglearner]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner
[data]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Data
[deduper]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Deduper
[dissimilarity measures]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Dissimilarity-Measures
[gui]: https://github.com/CameronChandler/lithodupe-wiki/wiki/GUI
[home]: https://github.com/CameronChandler/lithodupe-wiki/wiki
[how it works]: https://github.com/CameronChandler/lithodupe-wiki/wiki/how-it-works
[matcher]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Matcher
[performance]: https://github.com/CameronChandler/lithodupe-wiki/wiki/performance
[predicates]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Predicates
[user guide]: https://github.com/CameronChandler/lithodupe-wiki/wiki/user-guide
