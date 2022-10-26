<p align="left"> 
<img alt="Active Learner" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/active_learner.png" width="10%">
</p>

The Active Learner should be viewed as a manager of sorts; it is responsible for controlling the active learning process with the human expert. It decides what pairs to present to the expert and manages the [Blocker] and [Classifier].

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

When training begins the [GUI] is created which instantiates an Active Learner. The Active Learner receives the training [data] and starts preparing for learning. This involves sampling pairs of records for human labelling, initialising the [Blocker] and [Classifier], and generating the initial disagreement set.

<p align="center"> 
<img alt="Active Learner" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/diagram_active_learner.png" width="50%">
</p>

During the training process, the Active Learner iteratively fits better models as more labels come in, and uses those better models to find better labels to present to the human. This is what makes the learning "active". At each step of the learning process the GUI will pass labels to the Active Learner which then passes the next pair back to the GUI.

<p align="center"> 
<img alt="Active Learner" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/Active%20Learning.PNG" width="60%">
</p>

A large part of the Active Learner's role is on picking the next pair to present to the human. It will calculate a disagreement set to source pairs from. This set includes all of the pairs that the Blocker and Classifier disagree about. We highlight these pairs as disagreement between these sublearners may represent some uncertainty in the system about how to treat a given pair. The assumption is that when each sublearner is in agreement they are probably right.

