# Zomato Exploratory Data Analysis (EDA) Project

## Project Overview
This project focuses on Exploratory Data Analysis (EDA) of Zomato restaurant data using Python. The analysis explores restaurant categories, customer ratings, votes, online ordering, table booking facilities, and approximate restaurant costs to identify meaningful patterns and insights.

## Objectives
- Understand and explore the Zomato restaurant dataset.
- Clean and preprocess the dataset.
- Analyze restaurant ratings and customer votes.
- Identify popular restaurants based on customer engagement.
- Examine online ordering and table booking availability.
- Compare restaurant ratings and costs across categories.
- Explore the relationship between ratings and votes.
- Create meaningful data visualizations.

## Tools and Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset Overview
The project uses a Zomato restaurant dataset in CSV format.

**Dataset Details:**
- Total Records: 148
- Total Columns: 7
- Dataset File: `zomato_data.csv`

**Dataset Attributes:**

| Column | Description |
|---|---|
| Restaurant Name | Name of the restaurant |
| Online_Order | Online ordering availability |
| Book_Table | Table booking availability |
| Rate | Customer rating |
| Votes | Number of customer votes |
| Approx_Cost (For Two People) | Approximate cost for two people |
| Listed_In (Type) | Restaurant category |

## Data Cleaning and Preprocessing
The following data preparation steps were performed:

- Imported the required Python libraries.
- Loaded the dataset using Pandas.
- Inspected the dataset structure and attributes.
- Standardized column names.
- Removed the `/5` notation from restaurant ratings.
- Checked for missing values.
- Identified duplicate records.
- Prepared the cleaned dataset for exploratory analysis.

**Data Quality Summary:**
- Missing Values: 0
- Duplicate Records: 0
- Final Dataset: 148 rows and 7 columns.

## Exploratory Data Analysis Questions

The analysis focuses on the following questions:

1. Which restaurant category has the highest number of restaurants?
2. Which category receives the highest total customer votes?
3. Which restaurants are the most popular based on customer votes?
4. Which restaurant category has the highest average rating?
5. What is the overall average restaurant rating?
6. What is the most frequently occurring rating?
7. Is there a relationship between restaurant ratings and customer votes?
8. How many restaurants provide table booking facilities?
9. Does online ordering availability differ across restaurant categories?
10. How do average restaurant costs vary across categories?
11. Do restaurants offering online ordering have higher average ratings?

## Key Findings

- Dining restaurants represent approximately 74.3% of the dataset.
- Dining restaurants received the highest total votes, with 20,363 votes.
- Empire Restaurant received the highest votes (4,884), followed by Meghana Foods (4,401).
- The Other category recorded the highest average rating of approximately 3.91.
- The overall average restaurant rating is approximately 3.63.
- The most frequently occurring rating is 3.8.
- Only 8 restaurants (5.4%) offer table booking facilities.
- Restaurant ratings and customer votes have a moderate positive correlation of approximately 0.49.
- Buffet restaurants have the highest average approximate cost for two people, approximately ₹671.43.
- Restaurants offering online ordering have a higher average rating (3.86) than those without online ordering (3.49).

## Conclusion

The analysis highlights differences in restaurant categories, customer engagement, ratings, service availability, and approximate costs.

Dining restaurants dominate the dataset in terms of restaurant count and total customer votes. The Other category has the highest average rating, while Buffet restaurants have the highest average approximate cost for two people.

The analysis also indicates that table booking is uncommon among the restaurants studied and that restaurants offering online ordering have higher average ratings.

This project demonstrates how Python-based Exploratory Data Analysis can transform raw restaurant data into meaningful insights.

## Author
Sridevi Entha

**Note:** These findings are based only on the 148 restaurant records analyzed in this project and should not be generalized to all Zomato restaurants.
