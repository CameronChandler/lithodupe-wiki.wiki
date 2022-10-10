The Active Learner should be viewed as a manager of sorts; it is responsible for controlling the active learning process with the human expert. It decides what pairs to present to the expert and manages the [[blocker|https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner]] and [[classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]].

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

When training begins the [[GUI|https://github.com/CameronChandler/lithodupe-wiki/wiki/GUI]] is created which instantiates an Active Learner. The Active Learner is passed all of the training [[data|https://github.com/CameronChandler/lithodupe-wiki/wiki/Data]] and immediately starts preparing for learning. Learning preparation involves sampling pairs of records for human labelling, initialising the [[Blocker|https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner]] and [[Classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]], and generating the initial disagreement set.

During the training process, the Active Learner iteratively fits better models as more labels come in, and uses those better models to find better labels to present to the human. This is what makes the learning "active". At each step of the learning process the [[GUI|https://github.com/CameronChandler/lithodupe-wiki/wiki/GUI]] will pass labels to the Active Learner which then passes the next pair back to the [[GUI|https://github.com/CameronChandler/lithodupe-wiki/wiki/GUI]].

CONTENT
Explain purpose of disagreement set here - Likely best labels to present to human to improve system as disagreement represents uncertainty about how to treat a given pair. We say if the system is confident and in agreement with itself then it is probably right (assumption)

### Performance Tips
Unlabelled pairs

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

# Details

### How to Sample `unlabelled_pairs`?
When initialised the Active Learner will immediately sample a pool of `unlabelled_pairs` from which it constructs the disagreement set. The Active Learner randomly selects chunks of consecutive records from the full dataset. The `unlabelled_pairs` are then sampled from these chunks. Anecdotally, many duplicates appear consecutively in the dataset; the chunked sampling aims to take advantage of this to increase the probability of including duplicates in the training set such that the model can understand what duplication looks like.

### Why Supplement `unlabelled_pairs`?
One key problem during training was that the human was only being presented with distinct records to label. This meant the the model struggled to learn what duplication looked like since it was not exposed to these cases.

The primary source of this problem is that duplicates are rare. In a hypothetical dataset of 100 equally sized duplicate clusters, about 1% of all possible pairs are duplicate. In real datasets this number is orders of magnitude lower, (see [[What is the Problem?|LINK]]).

The solution? Every 10 pairs presented to the human, the system takes some time to find likely duplicates to present. It uses clustering infrastructure from the deduplication process to achieve this, namely the [[Matcher|https://github.com/CameronChandler/lithodupe-wiki/wiki/Matcher]] with the current state of the [[Blocker|https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner]] and [[Classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]]. This makes the training process iterative: Initial pairs and labels are used to fit a basic model; the basic model is used to produce higher quality pairs and thus labels; these better labels produce a better model etc.

DIAGRAM of iterative process

### How to Create a Disagreement Set?
The disagreement set is a sorted list of pairs that the [[Blocker|https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner]] and [[Classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]] disagree on. To construct it, the Active Learner asks for each `unlabelled_pair` if the [[Blocker|https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner]] blocks them together and the [[Classifier's|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]] probability of duplication. 

Disagreement can occur in two ways:

1. The [[Blocker|https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner]] blocks the pair, but the [[Classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]] assigns a duplicate probability <50%

2. The [[Blocker|https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner]] never blocks the pair, but the [[Classifier|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]] assigns a duplicate probability >50%

It is slightly disingenuous to pretend that the blocker can give a duplication label for a given pair by checking its blocks, however it appears to be the closest way to measure disagreement. 

### How to Sort Disagreement?
The disagreement set is sorted such that pairs exhibiting the highest level of disagreement are placed first (weighted by the kind of pairs the we need). This is achieved by scoring the disagreement of each pair.

- If the [[Blocker|https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner]] does block a pair, the disagreement is 1 - classifier's duplication probability.
- Otherwise we have pairs that are never blocked, i.e., the [[Blocker|https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner]] doesn't think that there's any chance of duplication:
    - Calculate the `ratio`: number of distinct labels to number of duplicate labels. A high ratio indicates more duplicate labels are needed, a low ratio indicates more distinct labels.
    - Calculate the disagreement as `ratio**2 * classifier_prob`.

DIAGRAM table of calculation examples

### How to Pick a Pair for Labelling?
The Active Learner is responsible for deciding which pair that the human should label next. Luckily the disagreement set is sorted, so the Active Learner can simply present the first pair exhibiting the highest level of disagreement.

However, this method empirically gave poor results: almost always presenting the human with distinct pairs when more balance is desired. To counter this behaviour, every five pairs the Active Learner instead presents the human with the pair that is most likely duplicate. This is based on the [[Classifier's|https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner]] opinion and ignores the [[Blocker|https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner]]. The net effect is a more balanced training set to yield higher quality information for the model. 

# Example Usage

Initialise Active Learner with a [[`Data`|https://github.com/CameronChandler/lithodupe-wiki/wiki/Data]] object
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
active_learner.pop()
>>> (2, 1)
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

What improvements are left to make?

Refactoring `supplement_unlabelled_pairs`

Better ways to pick pairs to present. What about cases where the classifier gives near 50% predictions?

Blocker disagreement measured by number of times pair is blocked together rather than binary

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
