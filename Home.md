<p align="center"> 
<img alt="Logo" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/Lithodupe_white.png" width="9%" align='center'>
<img alt="Line" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/Line.png" width="3%" align='center'>
<img alt="Logo" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/lithodat.PNG" width="50%" align='center'>
<img alt="Line" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/Line.png" width="3%" align='center'>
<img alt="Logo" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/unimelb.PNG" width="10%" align='center'>
</p>

# What is Lithodupe?
Lithodupe is a software tool that aims to efficiently leverage human expertise to create a robust deduplication process.

# What is the Problem?
The problem is that there are duplicates in some of Lithodat's data packages. They can be particular difficult to locate as two duplicates may not share identical values. This form of duplication can happen in many ways: Some of the data may be missing in one copy but not the other; Values can be corrupted or rounded; Humans can produce typos and other transcription errors. The resulting duplicates may not resemble each other very closely in terms of raw values, but can be spotted by a human expert carefully comparing records.

The key challenges with this deduplication problem are multi-faceted:
- There are many ways that duplication can arise - this leads to duplication taking many forms such that simple rules cannot adequately catch everything
- Duplicates are rare: Only a tiny fraction (<<0.01%) of randomly sampled pairs are duplicate. This creates a large class imbalance problem.
- It is intractable to attempt to make all pairwise comparisons.

# Why Machine Learning?
It is difficult to determine a set of rules that dictates whether or not a given set of records are duplicates. Supposing that we could come up with such rules, they would likely not translate to different datasets. So it appears necessary to have human expert knowledge to complete such a task - but this of course does not scale and could take weeks for a human to deduplicate a single dataset accurately. The solution then must somehow encode human knowledge into a system that can apply it to the full dataset. This is clearly a job for Machine Learning.

# How Does Lithodupe Work?

<p align="center"> 
<img alt="Logo" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/func_blocker.PNG" width="15%" align='center'>
<img alt="Line" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/Line.png" width="6%" align='center'>
<img alt="Logo" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/blocker_classifier.PNG" width="30%" align='center'>
<img alt="Line" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/Line.png" width="6%" align='center'>
<img alt="Logo" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/func_classifier.PNG" width="20%" align='center'>
</p>

<p align="center"> 
<img alt="Logo" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/disagreement.PNG" width="25%" align='center'>
<img alt="Line" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/Line.png" width="8%" align='center'>
<img alt="Logo" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/teaching.PNG" width="20%" align='center'>
<img alt="Line" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/Line.png" width="8%" align='center'>
<img alt="Logo" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/agreement.PNG" width="25%" align='center'>
</p>

Cameron's To Do List:
- Grab stuff from sem 1 report
- home
- how it works
- notes for future developers
- performance
    - experiments
- user guide
- CONTENT, LINKs and DIAGRAMs
- Remove "we", "I", "us"
- Remove repeated links (over-linking)
- Explicit justification of algorithms
    - e.g. why use Agglomerative Clustering
- Describe how fake data for experiments was generated
- Describe what the baseline is in detail

List of Diagrams to make:
- Full training pipeline
- Full deduping pipeline
- Neighbouring components:
    - Active Learner
    - Blocking Learner
    - Classifying Learner
    - Data
    - Deduper
    - Dissimilarity Measures
    - GUI
    - Matcher
    - Predicates
- Active Learner DIAGRAM of iterative process
- Active Learner DIAGRAM table of calculation examples for disagreement score
- Blocker DIAGRAM table of successful blocking
- Classifier DIAGRAM of logistic curve

[how it works]: https://github.com/CameronChandler/lithodupe-wiki/wiki/how-it-works

Example home page: [https://github.com/Netflix/Hystrix/wiki](https://github.com/Netflix/Hystrix/wiki)

Example tutorial [https://docs.microsoft.com/en-us/azure/machine-learning/tutorial-1st-experiment-hello-world](https://docs.microsoft.com/en-us/azure/machine-learning/tutorial-1st-experiment-hello-world)

[Active Learner]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Active-Learner
[Blocker]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Blocking-Learner
[Classifier]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Classifying-Learner
[data]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Data
[Data]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Data
[deduper]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Deduper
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
