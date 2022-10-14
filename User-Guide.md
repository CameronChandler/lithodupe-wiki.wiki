

the GUI initiallyasks the human to choose a file and Start learningthe human can then click on the choose a file buttonlocate the data that they wishto work withand then load that upthey are then prompted to click start eachactivates the active learning processthe human expert is then presented a pair of recordsat a timeand prompted to label this pairas duplicate unsure or not duplicatewhen we say duplicate here we mean that these two records refer to the exact same analysisso this could mean that we have the same sampleanalysed two different timesand this would correspond to not duplicatewe are interested in detecting caseswhere the exact same data is present just in two different forms in multiple different forms multiple different recordsthe human is able to see the number of pairs that they have labelled up the top rightas well as that split into how many times they labelledduplicate and how many distinct records distinct pairs that they have labelledthe humancan modify the font sizenotice side to CameronI just realised this is potentially better off in the user guide section but I will continueand of notethe human can see the data in two formsthey can observe the pair in the terminaland alsoin the table belowthe Tamil only prints rosewhere either recordhad some data present to comparethe table instead shows all columns in the dataeven if most of them have no data in themhave missing data I'm missing datawe recommend that the expert continues to train the modeluntil they have labelled at least 10 duplicates and at least 50 distinct records. Following this these requirementsbeing satisfiedthe human can then press save and quitwhich will save the model according to the location in the configfilethe human is also able to undo the previous label at any point by pressing the undo button

When to stop training

How to use for new schema?

### Logging

# Limitations
must contain latitude, longitude, sample_name
Training over 100 samples (begins to slow down on fitting time -> haven't pinned down why this is)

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
