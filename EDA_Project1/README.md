# Exploratory Data Analysis (EDA) on Zomato Restaurant Dataset

## Project Overview

This project performs Exploratory Data Analysis (EDA) on the Zomato Restaurant Dataset. The objective is to clean the dataset, explore patterns, visualize relationships between variables, and generate business insights using Python libraries such as Pandas, Matplotlib, and Seaborn.

---

## Objective

The goal of this project is to:

* Understand the structure of the dataset
* Clean and preprocess the data
* Perform univariate and bivariate analysis
* Create visualizations for better understanding
* Extract meaningful business insights
* Summarize findings through data storytelling

---

## Dataset

The dataset contains information about restaurants, including:

* Restaurant Name
* Online Ordering Availability
* Table Booking Availability
* Ratings
* Votes
* Approximate Cost for Two People
* Restaurant Type
* Location Information

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Project Workflow

### 1. Data Loading and Inspection

* Loaded the dataset using Pandas
* Explored data using:

  * `head()`
  * `info()`
  * `describe()`
  * `shape`

### 2. Data Cleaning

* Checked missing values
* Checked duplicate records
* Converted rating column into numerical format
* Prepared data for analysis

### 3. Univariate Analysis

Analyzed individual columns using:

* Histograms
* Bar Charts
* Count Plots

Columns analyzed:

* Online Order
* Book Table
* Restaurant Type
* Votes
* Ratings
* Approximate Cost

### 4. Bivariate Analysis

Compared multiple features using:

* Bar Charts
* Box Plots
* Scatter Plots

Key comparisons:

* Online Order vs Votes
* Online Order vs Rating
* Online Order vs Approx Cost
* Book Table vs Votes
* Book Table vs Rating
* Book Table vs Approx Cost
* Restaurant Type vs Votes
* Restaurant Type vs Rating
* Restaurant Type vs Approx Cost
* Votes vs Rating
* Approx Cost vs Rating
* Approx Cost vs Votes

### 5. Correlation Analysis

Generated a Correlation Heatmap to understand relationships among numerical variables.

---

## Key Insights

1. Restaurants offering online ordering tend to receive more customer votes.
2. Restaurants with table booking facilities generally have higher ratings.
3. Customer votes vary significantly across restaurant types.
4. Highly rated restaurants tend to receive more votes.
5. Higher restaurant costs do not necessarily guarantee higher ratings.

---

## Conclusion

The analysis reveals that customer engagement, restaurant type, and service features such as online ordering and table booking play an important role in restaurant popularity and customer satisfaction. While ratings and votes show a positive relationship, pricing alone is not a strong indicator of customer experience.

---

## Future Improvements

* Perform Location-wise Analysis
* Analyze Customer Reviews using NLP
* Build Interactive Dashboards using Power BI or Tableau
* Create Machine Learning Models for Rating Prediction

---

## Author

Shivanshu Thakur

Data Science & Analytics Enthusiast
