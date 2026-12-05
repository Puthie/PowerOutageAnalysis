# Power Outage Analysis
Ruth George
DSC 80 Fall 2026
## Introduction
### General Introduction
In this project, I explore data on major power outages in the U.S. from January 2000 to July 2016. Major outages are defined by the Department of Energy as those that impacted at least 50,000 customers or cause a demand loss of at least 300 MW. 

I plan to use this dataset to explore the factors that cause power outages influence the severity of them. I will try to build a model that predicts how long a power outage will last after it has begun. 
### Characteristics of Dataset
The original dataset has 1534 rows and 57 columns. However, I will only be using a subset of these columns to explore my research question.

- `"YEAR"`: Year when the outage event occurred
- `"MONTH"`: Month when the outage event occurred
- `"U.S._STATE"`: Represents all the states in the continental U.S.
- `"ANOMALY.LEVEL"`: Oceanic El Nino/La Nina index referring to cold and warm episodes by season
- `"CLIMATE.CATEGORY"`: Climate episodes corresponding to the years: "Warm", "Normal", or "Cold"
- `"CLIMATE.REGION"`: Nine climatically consistent regions in continental U.S.
- `"OUTAGE.START.DATE"`: Day of the year when the outage event started
- `"OUTAGE.START.TIME"`: Time of the day when the outage event started
- `"OUTAGE.RESTORATION.DATE"`:  Time of the day when power was restored to all the customers
- `"CAUSE.CATEGORY"`:  Categories of all the events causing the major power outages
- `"OUTAGE.DURATION"`: Duration of outage events (in minutes)
- `"CUSTOMERS.AFFECTED"`: Number of customers affected by the power outage event
- `"POPULATION"`: Population in the U.S. state in a year

## Data Cleaning and Exploratory Data Analysis
### Data Cleaning
To start off, I dropped the columns that I wasn't planning to use, so the only columns in the dataframe are the ones above

Then, I combined the columns for `"OUTAGE.START.DATE"` and `"OUTAGE.START.TIME"` into one Timestamp column,  `"OUTAGE.START"` and combined `"OUTAGE.RESTORATION.DATE"` and `"OUTAGE.RESTORATION.TIME"` into `"OUTAGE.RESTORATION"`. I then dropped the old start and restoration columns. 

The `"OUTAGE.DURATION"` and `"CUSTOMERS.AFFECTED"` columns were strings, so I converted them to numeric values so I could do math with them. They also had some values of 0. An outage that lasts 0 minutes or does not affect any customers must be an error, so I replaced these zeroes with np.nan.

When I was conducting EDA, I noticed that population is split between three general tiers, so I created a new column `"POPULATION_TIERS"` that splits the population data into three buckets.

<iframe
  src="assets/pop_tiers.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

This is the first five rows of the dataframe.

|    |   YEAR |   MONTH | U.S._STATE   |   ANOMALY.LEVEL | CLIMATE.CATEGORY   | CLIMATE.REGION     | OUTAGE.START        | OUTAGE.RESTORATION   | CAUSE.CATEGORY     |   OUTAGE.DURATION |   POPULATION |   CUSTOMERS.AFFECTED |   POPULATION_TIERS |
|---:|-------:|--------:|:-------------|----------------:|:-------------------|:-------------------|:--------------------|:---------------------|:-------------------|------------------:|-------------:|---------------------:|-------------------:|
|  1 |   2011 |       7 | Minnesota    |            -0.3 | normal             | East North Central | 2011-07-01 17:00:00 | 2011-07-03 20:00:00  | severe weather     |              3060 |  5.34812e+06 |                70000 |                  0 |
|  2 |   2014 |       5 | Minnesota    |            -0.1 | normal             | East North Central | 2014-05-11 18:38:00 | 2014-05-11 18:39:00  | intentional attack |                 1 |  5.45712e+06 |                  nan |                  0 |
|  3 |   2010 |      10 | Minnesota    |            -1.5 | cold               | East North Central | 2010-10-26 20:00:00 | 2010-10-28 22:00:00  | severe weather     |              3000 |  5.3109e+06  |                70000 |                  0 |
|  4 |   2012 |       6 | Minnesota    |            -0.1 | normal             | East North Central | 2012-06-19 04:30:00 | 2012-06-20 23:00:00  | severe weather     |              2550 |  5.38044e+06 |                68200 |                  0 |
|  5 |   2015 |       7 | Minnesota    |             1.2 | warm               | East North Central | 2015-07-18 02:00:00 | 2015-07-19 07:00:00  | severe weather     |              1740 |  5.48959e+06 |               250000 |                  0 |

