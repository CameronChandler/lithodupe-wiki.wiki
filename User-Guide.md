This page does not explain how Lithodupe works, but instead details exactly how to use it.

# Getting Started with Lithodupe

### 1. Install Python

Lithodupe requires Python Version 3.9 or later. Download and install the correct version of Python for your operating system [[here|https://www.python.org/downloads/]].

### 2. Download Lithodupe from GitHub

Download the code as a zip file, unzip it locally and place library in whichever file directory you like.

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/github.PNG" width="80%">
</p>

### 3. Install Lithodupe's Dependencies

**3a) If using Windows:** Double click on the lithodupe folder to open it. The folder may be instead called "lithodupe-main"

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/open folder.PNG" width="25%">
</p>

Now inside of the lithodupe folder, click on the navigation bar and type `cmd`. Hit enter to open up a terminal

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/cmd.PNG" width="40%">
</p>

**3a) If using Mac:** Right click on the lithodupe folder and open a "New terminal at Folder"

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/open terminal mac.PNG" width="60%">
</p>

**3b) Then for either OS:** Type `pip3 install -r requirements.txt` to install all of Lithodupe's dependencies.

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/requirements.PNG" width="70%">
</p>

You're now ready to train and deduplicate with Lithodupe!

# Training Lithodupe

### 1. Open GUI
Opening the terminal from inside the lithodupe folder once more, type `python3 lithodupe/lithodupe_learn.py` or `python lithodupe/lithodupe_learn.py` if that doesn't work.

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/learn1.PNG" width="60%">
</p>

### 2. Choose Training Data
This will open the Graphical User Interface ([GUI]) for training. Click "Choose a File" to get started.

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/learn gui.PNG" width="70%">
</p>

This will open a prompt box where you can select any csv as your training data. Larger training data will improve quality of training, but may be slightly slower. Lithodupe has been regularly tested with training sets with 1,000,000 rows with no issues. The training data should have a header row of column names, and each row should correspond to the record of one sample. The training data must also have the exact same column names as the data to be deduplicated. It's not a problem if the training data and data to be deduplicated are the same file - in fact this is likely to give better results. Click "open" to confirm your choice of training data. 

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/choose file.PNG" width="70%">
</p>

### 3. Load Training Data
Now the training data has been chosen, click "Start" to load the data and begin training

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/chosen file.PNG" width="50%">
</p>

The training data must be loaded into Python which can be an inherently slow process depending on the data size. For a dataset of 1,000,000 rows this may take between 30s to a minute. Do not fret, this is a limitation of Python that Lithodupe has merely inherited.

After the data is loaded you will see it "Building Predicates". This is simply Lithodupe constructing some large data structures that will improve the quality of training, and this should not take as long as loading the data in the first place. See [Predicates] for more information.

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/loading data.PNG" width="50%">
</p>

### 4. Training
Now the data is loaded, Lithodupe is ready to work with you! There are only three areas to control during training:

- There are three labelling buttons down the bottom
- The slider can be dragged left or right to adjust the font size of the terminal
- There is an "Undo" button to remove the last label that was provided

So during training, **how do you know which label to give?** Lithodupe relies on the human expert giving perfectly accurate labels, so please take your time when labelling.

If you believe that the two records presented represent **the exact same analysis** conducted on **the exact same sample**, then please select **"Duplicate"**. If you believe that the two records represent **two different samples**, or **two different analyses** conducted on the same sample, then please selected **"Not Duplicate"**. If you are unsure to the point that you are not confident in either option, please select "Unsure". 

Note that these edge cases where the expert struggles to determine duplication are likely **the most valuable records to label** for the system - so please do your best to spend time analysing the records to determine if they are duplicate. However, it is always better to click "Unsure" than incorrectly clicking the other two. Lithodupe will discard pairs that are labelled "Unsure" and not learn anything from it.

Features that can help identify duplication include checking if sample names and long/lat coordinates are identical or nearly identical, and checking if the majority of numeric columns identical (to a certain level of precision). Lithodupe will highlight exact duplicate values in red (see rock_name = "basalt" in the screenshot below).

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/data loaded.PNG" width="80%">
</p>

Every ten pairs presented, Lithodupe will take some time to come up with even better pairs to present to the human. It will say "Recalculating Disagreement Set to find better pairs to label". This process can take between 5-30s depending on the size of the training dataset. See [[Active Learner - Supplementing Unlabelled Pairs|https://github.com/CameronChandler/lithodupe-wiki/wiki/Active-Learner#why-supplement-unlabelled_pairs]] for more information.

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/Recalculating.PNG" width="90%">
</p>

### 5. Finishing Training
When should the expert stop training? A single number cannot be given here as it is dependent on how complex the training set and deduplication scenarios are. However, anecdotally it appears that a minimum of 10 duplicate labels and 50 not-duplicate labels should be given to train a quality model. More is always better, but remember that Lithodupe is designed to save expert time.

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/stop.PNG" width="50%">
</p>

When the expert concludes training, they should press "Save/Quit" which will save the model and close the window.

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/closing.PNG" width="50%">
</p>

### Training Results

After training, you can look at the `save` folder to see what has been created.

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/save folder.PNG" width="25%">
</p>

Inside of `save/data` there is now `data_types.pkl` which contains the type of each column in the training data (text or number). This is used during deduplication to determine the data types of new data.

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/save1.PNG" width="30%">
</p>

`save/labels` now contains a timestamped csv of all the given labels for record-keeping purposes.

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/save2.PNG" width="30%">
</p>

The trained models and `lithodupe.log` file is saved into `save/model`. The models are used to deduplicate data.

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/save3.PNG" width="30%">
</p>

### An aside: Working with other Data Schemas

To use Lithodupe on multiple data schemas, it is important to train and deduplicate with a different [Classifier], [Blocker] and data types. That is because a model trained on one data schema cannot be used to deduplicate data of a different schema. In order to train on a new schema, new filenames must be given to the `classifying_learner`, `blocking_learner` and `data_types` in the `lithodupe/config.yml` file. This configuration file is used for both training and deduplicating, so must be used consistently across both processes also.

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/schema2.PNG" width="70%">
</p>

# Deduplicating Data

Given a trained model for a data schema, Lithodupe can deduplicate any new data of the same schema.

### 1. Specifying Data Location

To tell Lithodupe which csv file (of the same format as the training data) that you would like to deduplicate, you must give the file location in the `lithodupe/config.yml` file. Note that the `../` tells Lithodupe to look one folder further up the file structure hierarchy.

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/config.PNG" width="70%">
</p>

Once more opening the command prompt in the lithodupe folder, the deduplication process begins by typing `python lithodupe/lithodupe_dedupe.py`.

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/clustering.PNG" width="90%">
</p>

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/completed.PNG" width="90%">
</p>

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/save4.PNG" width="40%">
</p>

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/data out.PNG" width="70%">
</p>

<p align="center"> 
<img alt="Download code" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/log.PNG" width="70%">
</p>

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
