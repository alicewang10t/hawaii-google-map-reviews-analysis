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
1. From the review dataset, I dropped `user_id`, `name`, `pics`, and `resp` because they do not provide useful information for my analysis. 
2. From the meta dataset, I dropped `relative_results`, `url`, and `state`. These columns are IDs and only create noise. I also dropped `name`, `description`, and `MISC` because they do not provide useful information. I dropped `latitude` and `longitude` because I will use `address` to determine the tourist cities. 
In the review dataset: 
3. Convert the `time` column to datetime. 
4. Add a boolean `tourist_text` column that is True if the review contains the words "Vacation", "Hotel", "Trip", "Visiting", "Tourist", or "Honeymoon". This helps to identify popular tourist spots, along with the city that the business is in. 
5. Drop reviews with no text. 
Lastly:
6. Left merge the review and meta datasets on `gmap_id`. 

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
| `latitude` | float64 |
| `longitude` | float64 |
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
| `text_length` | float64 |
| `tourist_text` | bool |

The first few rows of the df are displayed below. 

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>gmap_id</th>
      <th>avg_rating</th>
      <th>num_of_reviews</th>
      <th>price</th>
      <th>...</th>
      <th>has_description</th>
      <th>has_hours</th>
      <th>log_num_reviews</th>
      <th>tourist_text</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0x7c00456eecad3111:0x8217f9600c51f33</td>
      <td>4.4</td>
      <td>18</td>
      <td>None</td>
      <td>...</td>
      <td>False</td>
      <td>True</td>
      <td>2.94</td>
      <td>False</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0x7c00159b5b1b1d25:0x8d2d85d4a758290e</td>
      <td>4.1</td>
      <td>18</td>
      <td>None</td>
      <td>...</td>
      <td>False</td>
      <td>True</td>
      <td>2.94</td>
      <td>False</td>
    </tr>
    <tr>
      <th>2</th>
      <td>0x7954d376a8b12db3:0xa51dd57e1cc14ca9</td>
      <td>5.0</td>
      <td>6</td>
      <td>None</td>
      <td>...</td>
      <td>False</td>
      <td>True</td>
      <td>1.95</td>
      <td>False</td>
    </tr>
    <tr>
      <th>3</th>
      <td>0x7954d370921ff6bd:0x3193ba783e26d032</td>
      <td>4.8</td>
      <td>8</td>
      <td>$</td>
      <td>...</td>
      <td>False</td>
      <td>True</td>
      <td>2.20</td>
      <td>False</td>
    </tr>
    <tr>
      <th>4</th>
      <td>0x7c006df045b01715:0xe945c308688e1a46</td>
      <td>5.0</td>
      <td>1</td>
      <td>None</td>
      <td>...</td>
      <td>False</td>
      <td>True</td>
      <td>0.69</td>
      <td>False</td>
    </tr>
  </tbody>
</table>
<p>5 rows × 13 columns</p>
</div>