### Univariate Analysis
To better understand the data, I performed some univariate analysis. I graphed a lot of different columns, but I'll explain some of the more relevant results below.

Both `"OUTAGE.DURATION"` and `"CUSTOMERS.AFFECTED"` are very right skewed, which will make it difficult to predict outage duration since there are so many values near 0. This may lend itself to log-scaling both columns when creating a model.

<iframe
  src="assets/duration.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

<iframe
  src="assets/customersaffected.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

### Bivariate Analysis
To understand the relationship between different variables, I also performed some bivariate analysis.

One visualization I made with interesting results is looking at the average outage duration by the cause of the outage. The plot shows that the cause categories have a pretty big effect on outage duration, adn that fuel supply emergencies tend to cause the longest outages.

<iframe
  src="assets/durationvcause.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

### Interesting Aggregates
I grouped the data by the population tiers I created earlier and created a pivot table to see if different tiers of population are affected by outages of certain causes more than others. The data shows that smaller states tend to have outages caused by intentional attacks more than larger states. The states with the largest populations have the least outages caused by public appeal.

|   POPULATION_TIERS |   equipment failure |   fuel supply emergency |   intentional attack |   islanding |   public appeal |   severe weather |   system operability disruption |
|-------------------:|--------------------:|------------------------:|---------------------:|------------:|----------------:|-----------------:|--------------------------------:|
|                  0 |                  23 |                      13 |                  285 |          16 |              36 |              551 |                              45 |
|                  1 |                  10 |                      15 |                   24 |           0 |              24 |              123 |                              36 |
|                  2 |                  21 |                      10 |                   23 |          28 |               9 |               67 |                              39 |

## Assessment of Missingness
### NMAR
`"CUSTOMERS.AFFECTED"` may be NMAR. It's likely that when an outage is very small and doesn't affect a lot of customers, it may be left blank. This would mean that its missingness is based on the value itself and not other columns. A column that we could add that could explain the missingness is the name of the local utility company. That might explain why certain outages have missing `"CUSTOMERS.AFFECTED"`.
### Missingness Dependency
Looking at the data, `"CUSTOMERS.AFFECTED"` has a relatively large number of missing values. I will test whether the missingness of `"CUSTOMERS.AFFECTED"` is dependent on any other columns. I chose a significance level of 0.05 and used TVD as my test statistic. 

First, I tested whether `"CUSTOMERS.AFFECTED"` was dependent on `"U.S._STATE"`, since I found it likely that certain states might be bettter at reporting this variable than others. 

**Null Hypothesis:** The missingness of `"CUSTOMERS.AFFECTED"` does not depend on `"U.S._STATE"`.

**Alternative Hypothesis:** The missingness of `"CUSTOMERS.AFFECTED"` does depend on `"U.S._STATE"`.

**Test Statistic:** Total Variation Distance (TVD)

**Significance Level** 0.05

After conducting a permutation test, the p-value was **0.0**, so we reject the null hypothesis that `"CUSTOMERS.AFFECTED"` does not depend on `"U.S._STATE"`.

As you can see below, the observed TVD is much higher than the distribution of TVD under the null hypothesis, so it is very unlikely that `"CUSTOMERS.AFFECTED"` doesn't depend on `"U.S._STATE"`.

<iframe
  src="assets/missing_tvd.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Next, I tested whether `"CUSTOMERS.AFFECTED"` was dependent on `"POPULATION_TIERS"`, since I found it possible that states with higher population might be either better or worse at reporting data. 

**Null Hypothesis:** The missingness of `"CUSTOMERS.AFFECTED"` does not depend on `"POPULATION_TIERS"`.

**Alternative Hypothesis:** The missingness of `"CUSTOMERS.AFFECTED"` does depend on `"POPULATION_TIERS"`.

**Test Statistic:** Total Variation Distance (TVD)

**Significance Level** 0.05

After conducting a permutation test, the p-value was **0.112**, so we fail to reject reject the null hypothesis that `"CUSTOMERS.AFFECTED"` does not depend on `"U.S._STATE"`.

## Hypothesis Testing
**Null Hypothesis:** Severe weather and equipment failure have the same outage duration, on average.

**Alternative Hypothesis:** Severe weather and equipment failure have different outage durations, on average.

**Test Statistic:** Absolute difference in mean outage duration.

**Significance Level:** 0.05

I performed a permutation test with 10,000 simulations to create an empirical distribution of the test statistic under the null hypothesis.

