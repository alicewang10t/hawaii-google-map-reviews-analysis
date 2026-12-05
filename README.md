## The Relationship Between Tourism and Google Maps Reviews in Hawaii

# Introduction

When travelling, some people look for the most popular spots for tourists, while others look for spots recommended by locals. Others like to visit a mix of both. Are tourist spots or local spots more liked by tourists? Using two datasets on Google Maps Reviews in Hawaii, I want to analyze whether tourist spots are rated higher than local spots. Higher reviews are not a sign of higher quality- instead, it might mean that tourist spots (restaurants, cafes, etc.) are more catered to tourists. It could also mean that tourists are less picky, while locals have higher standards. 

The first dataset contains 1,504,347 rows and 8 columns, containing information about each review. 

| Column | Description |
| ------ | ----------- |
| `user_id` | ID of the reviewer |
| `name` | name of the reviewer |
| `time` | time of the review (unix time) |
| `rating` | rating of the business |
| `text` | text of the review |
| `gmap_id` | ID of the business |

The second dataset contains 21,507 rows and 16 columns, containing information about each business. 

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