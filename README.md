# Customer Shopping Behaviour Analysis

**Course:** CST2101 Business Intelligence Programming, Algonquin College (Fall 2026)
**Author:** Hasan Fayad (individual project)
**Tools:** Python, Jupyter Notebook, Pandas, NumPy, Matplotlib, SciPy, scikit-learn

## Overview
Online stores keep records of what customers buy, how much they spend and when they order, but a large spreadsheet makes it hard to see patterns. In this project I used Python to analyze real online retail transactions, find popular products and sales trends, group customers by their purchasing behaviour, and flag customers who have not ordered for a while.

## Dataset
[Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail) from the UCI Machine Learning Repository: 541,909 transactions from a UK online retailer (December 2010 to December 2011). The dataset is not included in this repository because of its size. Download it and place `Online Retail.xlsx` in the same folder as the notebook.

## What I did
1. **Data cleaning:** removed rows with no customer ID, negative quantities or prices, and duplicates, keeping 392,692 valid records.
2. **Sales analysis:** total revenue, top products, sales by country and monthly sales trend.
3. **Customer behaviour:** spending, purchase frequency and average order value per customer.
4. **RFM analysis:** scored each customer from 1 to 5 on Recency, Frequency and Monetary value and grouped them into three segments.
5. **Inactive customers:** wrote a function that flags customers with no purchase in the last 90 days.
6. **Pearson correlation and K-Means clustering:** compared the rule-based RFM groups with machine learning clusters.

## Key results
- Total revenue was about £8.89 million from 18,532 orders and 4,338 customers.
- The UK generated 82% of revenue, and sales peaked in November.
- Best Customers are 28.7% of customers but generate 76.4% of revenue.
- 1,449 customers (33.4%) had not purchased in over 90 days. They had spent about £1.03 million in the past.
- Frequency and monetary value have a moderate positive correlation (0.55).

## Files
| File | Description |
|---|---|
| `Fayad_Hasan_Notebook.ipynb` | Final notebook with code, charts and explanations |
| `images/` | Chart screenshots |
