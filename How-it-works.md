This page contains a high level overview of how the training and deduplication processes work. Please see the [[User Guide|[user guide]]] for information on how to use Lithodupe.

[[User Guide|https://github.com/CameronChandler/lithodupe-wiki/wiki/user-guide]]


![Learning Workflow](https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/diagram_learn.png)

![Deduplicating Workflow](https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/diagram_deduplicate.png)


# Business Process Modeling Notation (BPMN)

## BPMN for training:
The following diagram shows what happens when you start to train a model by running _lithodat_learn.py_:
![alt text](https://github.com/CameronChandler/lithodupe-wiki/blob/a7116545c16b7aa3520aca4af2183af26fb7cc27/images/BPMN.png)
[(Click for larger view)](https://github.com/CameronChandler/lithodupe-wiki/blob/a7116545c16b7aa3520aca4af2183af26fb7cc27/images/BPMN.png)

## BPMN for deduplicating:
The following diagram shows what happens when you start to deduplicate csv file with trained models by running _lithodat_dedupe.py_:
![alt text](https://github.com/CameronChandler/lithodupe-wiki/blob/a7116545c16b7aa3520aca4af2183af26fb7cc27/images/BPMN2.png)
[(Click for larger view)](https://github.com/CameronChandler/lithodupe-wiki/blob/a7116545c16b7aa3520aca4af2183af26fb7cc27/images/BPMN2.png)

# Data Flow Diagram (DFD)

## Level 0 DFD: 
The following diagram shows how data flows in lithodupe system as a whole and what is the output:
![alt text](https://github.com/CameronChandler/lithodupe-wiki/blob/a7116545c16b7aa3520aca4af2183af26fb7cc27/images/DFD0.png)
[(Click for larger view)](https://github.com/CameronChandler/lithodupe-wiki/blob/a7116545c16b7aa3520aca4af2183af26fb7cc27/images/DFD0.png)

## Level 1 DFD: 
The following diagram shows how data flows bewteen two system parts, train and dedupe:
![alt text](https://github.com/CameronChandler/lithodupe-wiki/blob/a7116545c16b7aa3520aca4af2183af26fb7cc27/images/DFD1.png)
[(Click for larger view)](https://github.com/CameronChandler/lithodupe-wiki/blob/a7116545c16b7aa3520aca4af2183af26fb7cc27/images/DFD1.png)

## Level 2 DFD: 
The following diagram shows the detail data flows in each step:
![alt text](https://github.com/CameronChandler/lithodupe-wiki/blob/a7116545c16b7aa3520aca4af2183af26fb7cc27/images/DFD2.png)
[(Click for larger view)](https://github.com/CameronChandler/lithodupe-wiki/blob/a7116545c16b7aa3520aca4af2183af26fb7cc27/images/DFD2.png)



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
