# Customer Shopping Behaviour Analysis

## Project Overview

This project explores customer shopping behaviour using a retail dataset containing 3,900 customer records and 18 columns. The objective is to understand purchasing patterns and examine how customer demographics, product categories, discounts, subscriptions, and shipping preferences relate to spending.

The project follows an end-to-end data analysis workflow using Python, SQL, and Power BI.

## Tools & Technologies

- **Python:** Data exploration, cleaning, and feature engineering using Pandas.
- **PostgreSQL:** Querying the cleaned data and performing business-oriented analysis.
- **Power BI:** Building an interactive dashboard to present key metrics and purchasing patterns.

## Project Workflow

### 1. Data Cleaning and Preparation — Python

- Loaded and explored the dataset to understand its structure and identify data quality issues.
- Handled missing values in the review rating column using category-wise median imputation.
- Standardized column names for consistency.
- Created additional features, including age groups and purchase frequency in days.
- Prepared the cleaned dataset for further analysis.

### 2. Data Analysis — SQL

Used SQL queries to investigate different aspects of customer shopping behaviour, including:
- top items by avg rating:
["Gloves"-3.86,
"Sandals"-3.84,
"Boots"-3.82,
"Hat"-3.80]
- Revenue distribution across gender and subscription status:
[75191-"Female",
157890-"Male"]
- Product ratings and purchasing patterns.
- Average purchase amount across shipping types and seasons.
- Discount usage and customer segmentation.
- Top-performing products across categories and seasons.
- Purchasing behaviour across age groups and locations.

The analysis uses aggregations, conditional expressions, subqueries, and window functions.

### 3. Dashboard Development — Power BI

Created an interactive dashboard to present the main findings in a visual format.

The dashboard includes:

- Key metrics such as total customers, total revenue, average purchase amount, and average review rating.
- Customer distribution by subscription status.
- Revenue comparisons across gender, product categories, products, and age groups.
- Interactive filters for exploring different customer and purchasing segments.

## Repository Structure

```text
Customer-shopping-behaviour-analysis/
│
├── customer_shopping_behavior.csv
├── customer_shopping_behaviour.ipynb
├── queries.sql
├── customer_behaviour.pbix
└── README.md
```

## How to Use

1. Clone the repository:

   ```bash
   git clone https://github.com/AbhiCoderAnalyst/Customer-shopping-behaviour-analysis.git
   ```

2. Open `customer_shopping_behaviour.ipynb` in Jupyter Notebook and run the cells to explore and prepare the data.

3. Configure your local PostgreSQL connection and load the prepared data into your database.

4. Open `queries.sql` in a PostgreSQL client and execute the queries.

5. Open `customer_behaviour.pbix` in Power BI Desktop to explore the dashboard.
