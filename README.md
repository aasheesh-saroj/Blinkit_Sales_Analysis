# Blinkit_Sales_Analysis

This is my Power BI project on Blinkit sales. I did this project to understand sales pattern, customer behaviour and outlet performance.

Dataset has around 8523 products from different outlets.

### Dashboard Link
You can check the .pbix file for full interactive dashboard.

![Dashboard](Blinkit_dashboard.png)

### What I did in this project

1.  **Data Cleaning (ETL in Power Query)**
    - Checked for null values and duplicates in the data.
    - Changed data types for Sales, Rating and Weight columns.
    - Removed extra spaces from Item Type and Outlet Location columns.

2.  **EDA**
    - Checked sales by Item Type, Fat Content, Outlet Type.
    - Compared Tier 1, Tier 2 and Tier 3 outlet performance.
    - Checked which items are selling more and which are low rated.

### Key Numbers from Dashboard

- Total Sales: 1.20M
- Average Sales: 141
- Total Items: 8523
- Average Rating: 3.9

### Main Insights

- Low Fat products are selling more than Regular products. Low Fat sales is around 0.77M.
- Fruits and Vegetables and Snack Foods are the top selling categories.
- Supermarket Type 1 outlets are giving highest sales.
- Tier 3 outlets are performing better than Tier 1 and Tier 2 in total sales.
- Outlet Size - Medium size outlets have highest sales.
- Items with high visibility are not always giving high sales, rating also matters.

### Tools Used
- Power BI
- Power Query
- Excel
- DAX (for measures like Total Sales, Avg Sales)

### Files in this Repo
- BlinkIT_Project.pbix - Main Power BI file
- BlinkIT Grocery Data.xlsx - Raw data
- Blinkit_dashboard.png - Dashboard screenshot
