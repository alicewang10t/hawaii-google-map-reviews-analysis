## The Relationship Between Tourism and Google Maps Reviews in Hawaii

# Introduction

When travelling, some people look for the most popular spots for tourists, while others look for spots recommended by locals. Others like to visit a mix of both. Are tourist spots or local spots more liked by tourists? Using two datasets on Google Maps Reviews in Hawaii, I want to analyze whether tourist spots are rated higher than local spots. Higher reviews are not a sign of higher quality- instead, it might mean that tourist spots (restaurants, cafes, etc.) are more catered to tourists. It could also mean that tourists are less picky, while locals have higher standards. 

The first dataset, review, contains 1,504,347 rows and 8 columns, containing information about each review. From this dataset, I will use the `time` column to analyze the change in ratings over time. 

| Column | Description |
| ------ | ----------- |
| `user_id` | ID of the reviewer |
| `name` | name of the reviewer |
| `time` | time of the review (unix time) |
| `rating` | rating of the business |
| `text` | text of the review |
| `pics` | pictures of the review |
| `resp` | business response to the review including unix time and text of the response | 
| `gmap_id` | ID of the business |

The second dataset, meta, contains 21,507 rows and 16 columns, containing information about each business. 

| Column | Description |
| ------ | ----------- |
| `name` | name of the business |
| `address` | address of the business |
| `gmap_id` | ID of the business |
| `description` | description of the business |
| `latitude` | latitude of the business |
| `longitude` | longitude of the business |
| `category` | category of the business |
| `avg_rating` | average rating of the business |
| `num_of_reviews` | number of reviews |
| `price` | price of the business |
| `hours` | open hours |
| `MISC` | MISC information (amenities, crowd, offerings, etc.) |
| `state` | current status of the business (e.g. open or closed) |
| `relative_results` | related businesses recommended by Google |
| `url` | URL of the business on Google Maps |

The most relevant columns in the meta dataset are: `avg_rating`, which is the average rating of the business. The `address` column will be used to determine the city. The `category`, `num_of_reviews`, and `price` are features that I will use to predict average rating. 

# Data Cleaning and Exploratory Data Analysis 

Before merging the two datasets, I took the following steps:
1. From the meta dataset: 
- Drop `user_id`, `name`, `pics`, and `resp` because they do not provide useful information for my analysis. 
- Convert the `time` column to datetime. 
2. From the review dataset:
- Drop `relative_results`, `url`, and `state`. These columns are IDs and only create noise. 
- Drop `name`, `description`, and `MISC` because they do not provide useful information. 
- Drop `latitude` and `longitude` because I will use `address` to determine the tourist cities. 
- Add a `tourist_text` column that is True if the review contains the words "Vacation", "Hotel", "Trip", "Visiting", "Tourist", or "Honeymoon". This helps to identify popular tourist spots, along with the city that the business is in. 
- Drop reviews with no text. 
3. Left merge the review and meta datasets on `gmap_id`. 

After merging the two datasets, I took the next steps to clean data: 
1. Replace empty values with NaN. Empty values mean there is no data, and the missing analysis must account for them correctly. 
2. Created new columns from existing columns: 
- `city` parses the city from the `address` column.
- `is_tourist` is a boolean column that is True is the city is Honolulu. 
- n_categories and main_category come from the category list.
- has_description and has_hours flag whether a business has that info.
- log_num_reviews is the log of the review count, since `num_of_reviews` is skewed. 
- tourist_text is true if the reviews mention tourist-related words.
3. Drop the columns that are no longer needed: `address`, `category`, `hours`, `description`, and `text`. 


Below are the columns of the resulting df. 

| Column | Description |
| ------ | ----------- |
| `gmap_id` | object |
| `avg_rating` | float64 |
| `num_of_reviews` | int64 |
| `price` | object |
| `price_level` | float64 |
| `city` | object |
| `is_tourist` | bool |
| `n_categories` | int64 |
| `main_category` | object |
| `has_description` | bool |
| `has_hours` | bool |
| `log_num_reviews` | float64 |
| `tourist_text` | bool |

The first few rows of the df are displayed below. 

| gmap_id                               |   avg_rating |   num_of_reviews | price   | city     | is_tourist   |   price_level |   n_categories | main_category     | has_description   | has_hours   |   log_num_reviews | tourist_text   |
|:--------------------------------------|-------------:|-----------------:|:--------|:---------|:-------------|--------------:|---------------:|:------------------|:------------------|:------------|------------------:|:---------------|
| 0x7c00456eecad3111:0x8217f9600c51f33  |          4.4 |               18 |         | Laie     | False        |           nan |              1 | Restaurant        | False             | True        |          2.94444  | False          |
| 0x7c00159b5b1b1d25:0x8d2d85d4a758290e |          4.1 |               18 |         | Kailua   | False        |           nan |              1 | Recreation center | False             | True        |          2.94444  | False          |
| 0x7954d376a8b12db3:0xa51dd57e1cc14ca9 |          5   |                6 |         | Wailuku  | False        |           nan |              1 | Food court        | False             | True        |          1.94591  | False          |
| 0x7954d370921ff6bd:0x3193ba783e26d032 |          4.8 |                8 | $       | Kahului  | False        |             1 |              1 | Coffee shop       | False             | True        |          2.19722  | False          |
| 0x7c006df045b01715:0xe945c308688e1a46 |          5   |                1 |         | Honolulu | True         |           nan |              1 | Ramen restaurant  | False             | True        |          0.693147 | False          |

