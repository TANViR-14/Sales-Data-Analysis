<<<<<<< HEAD
# Sales-Data-Analysis
Sales Data Analysis using Python. Includes data cleaning, descriptive analytics, hypothesis testing, and predictive modeling with Linear Regression to forecast sales for 2022–2023. Visual insights reveal top products, divisions, and trends to improve sales performance across regions.
=======
# Sales Data Analysis Case Study (Using Linear Regression)

## Project Overview
This project involves a comprehensive analysis of sales data across multiple divisions, focusing on customer behavior, item performance, store characteristics, and regional sales trends. The goal is to identify key factors influencing sales and provide data-driven recommendations for improving overall sales performance.

## Dataset
The dataset includes information on:
- Customers
- Items
- Stores
- Sales volume
- Prices
- Divisional performance

## Analysis Performed

### Descriptive Analytics
- **Data Integration**: Merged multiple data sources to establish relationships.
- **Data Cleaning**: Handled missing values and standardized data types.
- **Data Grouping**: Aggregated data for meaningful insights.

#### Key Metrics:
- Mean values: 
  - Quantity Sold: 5.99
  - Unit Price: 16.96
  - Total Price: 101.65
- Standard deviations and skewness were calculated for key numerical columns.
- Correlation analysis revealed:
  - Strong positive correlation between quantity sold and total price (0.722)
  - Moderate positive correlation between unit price and total price (0.607)
  - Weak negative correlation between unit price and quantity sold (-0.0076)

### Exploratory Data Analysis
- **Yearly Trends**: Total sales peaked in 2016, remained stable until 2018, then declined.
- **Regional Performance**: Rangpur division showed the highest total sales, followed by Dhaka.
- **Product Performance**: 
  - 'Food-Chocolate' was the best-selling product across divisions
  - 'Dishware - Cups Hot' was the worst-performing product in Rangpur
- **Store Analysis**:
  - Medium-sized stores were most common
  - China and Bangladesh were the top manufacturing countries

### Hypothesis Testing
- Compared two specific items (item_key: 100181 vs 100177)
- No significant difference found in sales performance between the items
- Store size comparisons showed no significant differences in sales performance
- Yearly comparisons revealed some significant differences, particularly between 2021 and earlier years

### Predictive Analytics
- Built a linear regression model to predict total prices for 2022 and 2023
- Model performance metrics:
  - Training R²: 0.0025
  - Test R²: -0.0015
- Predictions for assigned items:
  - 2022: 103.426
  - 2023: 103.440

## Tools and Technologies
- Python
- Pandas for data manipulation
- Seaborn and Matplotlib for visualization
- Scikit-learn for predictive modeling
- Statistical tests (t-tests, ANOVA, post-hoc analyses)

## Key Findings
1. Regional variations significantly impact sales performance
2. Product type strongly influences sales volume
3. Store size doesn't significantly affect sales performance
4. The predictive model shows limited effectiveness with current data

## Recommendations
1. Increase training data size to improve predictive model accuracy
2. Focus on high-performing products like 'Food-Chocolate'
3. Develop regional-specific sales strategies
4. Investigate reasons for sales decline post-2018

## Author
Muhammad Tanvir Rahman  
>>>>>>> 7d60632 (Initial commit: add notebook, data, README)