I got a p-value of **0.4881**, which is greater than 0.05, so we fail to reject the null hypothesis that severe weather and equipment failure have the same mean outage duration.
## Framing a Prediction Problem
I will create a model to try to predict the duration of a power outage. This is a regression problem since `"OUTAGE.DURATION"` is a continuous variable. I am predicting outage duration because I think this is a variable that people care about a lot. 

To evaluate my model, I am using r-squared since that is a measure of how well the model explains the variation in the data. 

The time of prediction is right after an outage has begun, so the variables we will know are `"YEAR"`, `"MONTH"`, `"U.S._STATE"`, `"ANOMALY.LEVEL"`, `"CLIMATE.CATEGORY"`, `"CLIMATE.REGION"`, `"OUTAGE.START`, `"CAUSE.CATEGORY"`, `"CUSTOMERS.AFFECTED"`, and `"POPULATION"`. I will use this information to predict the duration of a major power outage.
## Baseline Model
My baseline model is a linear regression model using the features `"CAUSE.CATEGORY"` (nominal), `"POPULATION"` (quantitative), and `"CUSTOMERS.AFFECTED"` (quantitative). 

Before moving forward, I want to make it clear that I decided to transform the `"OUTAGE.DURATION"` column with a logarithm. Since the duration of the outages is very right skewed, the model would struggle to predict the durations with any accuracy. By transforming the column with a logarithm, the data is more evenly spread out and the model isn't biased toward lower outage durations.

I used a OneHotEncoder to use the `"CAUSE.CATEGORY"`, creating a column for 5 of the 6 cause categories.3. I also transformed the `"CUSTOMERS.AFFECTED"` column with a logarithm since it was very right-skewed. This helps it be a more useful feature. Before the log transformation, I imputed the data in this column using probabilistic imputation. I used `"POPULATION"` as is.

After training and fitting the model, it had a test r-squared of 0.3997. I don't think this r-squared is particularly good, but given how skewed the data is, I don't think I can expect too much better. The test and train r-squared were very similar to one another, which shows the model was not overfit.
## Final Model
My final model included the features `"SEASON"` (ordinal), `"CLIMATE.REGION"` (nominal), and `"START.HOUR"` (ordinal), along with the same features from the baseline model, `"CAUSE.CATEGORY"` (nominal), `"POPULATION"` (quantitative), and `"CUSTOMERS.AFFECTED"` (quantitative).

I included `"SEASON"` because I think that different seasons probably bring with them different challenges that might affect how long it takes to repair an outage. For example, if the weather is bad in the winter, outage duration may be higher since it takes longer for workers to get to the problem.

I included `"START.HOUR"`since it probably affects the duration of outage in a similar way to `"SEASON"` since outages during the day could potentially take longer to fix due to traffic around electricity poles.

I included `"CLIMATE.REGION"` since regions with more extreme climates might have more problems with outages that might cause them to last longer. Different regions could also have different types of infrastructure that make outages last longer or shorter than other regions.

I decided to use a RandomForestRegressor, and used GridSearchCV to find the best hyperparameters. I chose to try different max_depths for the decision tress since that controls overfitting. I also tried different minimums for number of samples on each leaf node since that can affect how the model generalizes. I also tried different criterion. The best hyperparameters were {'rf__criterion': 'squared_error',
 'rf__max_depth': 8,
 'rf__min_samples_leaf': 1,
 'rf__n_estimators': 200}

This model's r-squared was 0.4702 which is bettter than the baseline model, but not that much better. The training r-squared improved significantly, but that has to do more with the new regressor than with the model improving that much.
## Fairness Analysis
For fairness analysis, I looked at the east vs. west regions of the U.S. I used the climate regions and split them generally into two groups, east and west. I put the East North Central, Southeast, Northeast, and South regions as east, and the West, Southwest, Northwest, West North Central, and Central regions as West. 

I decided on these groups because `"CLIMATE.REGION"` had an impact on the predictions, so I want to make sure that the model is able to predict accurately regardless of what region the outage is in. 

For my evaluation metric, I used r-squared, since that shows how well the model fits the data. I conducted a permutation test with 10_000 iterations. 

**Null Hypothesis**: The model is fair. The r-squared is the same for both east coast and west coast, and any differences are due to chance.
**Alternative Hypothesis**: The model is not fair. The r-squared is higher for east coast.
**Test statistic**: Difference in r-squared (east minus west).
**Significance level**: 0.01.

After conducting the permutation test, I got a p-value of 0.0065, which is under our threshold of 0.01, so we reject the null hypothesis that the model is fair. 