# Code Documentation
[[See code|https://github.com/CameronChandler/lithodupe/blob/main/lithodupe/active_learner.py]]

`ActiveLearner(data, random_state, unlabelled_size)`

| Parameter            | Type | Purpose |
| ---                  | ---        | ---     |
|               `data` | `Data` | Training data |
|       `random_state` | `Optional[int]`, _`default=None`_ | Can be set to fix randomness such that learning is repeatable |
|    `unlabelled_size` | `int`, _`default=1_000`_ | Initial number of unlabelled pairs to sample from the data. The disagreement set is formed from these pairs |

| Attribute       | Type | Purpose |
| ---             | ---  | ---     |
| `all_data`   | `Data` | This is all of the training data |
| `all_pairs`  | `list[Pair]` | All pairs (unlabelled or not) to be used in the training process - this is appended to throughout training |
| `data`       | `Data` | This is a subset of the data that is passed on to the classifier and blocker. It corresponds to the records in `all_pairs` |
| `unlabelled_pairs` | `list[Pair]` | Just the pairs from `all_pairs` that are currently unlabelled (and therefore candidates for the `disagreement_set`) |
| `classifier` | `ClassifyingLearner` | Assigns a probability of duplication to a given pair |
| `blocker`    | `BlockingLearner` | Segments the `data` into small blocks |
| `disagreement_set` | `list[Pair]` | A sorted list of pairs that the `blocker` and `classifier` "disagree" on. This is a subset of `unlabelled_pairs` |

| Method                         | Parameters | Purpose |
| ---                            | ---        | ---     |
|         **fit**(pairs, labels) | **pairs**: `list[Pair]`<br/>**labels**: `list[Label]` | Fits the `blocker` and `classifier` to the expert-provided `pairs` and `labels`. Recalculates `unlabelled_pairs` and `disagreement_set` |
|             **pop**(dupe_freq) | **dupe_freq**: `int`, _`default=5`_ | Return the next pair to be presented to the human expert. Normally this is the pair with the most disagreement, but every `dupe_freq` method calls it will instead return the pair with the highest probability of duplication (according to the `classifier`) |
| **supplement_unlabelled_pairs**(file_paths, num_pairs) | **file_paths**: `dict[str, str]`<br/>**num_pairs**: `int`, _`default=500`_ | Saves current model and instantiates a `Matcher` to find potential duplicates. These pairs are then added to `unlabelled_pairs` |
|           **save**(file_paths) | **file_paths**: `dict[str, str]` | Saves current model |
|           **load**(file_paths) | **file_paths**: `dict[str, str]` | Loads a model |

### Performance Tips
If the Active Learner is taking too long between labels, it may be worth reducing the `unlabelled_size` to decrease the number of pairs that it needs to consider when generating the disagreement set. Another parameter to reduce could be the `num_pairs` in the `supplement_unlabelled_pairs` method. A simpler option may be to reduce the training set size. Lithodupe was routinely tested on training sets of up to 1,000,000 rows with no problems.

Conversely, if the Active Learner is consistently running out of pairs in the disagreement set then these two parameters can be increased. 

If not enough duplicates are being presented in training then the `dupe_freq` can be reduced in the `pop` method, or more weight can be placed on the `ratio` in `disagreement_score`.

Remaining issues with a slow Active Learner can likely be attributed to the [Blocker] and [Classifier].

# Details

### How to Sample `unlabelled_pairs`?
When initialised the Active Learner will immediately sample a pool of `unlabelled_pairs` from which it constructs the disagreement set. The Active Learner randomly selects chunks of consecutive records from the full dataset. The `unlabelled_pairs` are then sampled from these chunks. Anecdotally, many duplicates appear consecutively in the dataset; the chunked sampling aims to take advantage of this to increase the probability of including duplicates in the training set such that the model can understand what duplication looks like.

### Why Supplement `unlabelled_pairs`?
One key problem during training was that the human was only being presented with distinct records to label. This meant the the model struggled to learn what duplication looked like since it was not exposed to these cases.

The primary source of this problem is that duplicates are rare. In a hypothetical dataset of 100 equally sized duplicate clusters, about 1% of all possible pairs are duplicate. In real datasets this number is orders of magnitude lower, (see [[What is the Problem?|https://github.com/CameronChandler/lithodupe-wiki/wiki/Home#what-is-the-problem]]).

The solution? Every 10 pairs presented to the human, the system takes some time to find likely duplicates to present. It uses clustering infrastructure from the deduplication process to achieve this, namely the [Matcher] with the current state of the [Blocker] and [Classifier]. This makes the training process iterative: Initial pairs and labels are used to fit a basic model; the basic model is used to produce higher quality pairs and thus labels; these better labels produce a better model etc.

### How to Create a Disagreement Set?
The disagreement set is a sorted list of pairs that the [Blocker] and [Classifier] disagree on. To construct it, the Active Learner asks for each `unlabelled_pair` if the Blocker blocks them together and the Classifier's probability of duplication. 

Disagreement can occur in two ways:

1. The Blocker assigns a duplicate probability <50%

2. The Blocker never blocks the pair, but the Classifier assigns a duplicate probability >50%

It is slightly disingenuous to pretend that the blocker can give a duplication label for a given pair by checking its blocks, however it acts as a good proxy for measuring disagreement. 

### How to Sort Disagreement?
The disagreement set is sorted such that pairs exhibiting the highest level of disagreement are placed first (weighted by the kind of pairs the we need). This is achieved by scoring the disagreement of each pair.

- If the Blocker does block a pair, the disagreement is 1 - classifier's duplication probability.
- Otherwise we have pairs that are never blocked, i.e., the Blocker doesn't think that there's any chance of duplication:
    - Calculate the `ratio`: number of distinct labels to number of duplicate labels. A high ratio indicates more duplicate labels are needed, a low ratio indicates more distinct labels.
    - Calculate the disagreement as `ratio**2 * classifier_prob`.

Suppose there have been 5 duplicate labels and 15 distinct labels - the ratio is 15/5 = 3

| Pair | Blocker Label | Classifier Probability | Disagreement Score |
| ---  | ---           | ---                    | ---                |
| 1    | Duplicate     | 0.8                    | N/A                |
| 2    | Duplicate     | 0.3                    | 1 - 0.3 = 0.7      |
| 3    | Duplicate     | 0.1                    | 1 - 0.1 = 0.9      |
| 4    | Distinct      | 0.2                    | N/A                |
| 5    | Distinct      | 0.6                    | 3^2 * 0.6 = 5.4    |
| 6    | Distinct      | 0.9                    | 3^2 * 0.9 = 8.1    |

Pairs 1 and 4 do not represent disagreement so are not included in the disagreement set. The Active Learner will preference pair number 6 to present to the expert as it has the highest disagreement score.

### How to Pick a Pair for Labelling?
The Active Learner is responsible for deciding which pair that the human should label next. Luckily the disagreement set is sorted, so the Active Learner can simply present the first pair exhibiting the highest level of disagreement.

However, this method empirically gave poor results: almost always presenting the human with distinct pairs when more balance is desired. To counter this behaviour, every five pairs the Active Learner instead presents the human with the pair that is most likely duplicate. This is based on the [Classifier]'s opinion and ignores the [Blocker]. The net effect is a more balanced training set to yield higher quality information for the model. 

# Example Usage

Initialise Active Learner with a [Data] object
```py
from lithodupe.active_learner import ActiveLearner
from lithodupe.data import Data
data = Data(file_paths={'data_input': 'your/file/path/here.csv'})
active_learner = ActiveLearner(data)
```

Fit Active Learner with training pairs and labels
```py
from lithodupe._typing import Label
pairs = [(0, 1), (0, 2), (4, 3)]
labels = [Label.DISTINCT, Label.DUPLICATE, Label.DISTINCT]
active_learner.fit(pairs, labels)
```

Retrieve the next pair for labelling
```py
>>> active_learner.pop()
(2, 1)
```

Add higher pairs to `unlabelled_pairs`
```py
file_paths = {
    'blocking_learner': 'your_blocking_learner.pkl',
    'classifying_learner': 'your_classifying_learner.pkl'
}
active_learner.supplement_unlabelled_pairs(file_paths)
```

Save the Active Learner
```py
file_paths = {
    'blocking_learner': 'your_blocking_learner.pkl',
    'classifying_learner': 'your_classifying_learner.pkl',
    'data_types': 'your_data_types.pkl'
}
active_learner.save(file_paths)
```

Load the Active Learner
```py
file_paths = {
    'blocking_learner': 'your_blocking_learner.pkl',
    'classifying_learner': 'your_classifying_learner.pkl'
}
active_learner.load(file_paths)
```

# Future Work

### Improve Pair Choice
There are likely better ways to pick pairs to present to the human. One option may be choosing cases where the classifier gives near 50% predictions. These cases also represent uncertainty in the system. The disagreement score could also be improved by considering the number of times that a particular pair is blocked together rather than the binary outcome of whether or not the pair is ever blocked together.

### Refactoring
Code related to the `supplement_unlabelled_pairs` method was a recent addition to the codebase that may require refactoring before further work is done on the Active Learner.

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
