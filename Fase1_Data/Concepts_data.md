# Data for Artificial Intelligence and Machine Learning

**Data** is the raw information used to train, evaluate, and improve an AI or machine learning system. It can include numbers, text, images, audio, or any other kind of observable information.

For example, a table about houses can contain their size, number of rooms, location, and sale price. A machine learning model can use these values to learn patterns and predict the price of a new house.

## Variable

A **variable** is a characteristic or quantity that can change or have different values.

In a housing dataset, variables can include:

- Size
- Number of rooms
- Location
- Sale price

Variables are often stored in columns.

## Feature

A **feature** is a variable used as input to help a machine learning model make a prediction.

For example, size and number of rooms can be features used to predict house prices.

In supervised learning, features are commonly represented by `X`.

## Label

A **label** is the correct answer or expected output associated with an example.

For example:

- An email label can be `spam` or `not spam`.
- An image label can be `cat` or `dog`.
- A house label can be its actual sale price.

In supervised learning, labels are commonly represented by `y`.

## Target

A **target** is another name for the value that a model is trying to predict.

It is the label or desired output of the model:

- Classification target: `spam` or `not spam`
- Regression target: `250000`

Feature and target are related terms, but they have different roles:

- **Features** are the inputs.
- **Target** is the output to predict.

## Dataset

A **dataset** is a collection of data organized for a task.

A dataset for supervised learning is commonly a collection of examples that contain both features and labels.

For example:

| Size | Rooms | Location | Price |
| --- | --- | --- | --- |
| 90 | 3 | North | 180000 |
| 120 | 4 | South | 250000 |
| 75 | 2 | East | 160000 |

In this dataset:

- `Size`, `Rooms`, and `Location` are features.
- `Price` is the target.

## Row

A **row** represents one example or observation in a dataset.

In the housing table, this is one row:

```text
Size: 90
Rooms: 3
Location: North
Price: 180000
```

It describes one house.

Rows are also called:

- Samples
- Examples
- Observations
- Records

## Column

A **column** represents one variable across all rows.

In the housing table:

- The `Size` column contains the size of every house.
- The `Rooms` column contains the number of rooms in every house.
- The `Price` column contains the prices to predict.

Columns are also called fields or attributes.

## Dataset dimensions

A tabular dataset can be described by its number of rows and columns:

- `n` is usually the number of rows or samples.
- `p` is usually the number of features or columns.

For example, a dataset with 100 houses and 4 variables has 100 rows and 4 columns.

## Input and output

The input is the data given to a machine learning model.

The output is the result produced by the model.

For house-price prediction:

```text
Input: size, rooms, location
Output: predicted price
```

During training, the model uses examples and their correct labels to learn patterns.

## Training data

**Training data** is the dataset used to teach a model.

The model processes the features and compares its predictions with the labels. It then adjusts its internal parameters to reduce errors.

## Test data

**Test data** is separate data used after training to measure how well the model performs on examples it has not seen during training.

The test data should not be used to train the model. This helps estimate how the model may work with new real-world data.

## Training and testing split

A dataset is often divided into two parts:

- **Training set:** Usually used to learn patterns.
- **Test set:** Used to evaluate the learned model.

A common split is 80% for training and 20% for testing, but the exact proportion depends on the dataset and problem.

## Data types

A variable can contain different types of values:

- **Numeric:** Numbers, such as `42` or `175.5`
- **Categorical:** Categories, such as `cat`, `dog`, or `small`
- **Text:** Sentences or words
- **Boolean:** Two values, usually `True` or `False`
- **Image:** Pixels that represent a picture
- **Audio:** Samples that represent sound

## Numerical and categorical features

A **numerical feature** contains numbers:

- Age
- Temperature
- Income
- Distance

A **categorical feature** contains named categories:

- Country
- Color
- Product type
- Language

Categorical values may need to be converted into numerical values before a machine learning model can use them.

## Missing values

A **missing value** means that no value was recorded for a variable in a particular row.

For example, the age of one customer may be unknown.

Common ways to handle missing values include:

- Removing the incomplete row
- Removing a column with too many missing values
- Filling the missing value using an estimate

The chosen method should depend on the problem and the amount of missing data.

## Data quality

Good data is important because a model can only learn from the information it receives.

Common data quality problems include:

- Missing values
- Duplicate rows
- Incorrect values
- Inconsistent labels
- Outliers
- Data that does not represent the real-world problem

Cleaning and checking data is often a necessary part of building a machine learning system.

## Simple X and y example

Suppose we have data for three houses:

| Size | Rooms | Price |
| --- | --- | --- |
| 90 | 3 | 180000 |
| 120 | 4 | 250000 |
| 75 | 2 | 160000 |

We can define:

```python
X = [
    [90, 3],
    [120, 4],
    [75, 2],
]

y = [180000, 250000, 160000]
```

- `X` contains the feature values.
- `y` contains the target values.