The Graphical User Interface (GUI) enables the human expert to interact with the [[Active Learner|https://github.com/CameronChandler/lithodupe-wiki/wiki/Active-Learner]] during the training process. This means that an expert geologist with no machine learning or programming knowledge is able impart their knowledge into Lithodupe.

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

Lithodupe aims to encode the knowledge of an expert human into a set of rules in a machine learning model. This encoding is only possible through labelled data. As the human's time is the bottlenecking resource, it is important that the labelling process is as frictionless as possible. Furthermore, a given expert is not necessarily a skilled computer programmer who is able to manipulate Python objects with ease. For these reasons, a user-friendly GUI is key to make Lithodupe accessible to the experts who can train it. 

When instantiated the GUI creates a `Window` object that in turn creates several components (listed as attributes in the [Code Documentation](#code-documentation)). The Window hooks up buttons to methods that can be called when they are pressed. One such button is the "Start" button that when pressed, creates an [[Active Learner|https://github.com/CameronChandler/lithodupe-wiki/wiki/Active-Learner]] to begin the training process. The GUI then continuously interacts with the Active Learner throughout the duration of training.

### Performance Tips

# Code Documentation
[[See code|https://github.com/CameronChandler/lithodupe/blob/main/lithodupe/gui.py]] and code for `Window` components [[here|https://github.com/CameronChandler/lithodupe/blob/main/lithodupe/gui_components.py]]

`GUI(file_path)`

| Parameter    | Type             | Purpose |
| ---          | ---              | ---     |
| `file_paths` | `dict[str, str]` | Dictionary containing the location of file paths |

`Window(file_path)`

| Parameter    | Type             | Purpose |
| ---          | ---              | ---     |
| `file_paths` | `dict[str, str]` | Dictionary containing the location of file paths |

| Attribute  | Type       | Purpose |
| ---        | ---        | ---     |
| `header`   | `Header`   | Displays control buttons and labelling metrics |
| `terminal` | `Terminal` | Displays text, instructions and pairs for expert to evaluate |
| `form`     | `Form`     | A small text prompt |
| `table`    | `Table`    | Displays all of the data for pairs in the form of an Excel-like table |
| `footer`   | `Footer`   | Displays labelling buttons for expert to interact with |

# Details

Here we can go into lots more depth about explaining how everything works. What are the methods, what techniques are used here? What has been tried experimentally? 

### Design Principles
Potentially the most important part of life the DUPis ensuring that the experts knowledge is encoded efficiently into the machine learning modelagainthe experts time is the bottleneck hereit is the entire reason why we need a system such as lither Jeep because the experts time is limitedand therefore valuablefor this reasonit is very important that the expert is able to interact with lither jupein an accessible and efficient mannerlife is soupthe GUI initiallyasks the human to choose a file and Start learningthe human can then click on the choose a file buttonlocate the data that they wishto work withand then load that upthey are then prompted to click start eachactivates the active learning processthe human expert is then presented a pair of recordsat a timeand prompted to label this pairas duplicate unsure or not duplicatewhen we say duplicate here we mean that these two records refer to the exact same analysisso this could mean that we have the same sampleanalysed two different timesand this would correspond to not duplicatewe are interested in detecting caseswhere the exact same data is present just in two different forms in multiple different forms multiple different recordsthe human is able to see the number of pairs that they have labelled up the top rightas well as that split into how many times they labelledduplicate and how many distinct records distinct pairs that they have labelledthe humancan modify the font sizenotice side to CameronI just realised this is potentially better off in the user guide section but I will continueand of notethe human can see the data in two formsthey can observe the pair in the terminaland alsoin the table belowthe Tamil only prints rosewhere either recordhad some data present to comparethe table instead shows all columns in the dataeven if most of them have no data in themhave missing data I'm missing datawe recommend that the expert continues to train the modeluntil they have labelled at least 10 duplicates and at least 50 distinct records. Following this these requirementsbeing satisfiedthe human can then press save and quitwhich will save the model according to the location in the configfilethe human is also able to undo the previous label at any point by pressing the undo button

# Example Usage

Initialise GUI with file paths
```py
from lithodupe.gui import GUI
file_paths = {
    'blocking_learner': 'your_blocking_learner.pkl',
    'classifying_learner': 'your_classifying_learner.pkl',
    'data_input': 'your/file/path/here.csv',
    'data_types': 'your_data_types.pkl'
}
GUI(file_paths)
```

# Future Work

What improvements are left to make?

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
