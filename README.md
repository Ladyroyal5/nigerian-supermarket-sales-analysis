# Nigerian Supermarket Sales & Customer Analysis

## Project Overview

This project analyses supermarket transaction data from three Nigerian cities: Lagos, Abuja and Port Harcourt, covering January to March 2019.

Using Python, Pandas and Power BI, the project explores sales performance, product-line performance, customer purchasing behaviour, payment preferences and customer satisfaction.

The goal is to transform raw transaction data into meaningful insights that can support evidence-based business decisions.

## Business Questions

The analysis addresses 12 business questions covering:

### Core Business Analysis
1. Which city generates the highest total sales?
2. Which product line generates the highest total sales?
3. Which product line sells the highest quantity of items?
4. Which customer type contributes more to total sales?
5. Do male and female customers contribute differently to total sales?
6. Which payment method is most commonly used?
7. How do sales change across January, February and March?
8. Which product lines generate the highest gross income?
9. Which city has the highest average customer rating?

### Standout Business Analysis
10. Does higher customer spending correspond to higher customer satisfaction?
11. Which product lines generate high sales but receive relatively lower customer ratings?
12. Are there product lines that have both strong sales and high customer satisfaction?

## Tools & Technologies

- **Python:** Data cleaning and preparation.
- **Pandas:** Data manipulation and processing.
- **Jupyter Notebook:** Data exploration and preparation.
- **Power BI:** Interactive dashboard development and visualisation.

## Dataset

- **Source:** GitHub
- **Records:** 1,000 transactions
- **Period:** January–March 2019
- **Locations:** Lagos, Abuja and Port Harcourt
- **Columns:** 17 relevant fields after cleaning.

The dataset contains transaction details, customer demographics, product lines, sales values, payment methods, gross income and customer ratings.

## Data Cleaning & Preparation

Data preparation was performed using Python and Pandas.

The following steps were completed:

- Loaded the original CSV dataset.
- Removed the unnecessary `Unnamed: 0` column.
- Converted the Date column to datetime format.
- Checked for duplicate records; none were found.
- Checked for missing values; none were found.
- Reviewed the dataset for unusual or inconsistent values.
- Exported the cleaned dataset for Power BI analysis.

## Key Findings

1. **City Performance:** Port Harcourt recorded the highest total sales at approximately ₦39.80 million.
2. **Product-Line Revenue:** Food and beverages generated the highest sales at approximately ₦20.21 million.
3. **Quantity Sold:** Electronic accessories recorded the highest quantity sold, with 971 units.
4. **Customer Type:** Members contributed approximately ₦59.12 million in sales, slightly more than Normal customers.
5. **Gender:** Female customers contributed approximately ₦60.44 million, compared with ₦55.83 million from male customers.
6. **Payment Preferences:** Epay was the most frequently used payment method, with 345 transactions.
7. **Monthly Performance:** January recorded the highest sales, followed by a decline in February and a recovery in March.
8. **Gross Income:** Food and beverages generated the highest gross income at ₦962,483.04.
9. **Customer Ratings by City:** Port Harcourt recorded the highest average rating of 7.07.
10. **Spending and Satisfaction:** The correlation between transaction value and customer rating was approximately -0.0364, indicating a negligible linear relationship.
11. **Sales and Ratings:** Home and lifestyle recorded the lowest average product-line rating (6.84), despite generating approximately ₦19.39 million in sales.
12. **Strong Combined Performance:** Food and beverages recorded both the highest sales and the highest average product-line rating (7.11).

## Power BI Dashboard

The interactive dashboard contains two pages:

- **Sales Overview:** KPIs, sales by city, sales by product line, monthly sales trends and sales by customer type.
- **Customer Insights:** Payment methods, sales by gender, average customer ratings, sales versus customer ratings and quantity sold by product line.

The dashboard includes interactive slicers for exploring the data by city, product line, customer type, gender and payment method.

## Business Recommendations

The analysis highlights opportunities to:

- Investigate the factors contributing to Food and beverages' strong performance.
- Improve customer experience in Home and lifestyle.
- Examine differences in sales and customer ratings across locations.
- Evaluate the effectiveness of the customer membership programme.
- Investigate monthly sales fluctuations.
- Maintain flexible payment options.
- Monitor customer satisfaction independently of revenue.

## Conclusion

This project demonstrates how data cleaning, exploratory analysis and interactive visualisation can transform raw supermarket transaction data into meaningful business insights.

By combining Python and Power BI, the analysis provides a structured view of sales performance, customer behaviour and satisfaction, supporting more informed business decision-making.
