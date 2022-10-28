<p align="left"> 
<img alt="GUI" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/gui.png" width="10%">
</p>

The Graphical User Interface (GUI) enables the human expert to interact with the [Active Learner] during the training process. This means that an expert geologist with no machine learning or programming knowledge is able impart their knowledge into Lithodupe. **To see how to use the GUI, please visit the [User Guide].**

# Contents
- [Overview](#overview)
- [Code Documentation](#code-documentation)
- [Details](#details)     
- [Example Usage](#example-usage)
- [Future Work](#future-work)

# Overview

Lithodupe aims to encode the knowledge of an expert human into a set of rules in a machine learning model. This encoding is only possible through labelled data. As the human's time is the bottlenecking resource, it is important that the labelling process is as frictionless as possible. Furthermore, a given expert is not necessarily a skilled computer programmer who is able to manipulate Python objects with ease. For these reasons, a user-friendly GUI is key to make Lithodupe accessible to the experts who can train it. 

<p align="center"> 
<img alt="GUI" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/diagram_gui.png" width="40%">
</p>

When instantiated the GUI creates a `Window` object that in turn creates several components (listed as attributes in the [Code Documentation](#code-documentation)). The Window hooks up buttons to methods that can be called when they are pressed. One such button is the "Start" button that when pressed, creates an [Active Learner] to begin the training process. The GUI then continuously interacts with the Active Learner throughout the duration of training.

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

### Performance Tips
The GUI does not perform any computationally exhaustive tasks itself, instead deferring these to the [Active Learner]. 

# Details

### Anatomy of the GUI

This is a screenshot taken during training. Coloured boxes have been overlaid to highlight each of the GUI components which are described below.

<p align="center"> 
<img alt="GUI" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/gui%20demo.PNG" width="100%">
</p>

**Header:** The header displays the control buttons. Upon opening the GUI, the user can "Choose a File" and then "Start" training. During training the user can "Save/Quit" to save the model and exit the GUI, or "Undo" the previous label at any time. The header also displays the number of "Pairs" presented, the number of "Duplicate" labels given, and the number of "Distinct" labels given (not duplicate).

**Terminal:** The terminal displays both instructions to the user and also the given pair to be labelled. Red text indicates values that are exactly identical.

**Form:** The form includes a slider that the user can drag left or right to modify the terminal font size.

**Table:** The table allows the user to investigate all values of the two records in more detail. For example, all columns that having all missing values are presented, and users can view all of the text values that may otherwise be truncated in the terminal.

**Footer:** The footer includes the three buttons for the user to label the presented pair of records.

**Please visit the [User Guide] for more information about using the GUI.**

### Design Principles
One of the most important roles of Lithodupe is ensuring that expert knowledge is encoded in a time efficient manner. This is because human time is the most valuable resource, and therefore the bottleneck! For this reason it is very important that interactions with Lithodupe are as accessible as possible. To enable such interactions the GUI has been designed to give experts full control of the interface whilst reducing cognitive load. 

When presenting each pair, the terminal displays only the attributes where at least one value is not missing. In practice most of the data is often missing. So to avoid overwhelming the expert the GUI only displays this relevant information such that the human can make an informed decision with minimal cognitive load. Also, the expert can choose to save and quit at any time, so Lithodupe does not force a user to continue training for a set amount of time.

# Example Usage

Initialise GUI with file paths. Note that these objects do not have to exist yet, the GUI will save these objects to these file paths.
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

### More Text Colouring
Currently exact duplicate values are highlighted red in the terminal. It may be useful to highlight other values depending on the degree of similarity, e.g. near identical values could be highlighted orange. This change would further reduce cognitive load on the expert and improve the training experience.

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
