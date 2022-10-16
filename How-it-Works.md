This page contains a high level overview of how the training and deduplication processes work. Please see the [User Guide] for information on how to use Lithodupe.

# Contents
- [Overview](#overview)
    - [What's the Main Idea?](#whats-the-main-idea)
    - [What's Active Learning?](#whats-active-learning)
- [Learning Workflow](#learning-workflow)
- [Deduplication Workflow](#deduplication-workflow)     

# Overview 

Lithodupe is utilised in two main workflows:

1. **Learning:** Lithodupe is trained one time on a specific data schema. This process involves a human expert working with Lithodupe to provide labels to pairs of records. The results of the learning process is a trained system that is ready to deduplicate.

2. **Deduplication:** This process cannot be undertaken without having first completed the learning process. Deduplication involves pointing Lithodupe to a dataset with the same schema as that seen during learning. The dataset is deduplicated and saved.

### What's the Main Idea?
Lithodupe rests on two foundational components: the [Blocker] and the [Classifier]. The Blocker is efficient but heavy-handed: it groups all records into "blocks" that share common characteristics. This means that each block may contain some duplicates. The Classifier then goes through each block with a fine-toothed comb and analyses each pair of records carefully; it will assign a probability of duplication to each pair. These probabilities are passed to higher-level components (the [Matcher] and [Deduper]) to make the final call on which records are duplicate.

<p align="center"> 
<img alt="Logo" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/func_blocker.PNG" width="15%" align='center'>
<img alt="Line" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/Line.png" width="8%" align='center'>
<img alt="Logo" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/blocker_classifier.PNG" width="30%" align='center'>
<img alt="Line" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/Line.png" width="8%" align='center'>
<img alt="Logo" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/func_classifier.PNG" width="25%" align='center'>
</p>

### What is Active Learning?
Lithodupe encodes human knowledge using an "Active Learning" process where the expert and machine learning system work together to efficiently create a trained model. At each step the system asks the human to label data that will be most beneficial to learn about. Upon the expert providing these labels, the system improves and better understands what it should learn about next. 

It is the [Blocker] and the [Classifier] in Lithodupe that require this feedback. During Active Learning, Lithodupe asks these learners about which records they disagree about. This could look like the Classifier assigning a high duplication probability to a pair that the Blocker never blocks together. Since this disagreement represents uncertainty in the system, the human can then step in and tell the learners the correct answer (whether a pair is duplicate or not). This cycle of finding disagreement and learning repeats until the learners happily agree.

<p align="center"> 
<img alt="Logo" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/disagreement.PNG" width="25%" align='center'>
<img alt="Line" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/Line.png" width="8%" align='center'>
<img alt="Logo" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/teaching.PNG" width="20%" align='center'>
<img alt="Line" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/Line.png" width="8%" align='center'>
<img alt="Logo" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/agreement.PNG" width="25%" align='center'>
</p>

# Learning Workflow

The diagram below represents a high-level overview of the learning workflow. Each part of this workflow is broken down and discussed underneath.

<p align="center"> 
<img alt="Learning Workflow" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/diagram_learn.png" width="80%">
</p>

### Human and GUI Interaction
The human expert imparts their knowledge on the system through interaction with the [GUI]. The GUI displays pairs of records to be labelled, where the next pair is sourced from the [Active Learner]. These labels are fed back into the Active Learner to improve its models. Exact details on how to use the GUI can be found in the [User Guide].

<p align="center"> 
<img alt="Learning Workflow" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/diagram_gui.png" width="40%">
</p>

### Active Learner
At learning time the [GUI] initialises an [Active Learner] that in turn initialises the [Blocker] and [Classifier] learners. In order to present the GUI with the next pair for labelling, the Active Learner must consult these learners. Additionally, labels from the GUI are passed on through the Active Learner to these base learners which are independently fit.

<p align="center"> 
<img alt="Learning Workflow" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/diagram_active_learner.png" width="40%">
</p>

### Blocker
The [Blocker] maintains a collection of [Predicates] that each encode a particular rule for blocking the data. It is responsible for deciding which Predicates yield the best blocks.

<p align="center"> 
<img alt="Learning Workflow" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/diagram_blocker.png" width="40%">
</p>

### Classifier
The [Classifier] maintains a collection of [Dissimilarity Measures] that represent particular methods of quantifying how different a pair of records are. It is responsible for performing feature engineering to create the best model for predicting duplication.

<p align="center"> 
<img alt="Learning Workflow" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/diagram_classifier.png" width="40%">
</p>

# Deduplication Workflow

The diagram below represents a high-level overview of the deduplication workflow. Each part of this workflow is broken down and discussed underneath.

<p align="center"> 
<img alt="Deduplicating Workflow" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/diagram_deduplicate.png" width="70%">
</p>

### Deduper
At deduplication time the [Deduper] takes clusters of duplicates from the [Matcher] to deduplicate. It picks a single "survivor" record from each cluster that represents the entire cluster; all other records are considered duplicates and can be dropped.

<p align="center"> 
<img alt="Deduplicating Workflow" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/diagram_deduper.png" width="30%">
</p>

### Matcher
The [Matcher] loads the trained [Blocker] and [Classifier] that are the result from the Learning Workflow. It will request blocks of potential duplicates from the Blocker, and then feed the Classifier all pairs from said blocks. The Classifier outputs a duplication probability for each pair, and the Matcher utilises this information to group records into clusters of duplicates.

<p align="center"> 
<img alt="Deduplicating Workflow" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/diagram_matcher.png" width="50%">
</p>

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