## Univariate Analysis

<iframe
  src="assets/avg_rating.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

The distribution of average ratings is heavily right-skewed. The distribution is unimodal, but has a peak at 5. 

## Bivariate Analysis 

<iframe
  src="assets/box_plot.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

For this analysis, I created a box plot comparing average ratings for businesses in tourist areas (Honolulu) compared to non-tourist areas.
The median is slightly higher for non-tourist areas (4.5) than for tourist areas (4.4), and the interquartile ranges mostly overlap. 

## Interesting Aggregates 

|     1.0 |     2.0 |     3.0 |     4.0 |
|--------:|--------:|--------:|--------:|
| 4.02463 | 4.08794 | 4.27586 | 4.3875  |
| 4.23673 | 4.27867 | 4.29338 | 4.45902 |

The pivot table shows that average ratings are higher for reviews that contain words related to tourism, for every price level. The largest differences are in price levels one and two. 

# Assessment of Missingness

## NMAR Analysis

I believe the `text` column of the dataframe is Not Missing At Random (NMAR). There are many missing values, and it most likely depends on the `text` column itself. People who feel strongly about a business will take time to write text in their review. The text in Google Maps reviews usually contain either positive or negative sentiments. People who have neutral feelings are less likely to write text. Therefore, The likelihood that a value in `text` is missing depends on the unobserved strength of customers' opinions. 

## Missingness Dependency

Next, I tested whether the missingness of `text` depends on the missingness of `is_tourist` or `num_categories`. I took a subset of the dataframe that only includes businesses that have at least one review. 


> Missingness of Text and Tourist Area

**Null Hypothesis:** The missingness of `text` does not depend on whether the business is in a tourist area.

**Alternate Hypothesis:** The missingness of `text` does depend on whether the business is in a tourist area.

**Test Statistic:** Total variation distance (TVD) between the distribution of `is_tourist` for businesses with missing text and for businesses without missing text.

**Significance Level:** 0.05

I ran a permutation test by shuffling the missingness of `text` 1000 times. The **observed statistic** was **[obs1]** and the **p-value** was **[p1]**. Since the p-value is less than 0.05, I reject the null hypothesis. The missingness of `text` appears to depend on whether the business is in a tourist area.

<iframe src="assets/empirical_tvd_tourist.html" width="800" height="600" frameborder="0"></iframe>



> Missingness of Text and Number of Categories

**Null Hypothesis:** The missingness of `text` does not depend on the number of categories of the business.

**Alternate Hypothesis:** The missingness of `text` does depend on the number of categories of the business.

**Test Statistic:** Absolute difference in mean `n_categories` between businesses with missing text and businesses without.

**Significance Level:** 0.05

<iframe src="assets/empirical_tvd_categories.html" width="800" height="600" frameborder="0"></iframe>

I again shuffled the missingness of `text` 1000 times. The **observed statistic** was **[obs2]** and the **p-value** was **[p2]**. Since the p-value is less than 0.05, I reject the null hypothesis. The missingness of `text` does appear to depend on the number of categories.

After running a permutation test using every column, I found that the missingness of `text` depends on every column. This result is consistent with text being driven by review activity rather than one feature. 

# Hypothesis Testing

I wanted to examine whether businesses in tourist areas are rated differently from businesses elsewhere in Hawaii. I ran a **permutation test** because I don't have information about any population, and I want to see whether the two groups' ratings look like they come from the same distribution.

**Null Hypothesis:** The average ratings of tourist and non-tourist businesses come from the same distribution.

**Alternative Hypothesis:** The average ratings of tourist and non-tourist businesses differ.

**Test Statistic:** The absolute difference in mean `avg_rating` between tourist and non-tourist businesses. I used the absolute difference because our alternative hypothesis is two-sided.

**Significance Level:** 0.05

The **observed statistic** was **[obs4]**. I shuffled the `is_tourist` labels 1000 times to simulate the test statistic under the null hypothesis, and got a **p-value** of **[p4]**.

<iframe src="assets/empirical_diff_rating.html" width="800" height="600" frameborder="0"></iframe>

#### Conclusion of Permutation Test

Since the p-value ([p4]) is less than 0.05, I reject the null hypothesis. Businesses in tourist areas are rated differently from those elsewhere. This does not show that being in a tourist area causes the difference, since other factors, such as business type, could explain it.


# Framing a Prediction Problem

## Problem Identification

# Baseline Model

# Final Model

# Fairness Analysis 






