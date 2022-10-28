This page includes items to be aware of and areas to focus on for developers who wish to improve Lithodupe or take ideas from it.

# How to use this Wiki
At 14k words, this Wiki is certainly not designed to be read all at once. Instead, it serves as a reference for future developers who intend to improve upon the codebase or take ideas from it. The User Guide includes a section on [[key limitations|https://github.com/CameronChandler/lithodupe-wiki/wiki/user-guide#limitations]] which may be a good place to first look for improvements to make, otherwise each of the components concludes with a Future Work section. Also note that each component includes examples of how each component can be used.

# About the Code

### General Principles
Every effort was made to adhere to good Object Oriented Principles (OOP) when designing the system architecture and in code development. Each class ideally performs one key task (good cohesion) while knowing very little about other classes (loose coupling).

### Unit Tests
Lithodupe was designed with the intention of being more than just a prototype, but also a robust and reliable system whose results can be trusted. Unit testing has been vital in procuring such confidence and the philosophy of Test Driven Development (TDD) has pushed it to this state. If further work is to be completed on Lithodupe, it is recommended that the unit tests are maintained as additional features or components are introduced.

### `# type: ignore`
Type hinting was used to employ best practices when writing Python. However Python libraries `pandas` and `numpy` do not follow this convention. For this reason there are many `# type: ignore` comments trailing from lines of code related to these libraries. This is to silence type hinting warnings from VS Code's Pylance extension.

### Meet the Data Types
In `lithodupe/_typing.py` there are two key data types that are defined for use in Lithodupe: `RecordID = int`, and `Pair = tuple[RecordID, RecordID]`. It was found that defining these types made type hinting much clearer during development and refactoring. Extra type hints could be defined such as `Block = list[list[RecordID]]` and `Cluster = list[list[RecordID]]`, but these decisions are left to future developers and did not appear to add enough clarity to type hints to outweigh any confusion that they may cause.

# Future Work

Each component's Wiki page includes a Future Work section outlining where key improvements can be made. The following three suggestions here are quite high level and would involve much more work to implement. This is of course at the benefit of large system performance and utility gains.

### Automatic Schema Handling
At the moment Lithodupe can be used to deduplicate different schemas, but this process can be quite error-prone. If a user does not carefully manage the config file (as outlined [[here|https://github.com/CameronChandler/lithodupe-wiki/wiki/user-guide#an-aside-working-with-other-data-schemas]]) then they can easily overwrite pre-trained models or apply the incorrect model to a given schema to crash the system.

To reduce human error in system use it is important to take this work out of the human's hands. Instead, the model and data type files could be managed automatically. Since these objects are unique for a given data schema (and therefore unique for a given set of columns), each file name could be made unique by hashing the column structure.

### Continue Training
Another key limitation is that there is no way to load labels and continue training. This means that retraining must always be done from scratch and cannot be iterative. Labelled data is currently saved during training in preparation to implement this step. Implementing this functionality would allow models of higher quality to be trained as a large collection of labels could be built up over time. This would also allow users to manually find Lithodupe's mistakes and add labels to address these specific cases.

### Use for *really* Big Data
Lithodupe has been tested successfully on datasets with hundreds of columns and a million rows. However since runtime scales roughly linearly with the number of records, it may take a very long time to process hundreds of millions of rows. However, here is a concept outlining how such datasets can still be approached:

- Sort the data by longitude

- Now split into sequential chunks of 1,000,000 rows

- Allow Lithodupe to deduplicate each chunk

- Optionally repeat the process but this time sort by latitude

This method assumes that duplicates will have near identical longitude or latitude (which will miss almost all cases where this is not true). Each chunk can be processed independently so this is easily parallelised.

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
