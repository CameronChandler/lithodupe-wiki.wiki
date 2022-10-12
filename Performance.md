<p align="center"> 
<img alt="Fig1" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/duplicates_detected.png" width="49%">
<img alt="Fig2" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/remaining_records.png" width="49%">
</p>

<p align="center"> 
<img alt="Fig3" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/marginal_prob_duplicates_detected.png" width="48%">
<img alt="Fig4" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/marginal_prob_remaining_records.png" width="48%">
</p>

![Zoomed In](https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/marginal_prob_remaining_records_zoom.png)

![Runtime](https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/runtime.png)

Show experiments, give metrics - precision, recall, runtime etc.

How can client trust reliability/repeatability of the system?
Validate on other test data schema

We need to have labelled test data held out from model and check how well it detects this.
Deduping Time as a function of sample size
Client would like this compared to manual clean (in terms of time, accuracy etc.)

Create smaller dataset with know clusters -> Compare to deduplication process on it -> Use measures of entropy (and other cluster similarity measures) to establish quality (as well as precision/recall)

Comparisons:
Do nothing
Random
Group by sample name and long lat (or near long lat)
Sophisticated Baseline
- Even if this performs better, we can say that Lithodupe performs well on all datasets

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
