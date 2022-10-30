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

The [[Deduper|https://github.com/CameronChandler/lithodupe-wiki/wiki/Deduper]] relies on the Matcher to find all groups of duplicates such that it can perform deduplication. The Matcher in turn relies on a good quality [Blocker] and [Classifier] to make sense of the data. The [Blocker] groups potential duplicates that the [Classifier] inspects more closely.

<p align="center"> 
<img alt="Matcher" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/diagram_matcher.png" width="40%">
</p>

The Matcher takes each block, and retrieves all pairwise probabilities of duplication from the [Classifier]. It will then convert these probabilities to "distances" that quantify how dissimilar each pair is. Lastly, these distances are run through a clustering algorithm to form groups of duplicates (See [What is Agglomerative Clustering?](#what-is-agglomerative-clustering)). The output of the clustering process is taken as the final grouping of duplicates, but there are more steps outlined in [Details](#details). 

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
| **cluster**() |  | Retrieve blocks from `blocker` and use these to cluster duplicates into disjoint groups |
| **break_blocks**(blocks, max_block_size) | **blocks**: `list[list[RecordID]]`<br/>**max_block_size**: `int`, _`default=300`_ | Break up large blocks into smaller blocks for faster cluster computation |
| **cluster_each_block**(block) | **block**: `list[RecordID]` | Detect clusters of duplicates within a single block |

### Performance Tips
A major weakness of the Matcher is how vulnerable it is to large blocks. The training process aims to avoid creating large blocks, but it cannot see ahead to what will happen in new datasets. If the Matcher encounters a huge block it will still attempt to process it. Given that this involves a request to the [Classifier] for all pairwise comparisons, this step can become very slow.

One option to protect against big blocks is to try training on the same dataset that is to be deduplicated. This ensures that the [Blocker] has exposure to the size of blocks and can learn to avoid them. However, in the unlikely circumstance that there are 1000s of almost-identical records in the dataset, Lithodupe may always be slow.

# Details

### How does the Matcher Find Duplicates?
The Matcher requests all blocks of potential duplicates from the [Blocker]. For each block it will perform the following:

- The Matcher asks the [Classifier] to compare all pairs of records in the block. This results in a duplication probability for each pair.
- Each probability is then converted into a distance such that it can be fed into the clustering algorithm (see [How to Convert a Probability into a Distance?](#how-to-convert-a-probability-into-a-distance)). The clustering algorithm can then detect duplicates (see [What is Agglomerative Clustering?](#what-is-agglomerative-clustering))

At this stage there are sets of suspected duplicate records such as the following example five sets:

$$(A, B, C), (D, E, F), (G, H), (C, G, I), (J)$$

Records A, B and C were found to be duplicates of each other since they were blocked together and assigned high probabilities of duplication. However, note that C and G appear in more than one set. This is an artefact of multiple blocks covering the same records. Perhaps A, B and C were blocked together with identical sample names, while C, G and I were blocked together with similar long-lat coordinates. Whatever the reason, these sets are merged together efficiently by finding connected components to give the following result, (see [What are Connected Components?](#what-are-connected-components)).

$$(A, B, C, G, H, I), (D, E, F), (J)$$

After merging, these are now disjoint sets, meaning that there is no overlap between them. This implies that each set can be clustered independently without the previous overlapping problem. Probabilities and distances are recalculated and a final clustering is achieved:

$$(A, B), (C, G, H, I), (D, E, F), (J)$$

This final partitioning will ideally group all duplicates together perfectly. We conclude that A and B are duplicates of each other, and distinct from all other records etc.

### How to Convert a Probability into a Distance?
The concept of converting a probability to a distance is a little abstract but necessary: the Classifier predicts probabilities but the clustering algorithm requires distances. A distance must then represent dissimilarity. A sharp-eyed reader may suggest that we simply use the total dissimilarity as calculated by the Classifier (which can be recovered with the negative logit function). Unfortunately this will not work as the total dissimilarity can be negative (on account of the Classifier's intercept, weighting and rescaling). Additionally, this method would offer less control by the Matcher about precisely when records should be considered duplicate. Instead it applies a functional transformation to perform the conversion. A successful transform $d(p)$ will have the following properties:

- **Similar** records (with duplication probabilities near **1**) should have **small** distances such that they **are** clustered together: $d(p\approx 1) \approx 0$
- **Dissimilar** records (with duplication probabilities near **0**) should have **large** distances such that they **are not** clustered together: $d(p\approx 0) \gg 0$
- The function should work for all probabilities (between 0 and 1 inclusive): $d(p)$ is defined $\forall p \in [0, 1]$
- The function should output distances that are strictly non-negative: $d(p) \geq 0$
- The function should be strictly decreasing over $p$ : $d'(p) < 0$ 

These properties motivate the choice for the following function to convert probabilities into distances:

$$d(p) = \frac{1}{p+\varepsilon} - 1 + \varepsilon, \qquad \varepsilon = 0.01$$

<p align="center"> 
<img alt="Probability to Distance 1" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/prob2dist1.png" width="50%">
</p>

(For the curious: [A Better Probability to Distance Conversion](#a-better-probability-to-distance-conversion))

### What is Agglomerative Clustering?

Clustering is an unsupervised machine learning method that aims to group together similar instances. Clustering algorithms will consider some form of distance/dissimilarity between records to decide how to group them. 
Agglomerative clustering is a particular family of clustering algorithms that builds clusters by successively merging or splitting clusters. In particular, Lithodupe uses agglomerative clustering with "average linkage" to merge clusters together that meet a particular criteria. When deciding whether or not to merge two clusters, Lithodupe's clustering algorithm will calculate the average distance between points in each cluster. It will then compare this to the distance associated with a 50% probability of duplication ( $d(0.5)$ - see [How to Convert a Probability into a Distance?](#how-to-convert-a-probability-into-a-distance)). If the clusters are on average closer than this, then they are merged as duplicates. This is contrary to standard clustering procedures that rely on the number of clusters to be given in advanced. Lithodupe's clustering is more organic in that the data dictates the number of clusters.

<p align="center"> 
<img alt="Agglomerative Clustering" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/agglomerative.PNG" width="40%">
</p>

In the above example, the distances (green) are averaged and compared to the threshold distance ( $d(0.5)$ ) to determine if the two clusters should be merged. Lithodupe uses the Classifier's probability predictions to calculate these distances. (See the [[Scikit-Learn Agglomerative Clustering User Guide|https://scikit-learn.org/stable/modules/clustering.html#hierarchical-clustering]] for more information).

### What are Connected Components?
In the earlier example (from [How does the Matcher Find Duplicates?](#how-does-the-matcher-find-duplicates)) the following sets were given:

$$(A, B, C), (D, E, F), (G, H), (C, G, I), (J)$$

These are merged together efficiently by considering a representative graph (below). A mathematical graph consists of edges and nodes; here each edge represents two records being in at least one set together. In the above example the nodes are A, B, C, D, E, F, G, H, I and J. Connected components are sets of nodes such that there exists a path from one node to any other. In the following image there are three connected components: $(A, B, C, G, H, I), (D, E, F)$ and $(J)$.

<p align="center"> 
<img alt="Connected Components" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/connected.PNG" width="60%">
</p>

# Example Usage

Initialise Matcher with file paths and a [Data] object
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

### A Better Probability to Distance Conversion
The aforementioned probability-to-distance formula was not very interpretable or adjustable. For this reason the following formula has been derived:

$$\text{dist(prob)} = \frac{\alpha(\alpha+1)(D-d)}{\text{prob}+\alpha} + d - \alpha(D-d)$$

<p align="center"> 
<img alt="Probability to Distance 2" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/prob2dist2.png" width="50%">
</p>

In this new formula the user can specify a maximum distance $D$ and a minimum distance $d$. The parameter $\alpha$ then controls how close the slope is to linear. $\alpha = \infty$ would specify a straight line, while $\alpha=0$ would imply that all records are distance 0 and is undefined at $p=0$. Importantly, $\alpha$ could be tuned to find an optimal curvature for this function. It should be noted that the current formula is a special case of this formula. 

### Experimentation with Other Linkage Methods
Scikit-Learn specifies [[other linkage methods|https://scikit-learn.org/stable/modules/clustering.html#hierarchical-clustering]] (merging strategies) for the Agglomerative Clustering algorithm. Anecdotally, different linkage strategies have yielded significant differences for other tasks. No differences in performances were found empirically, but more experimentation must be done to conclude that the average linkage strategy is best for Lithodupe.

[Active Learner]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Active-Learner
[Blocker]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner
[Classifier]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner
[data]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Data
[Data]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Data
[deduper]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Deduper
[Deduper]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Deduper
[Dissimilarity Measures]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Dissimilarity-Measures
[GUI]: https://github.com/CameronChandler/lithodupe-wiki/wiki/GUI
[home]: https://github.com/CameronChandler/lithodupe-wiki/wiki
[how it works]: https://github.com/CameronChandler/lithodupe-wiki/wiki/how-it-works
[Matcher]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Matcher
[performance]: https://github.com/CameronChandler/lithodupe-wiki/wiki/performance
[predicates]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Predicates
[Predicates]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Predicates
[predicate]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Predicates
[Predicate]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Predicates
[User Guide]: https://github.com/CameronChandler/lithodupe-wiki/wiki/user-guide
