Lithodupe's performance can be measured by a few key metrics: How many duplicates does it detect? How much data does it retain? How long does it take? Unfortunately these questions are difficult to answer without having ground truth. In real datasets, this knowledge is almost impossible to obtain. The solution is to generate a fake dataset such that we know exactly which records are duplicates. Then we can evaluate Lithodupe on this test set.

# Generating Artificial Data
The goal is to create a large dataset that is particularly challenging for Lithodupe, but that also mimics how real duplication occurs through corruption, omission and even typos. This section is not of particular importance to read, so please skip to [Experiment 1](#experiment-1-how-much-labelling-is-necessary) if you're not especially curious.

### 1. Randomly Sample "True" Values
We must first generate a table of randomly sampled values and duplicate rows here. Sample Name, Longitude and Latitude were included, as well as 10 text columns and 100 numeric columns.

To generate a unique row we:

1. **Generate Longitude and Latitude coordinates:** These were sampled independently from uniform distributions $U(-180, 180)$ and $U(-90, 90)$ respectively.

2. **Generate the text values:** The length of column $i$ ( $i\in\{1,...,10\}$ ) is sampled from Poisson distributions of mean $2+2i$. Sample name was generated with a mean of 7. Using this given length, characters were then uniformly sampled from all letters, numbers and keyboard symbols.

3. **Generate the 100 numeric values:** For columns $i$ ( $i \in \{1, ..., 100\}$ ), $X_i$ was sampled from an Exponential distribution with mean $99/[199-x]$, and $Y_i$ was sampled from the uniform distribution $U(0, 50)$. The final value for each column is then $Z_i = 10^{(X_i-2)} + Y_i$

Note that each column has been generated with slightly different true underlying distributions to mimic how real data may form.

Once a sample is generated, it is then randomly duplicated anywhere between 0-9 times.

<p align="center"> 
<img alt="Fig1" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/table1.PNG" width="65%">
</p>

### 2. Delete Data

Next, 2/3rds of the text and numeric values are deleted to imitate data either being lost or never recorded. Note that Sample Name, Longitude and Latitude are never deleted just like in real datasets.

<p align="center"> 
<img alt="Fig1" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/table2.PNG" width="65%">
</p>

### 3. Resample Data

Of the remaining data, 10% is resampled again using the aforementioned sampling methods. This mimics data corruption where data is mistakenly overwritten with incorrect values.

<p align="center"> 
<img alt="Fig1" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/table3.PNG" width="65%">
</p>

### 4. Add Noise

Noise is added to 75% of the untouched data as if rounding errors or typos have modified the data.

For numeric data, $X$ is sampled from the uniform distribution $U(0, 1)$ and $(10^X - 1)/90$ is added to the value.

For text data, each character has a 5% chance of being deleted, and then a number of characters $N$ is sampled from a binomial distribution `Bin(len(text), p=0.05)`. $N$ random characters are then added at random location in the text.

<p align="center"> 
<img alt="Fig1" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/table4.PNG" width="65%">
</p>

What remains is a very challenging dataset to deduplicate - perfect for testing Lithodupe's capabilities.

# Experiment 1: How much labelling is necessary?

With the above process, an entirely artificial dataset of 10,000 rows was constructed for testing purposes. In this dataset we have the privilege of knowing the ground truth, so can perfectly assess the performance of Lithodupe by any measure we desire.

The data was labelled in Lithodupe where the state of the machine learning system was saved after each label. This enables progressive evaluation of deduplication performance as a function of number of expert labels given.

The following two plots display the results:

<p align="center"> 
<img alt="Fig1" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/duplicates_detected.png" width="49%">
<img alt="Fig2" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/remaining_records.png" width="49%">
</p>

We know exactly how many duplicates there are, and which records they correspond to, so we can accurately calculate how many were correctly dropped. The above chart demonstrates that after 100 labels, Lithodupe was able to detect (and drop) 80% of the duplicates present in the data. Of course with too few labels (<10) performance was quite poor with less than 50% of duplicates found.

This second graph then displays how many of the true records were retained. Anything below 100% is not ideal, but in order to drop duplicates we must risk dropping unique rows too. We also see that as the system gets more confident with dropping more duplicates, it begins to drop a few more unique records also.

# Experiment 2: Balancing the trade-off between dropping duplicates and retaining unique records

In the Matcher we have a hyperparameter that acts as a probability threshold for determining when we will consider a pair of records to be duplicate. By default, this is set at 50%: If the classifier determines that a pair has a 60% chance of being duplicate, then this parameter value dictates that they should be called duplicate. If we set this parameter to 90%, then the 60% probability is now said to be not duplicate.

This means that increasing the parameters makes the system more conservative: less likely to label duplicates unless it is very sure. Decreasing the parameter makes the system more likely to find duplicates as it has a lower threshold for labelling duplication, however, it is then prone to mislabelling more distinct records as duplicate. Let’s observe how this parameter works on our fake dataset:

When we set this threshold to near 0%, the system will determine that pairs are duplicate even when the Classifier assigns a low probability to this. In such cases we detect almost all the duplicates – but this is likely a result of the system incorrectly saying that most records are duplicate. At the other extreme, if the threshold is set to near 100% the system is very conservative and therefore unlikely to detect duplicates unless it is very certain. With a threshold of 99% Lithodupe found about 30% of the duplicates here. Recall that the default value is 50%.

Now let’s look at the flip-side: How many records did we retain?

<p align="center"> 
<img alt="Fig3" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/marginal_prob_duplicates_detected.png" width="48%">
<img alt="Fig4" src="https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/marginal_prob_remaining_records.png" width="48%">
</p>

So when we set the parameter near 0, we did indeed detect almost all of the duplicates, but in the above graph we see that this came at the cost of dropping half of the true data – far from ideal.

Let’s now zoom in on this graph and restrict y to 97%-100%.  

![Zoomed In](https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/marginal_prob_remaining_records_zoom.png)

We now get a clearer picture of how the threshold interacts with the retained records at more reasonable threshold values. As the threshold increases, Lithodupe becomes more conservative, drops less, and therefore retains more of the true records (at the cost of retaining more duplicates also).

# Experiment 3: But how long will this take?

This experiment was fairly straightforward: Lithodupe was used to deduplicate datasets of the following sizes: 10, 20, 50, 100, 200, 500, … all the way up to 50k and 100k records. The time taken to do so was recorded and plotted below on log scales. 

![Runtime](https://github.com/CameronChandler/lithodupe-wiki/blob/main/images/runtime.png)

We can see an approximately linear trend, indicating that 10x the records implies 10x the runtime. The smallest dataset with just 10 rows took over a second to deduplicate, while the largest dataset of 100k rows took about 3 hours. The linear trend is great news! It indicates that the runtime will scale accordingly in proportion to the size of the dataset rather than explode into computational intractability.

More experimentation is needed here with even larger datasets as we see that suspicious uptick right at 100k. This could indicate that for very large datasets (>100k records) the runtime may start to grow super-linearly (i.e., faster than we’d like).

# Comparison to a Baseline
Using the knowledge of how the artificial data was generated, we can engineer a performant baseline to deduplicate the fake data. The steps are outlined below:

1. Block data by longitude and latitude. This makes use of Lithodupe's [Predicates] to efficiently group together potential duplicates. Note that this will also miss the cases where longitude or latitude were resampled during the data generation.

2. Initialise each record to be a cluster of size 1

3. For each pair in each block: If predicted to be duplicate, merge each record's clusters. How to predict duplication?

    - Get the percentage of non-missing float values that are within 1% of each other

    - Get the percentage of non-missing string values that are within 50% of each other (as measured by [[normalised Levenshtein distance|https://github.com/CameronChandler/lithodupe-wiki/wiki/Dissimilarity-Measures#levenshtein-distance]])

    - If these two percentages are both above 10%, then we say that the pair is duplicate

This baseline is quite hard-coded and was tuned to work well for the fake dataset (which was only possible since we knew ground truth). This means that it would not work as well in practice, so serves as an exemplar of deduplicating performance in this artificial environment.

| Metric                   | Lithodupe | Baseline |
| ---                      | ---       | ---      |
| Duplicates detected (%)  | 83%       |  75%     |
| True data retained (%)   | 99.4%     |  99.9%   |
| Runtime for 10k rows (mins) | 10 | 2 |

We see that Lithodupe takes 5x longer but detects more duplicates, while retaining roughly the same amount of data. Yet we still prefer Lithodupe due to its extra capability:

- Lithodupe will work on any geospatial dataset

- Lithodupe can learn new novel rules under new duplication scenarios

- Lithodupe can be intuitively tuned to be more aggressive/conservative with duplicate detection


# A final note (and a grain of salt)
Note that these experiments were all run on almost maliciously designed data that was intended to represent a worst-case scenario. This was in the hope that real results would exceed the performance demonstrated here.

On the other hand, these results are all based on a single dataset that has been trained a single time (with perfect labels). To increase confidence in results we could try with a more diverse set of test cases. 

This is all to say that these results are not necessarily reflective of real performance. Instead, the main takeaway is a better understanding of how the system behaves in general – of interest is the shape and direction of the trend lines, rather than their exact values. 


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
[Predicate]: https://github.com/CameronChandler/lithodupe-wiki/wiki/Predicates
[user guide]: https://github.com/CameronChandler/lithodupe-wiki/wiki/user-guide