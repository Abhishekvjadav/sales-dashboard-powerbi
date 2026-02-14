# Sales Performance Dashboard

## Project Overview
Built an interactive sales analytics dashboard analyzing $2.3M in transactions across 4 regions, 
3 categories, and 17 sub-categories to identify revenue trends and profit opportunities.

## Tools Used
- **Power BI**: Interactive dashboard, DAX measures, data visualization
- **Excel**: Data cleaning, pivot tables, profit margin calculations
- **Dataset**: 9,994 sales records (Superstore sample data)

## Key Insights Discovered
- **Technology** category generated 36.4% of total sales ($836K) with highest profit margins
- **West Region** outperformed others with $725K in sales (31.6% of total)
- **Phones** and **Chairs** were top-selling sub-categories ($330K and $327K respectively)
- Overall profit margin: **12.47%** across all transactions

## Dashboard Features
- 4 KPI cards tracking Total Sales, Profit, Orders, and Profit Margin
- Regional performance comparison (bar chart)
- Category breakdown (pie chart)
- Top 10 sub-categories ranking (filtered bar chart)

## DAX Measures Created
- Total Sales = SUM(SampleSuperstore[Sales])
- Total Profit = SUM(SampleSuperstore[Profit])
- Total Orders = DISTINCTCOUNT(SampleSuperstore[Ship Mode])
- Overall Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)
- Avg Order Value = DIVIDE([Total Sales], [Total Orders], 0)

## Connect With Me
- Email: abhishekjadav668@gmail.com
