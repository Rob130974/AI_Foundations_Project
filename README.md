# Titanic Survival Analysis

## Introduction

This is a portfolio project I completed as part
of my Codecademy Machine Learning and AI
Foundations course.

I chose the Titanic dataset because I was
interested in finding out what factors may
have affected a passenger's chances of survival.

I am still learning Python and data analysis,
and this project has allowed me to put some
of the skills I have learned into practice.

## Project Goals

The main goals of this project were to:

- Load and understand a dataset.
- Identify and deal with missing data.
- Clean and organise the data.
- Explore the data using statistics.
- Create graphs using Python.
- Understand relationships between variables.
- Practise using Git.

## Tools Used

- Python
- Pandas
- Matplotlib
- Jupyter Notebook
- VS Code
- Git

## The Dataset

The Titanic dataset contains information
about 891 passengers.

The information includes age, sex, passenger
class, ticket fare, family members and
whether the passenger survived.

The original dataset contained 12 columns.

## Cleaning the Data

Before analysing the data, I needed to
check for missing values and duplicate records.

I completed the following steps:

- Replaced missing ages with the median age.
- Replaced missing embarkation values with
  the most common value.
- Removed the Cabin, Name and Ticket columns.
- Checked for duplicate records.
- Checked the data types.

After cleaning, the dataset contained 891
rows and 9 columns with no missing values.

## Exploring the Data

### Overall Survival

![Overall Survival](visualisations/overall_survival.png)

Out of the 891 passengers in the dataset:

- 342 survived.
- 549 did not survive.
- Approximately 38.4% survived.

### Survival by Sex

![Survival by Sex](visualisations/survival_by_sex.png)

I found that female passengers were much
more likely to survive than male passengers.

- Female survival rate: 74.2%
- Male survival rate: 18.9%

### Survival by Passenger Class

![Survival by Class](visualisations/survival_by_class.png)

First-class passengers had a higher survival
rate than second- and third-class passengers.

- First class: 63.0%
- Second class: 47.3%
- Third class: 24.2%

### Survival by Sex and Passenger Class

![Survival by Class and Sex](visualisations/survival_by_class_and_sex.png)

By comparing sex and passenger class together,
I found that first-class female passengers
had the highest survival rate.

Third-class male passengers had the lowest
survival rate.

### Survival by Age

Children had the highest survival rate among
the age groups I analysed.

Senior passengers had the lowest survival rate.

### Correlation Analysis

I also created a correlation heatmap to help
me understand the relationships between
different numerical variables.

Passenger class and ticket fare showed the
strongest correlations with survival among
the variables I included.

I learned that correlation does not necessarily
mean that one variable causes another.

## What I Have Learned

This project has helped me develop a better
understanding of:

- Loading CSV files using Pandas.
- Working with DataFrames.
- Handling missing data.
- Using mean, median and mode.
- Grouping and comparing data.
- Creating graphs using Matplotlib.
- Understanding correlation.
- Using Markdown to document my work.
- Saving my progress using Git.

I also encountered some coding errors during
the project, which helped me understand the
importance of checking column names, variable
names and the order in which code is executed.

## Limitations

The dataset does not include every passenger
who travelled on the Titanic.

Some passenger ages were missing and had to
be estimated during data cleaning.

This may have affected some of the results.

## Conclusion

From my analysis, I found that sex and
passenger class were strongly associated
with a passenger's chances of survival.

Age and ticket fare also appeared to be
associated with survival.

Although I am still developing my skills,
this project has helped me understand how
data can be collected, cleaned, analysed
and presented.

## Next Steps

As I continue learning, I would like to:

- Improve my Python and Pandas skills.
- Become more confident writing code.
- Improve my understanding of statistics.
- Learn more about machine learning.
- Build a model to predict passenger survival.

## Project Files

- README.md
- titanic.csv
- titanic_analysis.ipynb
- visualisations/

## Author

Robert Palmer Williams

Machine Learning and AI Foundations
Student Portfolio Project