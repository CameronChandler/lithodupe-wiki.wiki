This page includes items to be aware of and areas to focus on for developers who wish to improve Lithodupe or take ideas from it.

# General Principles

# How to use this Wiki
At 14k words, this Wiki is certainly not designed to be read all at once. Instead, it serves as a reference for future developers who intend to improve upon the codebase or take ideas from it. The User Guide includes a section on key limitations LINK which may be a good place to first look for improvements to make, otherwise each of the components concludes with a Future Work section. Also note that each component includes examples of how each component can be used.

# Unit Tests
Lithodupe was designed with the intention of being more than just a prototype, but also a robust and reliable system whose results can be trusted. Unit testing has been vital in procuring such confidence and the philosophy of Test Driven Development (TDD) has pushed it to this state. If further work is to be completed on Lithodupe, it is recommended that the unit tests are maintained as additional features or components are introduced.

# `type: ignore`
Type hinting was used to employ best practices when writing Python. However Python libraries `pandas` and `numpy` do not follow this convention. For this reason there are many `# type: ignore` comments trailing from lines of code related to these libraries. This is to silence type hinting warnings from VS Code's Pylance extension.

# Regarding the GUI
Refactoring work that we didn't get round to.

# Meet the Data Types
RecordIDs, Pairs

# Load labelled data to continue training

# One model per schema etc.

# Use for huge datasets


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
