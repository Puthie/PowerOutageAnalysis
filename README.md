# PowerOutageAnalysis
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
### Univariate Analysis
### Bivariate Analysis
### Interesting Aggregates
## Assessment of Missingness
## Hypothesis Testing
## Framing a Prediction Problem
## Baseline Model
## Final Model
## Fairness Analysis