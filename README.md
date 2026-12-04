# Amazon Products Performance Dashboard

Do deep discounts actually pay off?

## Overview
An interactive Power BI dashboard analyzing 1,351 Amazon India products across 9 categories, tracking ₹4.47M in discounted sales value, alongside discounts, ratings, and reviews. All prices are in INR (₹).

## Key Insights
- Deep discounts do not buy satisfaction: products discounted over 60% average a 4.05 rating, slightly below products discounted under 30% (4.13), even though they give up most of their original price.
- Electronics contributes 68% of total discounted sales value (₹3.05M of ₹4.47M), led by Home Theater/TV and Mobiles.

## Dashboard Features
- KPI cards for total sales, total profit, and net profit %.
- Category and subcategory analysis.
- Customer feedback breakdown with a satisfaction gauge.
- Dynamic category slicers.

## Dashboard Preview
![Amazon Products Dashboard - page 1](IMAGES/Screenshot%202026-12-01%20025751.png)
![Amazon Products Dashboard - page 2](IMAGES/Screenshot%202026-12-01%20025741.png)

## Data Cleaning & Preparation
- Started from the raw dataset (1,465 rows), where prices and discounts were stored as text with currency and percent symbols (₹1,099, 64%) and rating counts had thousand separators.
- In Excel: converted prices, discount percentages, and rating counts to numeric values; removed long-text columns not needed for the analysis (product name, about product, review content, product link); removed 114 duplicate product listings (1,465 to 1,351 rows); and split the category hierarchy into Category and Subcategory.
- In Power Query: assigned the correct data types, renamed columns, filled missing values in Rating and Rating Count, capitalized review titles, and created derived columns: Discounted Value (Total Price x Discount Percentage), Net Profit (Total Price - Discounted Value), Profit % (Net Profit / Total Price), and Review Type (Positive, Neutral, or Negative based on keywords in the review title).
- Created single-value support tables (Min, Max, and Max Rating) feeding the gauge and KPI visuals.

## Tools & Techniques
- Power BI: report design, ribbon charts, gauge visual.
- DAX: five custom measures for KPIs and ratings.
- Power Query: data cleaning and transformation, including derived columns (Discounted Value, Net Profit, Profit %, Review Type).

## Dataset
1,351 product records: category, subcategory, original price, discount %, rating, rating count, review type, and net profit.

Source: [Amazon Sales Dataset on Kaggle](https://www.kaggle.com/datasets/karkavelrajaj/amazon-sales-dataset)

**Note on naming:** The source dataset contains no cost information, so the dashboard's "Net Profit" and "Profit %" cards do not represent actual profit or profit margin. Net Profit is calculated in Power Query as the original price minus the discount amount, representing the discounted selling price. Profit % represents the discounted selling price as a percentage of the original price.