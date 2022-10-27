This page includes items to be aware of and areas to focus on for developers who wish to improve Lithodupe or take ideas from it.

# How to use this Wiki
At 14k words, this Wiki is certainly not designed to be read all at once. Instead, it serves as a reference for future developers who intend to improve upon the codebase or take ideas from it. The User Guide includes a section on key limitations LINK which may be a good place to first look for improvements to make, otherwise each of the components concludes with a Future Work section. Also note that each component includes examples of how each component can be used.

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

### Load labelled data to continue training

### One model per schema etc.

### Use for huge datasets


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
