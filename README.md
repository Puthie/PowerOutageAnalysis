# PowerOutageAnalysis
Ruth George
DSC 80 Fall 2026
## Introduction
### General Introduction
In this project, I explore data on major power outages in the U.S. from January 2000 to July 2016. Major outages are defined by the Department of Energy as those that impacted at least 50,000 customers or cause a demand loss of at least 300 MW. 

I plan to use this dataset to explore the factors that cause power outages influence the severity of them. I will try to build a model that predicts how long a power outage will last after it has begun. 
### Characteristics of Dataset
The original dataset has 1534 rows and 57 columns. However, I will only be using a subset of these columns to explore my research question.
| Column | Description |
| ----------- | ----------- |
| `"YEAR"` | Year when the outage event occurred |
| `"MONTH"` | Month when the outage event occurred |
| `"U.S._STATE"` | Represents all the states in the continental U.S. |
| `"ANOMALY.LEVEL"` | Oceanic El Nino/La Nina index referring to cold and warm episodes by season |
| `"CLIMATE.CATEGORY"` | Climate episodes corresponding to the years: "Warm", "Normal", or "Cold" |
| `"CLIMATE.REGION"` | Nine climatically consistent regions in continental U.S. |
| `"OUTAGE.START.DATE"` | Day of the year when the outage event started |
| `"OUTAGE.START.TIME"` | Time of the day when the outage event started |
| `"OUTAGE.RESTORATION.DATE"` | Day of the year when power was restored to all customers |
| `"OUTAGE.RESTORATION.TIME"` | Time of the day when power was restored to all the customers |
| `"CAUSE.CATEGORY"` | Categories of all the events causing the major power outages |
| `"OUTAGE.DURATION"` | Duration of outage events (in minutes) |
| `"CUSTOMERS.AFFECTED"` | Number of customers affected by the power outage event |
| `"POPULATION"` | Population in the U.S. state in a year |
## Data Cleaning and Exploratory Data Analysis
### Data Cleaning
To start off, I dropped the columns that I wasn't planning to use, so the only columns in the dataframe are the ones above

Then, I combined the columns for `"OUTAGE.START.DATE"` and `"OUTAGE.START.TIME"` into one Timestamp column,  `"OUTAGE.START"` and combined `"OUTAGE.RESTORATION.DATE"` and `"OUTAGE.RESTORATION.TIME"` into `"OUTAGE.RESTORATION"`. I then dropped the old start and restoration columns. 

The `"OUTAGE.DURATION"` and `"CUSTOMERS.AFFECTED"` columns were strings, so I converted them to numeric values so I could do math with them. They also had some values of 0. An outage that lasts 0 minutes or does not affect any customers must be an error, so I replaced these zeroes with np.nan.

When I was conducting EDA, I noticed that population is split between three general tiers, so I created a new column `"POPULATION_TIERS"` that splits the population data into three buckets.

**maybe put a graph of that here**

**put head of df here**
### Univariate Analysis
To better understand the data, I performed some univariate analysis. 
### Bivariate Analysis
To understand the relationship between different variables, I also performed some bivariate analysis.

One visualization I made with interesting results is looking at the average outage duration by the cause of the outage. The plot shows that the cause categories have a pretty big effect on outage duration, adn that fuel supply emergencies tend to cause the longest outages.
**insert plot of Average Outage Duration by Cause of Outage**
### Interesting Aggregates
I grouped the data by the population tiers I created earlier and created a pivot table to see if different tiers of population are affected by outages of certain causes more than others. The data shows that smaller states tend to have outages caused by intentional attacks more than larger states. The states with the largest populations have the least outages caused by public appeal.
**insert pivot table here**
## Assessment of Missingness
### NMAR
### Missingness Dependency
Looking at the data, `"CUSTOMERS.AFFECTED"` has a relatively large number of missing values. I will test whether the missingness of `"CUSTOMERS.AFFECTED"` is dependent on any other columns. I chose a significance level of 0.05 and used TVD as my test statistic. 

First, I tested whether `"CUSTOMERS.AFFECTED"` was dependent on `"U.S._STATE"`, since I found it likely that certain states might be bettter at reporting this variable than others. 

**Null Hypothesis:** The missingness of `"CUSTOMERS.AFFECTED"` does not depend on `"U.S._STATE"`.
**Alternative Hypothesis:** The missingness of `"CUSTOMERS.AFFECTED"` does depend on `"U.S._STATE"`.

After conducting a permutation test, the p-value was **0.0**, so we reject the null hypothesis that `"CUSTOMERS.AFFECTED"` does not depend on `"U.S._STATE"`.
## Hypothesis Testing
## Framing a Prediction Problem
## Baseline Model
## Final Model
## Fairness Analysis