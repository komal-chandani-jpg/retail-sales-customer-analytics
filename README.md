Retail Sales & Customer Analytics
1. Project Objective
The objective of this project was to clean, analyze and visualize retail transaction data to understand sales performance, customer behavior, product performance, regional performance, sales channels and returns.
The project was completed using Python, Advanced Excel and Power BI.
2. Dataset Overview
•	Original records: 80,000
•	Original columns: 15
•	Data period: 1 January 2023 to 31 December 2025
•	Dataset type: Synthetic retail transaction data
•	Final cleaned records: 79,750
3. Data Cleaning Summary
The dataset was checked for missing values, duplicate records, incorrect values, date range issues and numerical outliers.
•	250 duplicate rows were removed.
•	500 missing discount_pct values were identified and replaced with 0% after checking the distribution of discounts.
•	Blank city values were replaced with Unknown.
•	order_id uniqueness was checked after cleaning.
•	Date range was verified as 2023–2025.
•	Outliers were mainly observed in unit_price.
•	The unit_price outliers were retained because they can represent valid high-priced products.
•	Final dataset contained 0 missing values and 0 duplicate rows.
4. Feature Engineering
The following columns were created for analysis:
•	gross_sales
•	discount_amount
•	net_sales
•	order_year
•	order_month
gross_sales was calculated using quantity and unit price.
discount_amount was calculated using gross sales and discount percentage.
net_sales was calculated after deducting the discount amount from gross sales.
5. Tools Used
•	Python
•	NumPy
•	Pandas
•	Matplotlib
•	Seaborn
•	Advanced Excel
•	Power BI
•	DAX
6. Key Business KPIs
KPI	Value
Total Net Sales	₹167,411,064.97
Total Orders	79,750
Average Order Value	₹2,099.20 approx.
Return Rate	6.50% approx. in Power BI
Total Quantity Sold	~279K
Total Products	12
7. Sales Performance Insights
7.1 Overall Sales Performance
The business generated total net sales of ₹167.41 million from 79,750 orders.
The average order value was approximately ₹2,099.20, showing that the typical transaction generated around ₹2.1K in net sales.
7.2 Monthly Sales Trend
Monthly net sales remained relatively stable throughout the three-year period.
•	Highest monthly net sales: May 2025
•	Lowest monthly net sales: February 2024
•	January net sales: ₹14.36M
•	December net sales: ₹14.49M
Insight: Sales did not show extreme fluctuations across the overall period and remained around a consistent monthly level.
7.3 Sales by Category
Category	Net Sales
Home	₹34.17M
Grocery	₹33.65M
Fashion	₹33.28M
Electronics	₹33.17M
Beauty	₹33.15M
Insight: Home was the highest-performing category with approximately ₹34.17M in net sales.
7.4 Sales by Region
Region	Net Sales
South	₹33.96M
East	₹33.72M
North	₹33.42M
Central	₹33.40M
West	₹32.92M
Insight: South generated the highest regional net sales at approximately ₹33.96M, while West generated the lowest at approximately ₹32.92M.
7.5 Sales by Channel
Channel	Net Sales
Online	₹56.77M
Store	₹55.89M
Marketplace	₹54.74M
Insight: Online was the strongest sales channel with approximately ₹56.77M in net sales.
8. Customer Insights
8.1 Customer Segments
The customer analysis divided customers into:
•	New
•	Returning
•	Loyal
The dashboard compares customer distribution and AOV across these segments.
8.2 Average Order Value by Customer Segment
Customer Segment	AOV
Loyal	₹2,102.57
Returning	₹2,097.92
New	₹2,097.09
Insight: Loyal customers had the highest AOV at approximately ₹2,102.57, but the difference between segments was small.
8.3 Customer Retention Insight
The customer segmentation shows that customer behavior can be monitored through New, Returning and Loyal customer groups.
Insight: Loyal customers should be monitored separately because they show slightly higher average order value than New and Returning customers.
9. Returns Analysis
9.1 Overall Return Rate
The Power BI dashboard shows an overall return rate of approximately 6.50%.
This means that returns represent a noticeable portion of total orders and should be monitored.
9.2 Returns by Category
Category	Returned Orders
Beauty	1,058
Fashion	1,048
Home	1,047
Electronics	1,025
Grocery	1,007
Insight: Beauty had the highest number of returned orders at 1,058, while Grocery had the lowest at 1,007.
9.3 Returns by Channel
Channel	Returned Orders
Online	1,761
Marketplace	1,745
Store	1,679
Insight: Online had the highest number of returned orders at 1,761.
10. Discount Analysis
The average net sales by discount level were:
Discount	Average Net Sales
0%	₹2,330.05
5%	₹2,205.56
10%	₹2,107.74
15%	₹2,029.09
20%	₹1,844.09
25%	₹1,760.76
30%	₹1,630.17
Insight: Average net sales decreased as the discount percentage increased.
Important: This shows an association, not proof that higher discounts caused lower sales.
11. Product Insights
There were 12 unique products in the dataset.
Product-level analysis was performed using:
•	Net Sales by Product
•	Quantity Sold by Product
•	Average Unit Price by Product
•	Top 10 Customer Sales
These visuals help identify high-performing products and important customers.
12. Key Recommendations
Recommendation 1 — Focus on High-Performing Categories
Since Home generated ₹34.17M, the business can maintain strong inventory availability and promotions for high-performing Home products.
Recommendation 2 — Strengthen Online Sales
Online generated the highest channel sales at ₹56.77M.
The business should continue improving the online customer experience and monitor online return behavior because Online also had the highest returned orders at 1,761.
Recommendation 3 — Monitor Beauty Returns
Beauty had the highest returned orders at 1,058.
The business should investigate the reasons for Beauty returns, such as product expectations, product descriptions or product quality issues.
Recommendation 4 — Review High Discount Levels
Average net sales decreased from ₹2,330.05 at 0% discount to ₹1,630.17 at 30% discount.
The business should review high discount levels and use discounts strategically rather than applying large discounts broadly.
Recommendation 5 — Encourage Customer Loyalty
Loyal customers had the highest AOV at ₹2,102.57.
Loyalty programs and targeted offers can be used to encourage customers to continue purchasing.
Recommendation 6 — Monitor Regional Performance
South generated the highest regional sales at ₹33.96M, while West generated ₹32.92M.
Regional performance should be monitored to identify opportunities for improving sales in lower-performing regions.
13. Conclusion
The project successfully transformed the original retail transaction dataset into a cleaned and analyzed dataset and then converted the analysis into Excel and Power BI dashboards.
The analysis identified important patterns in sales, customers, products, channels, regions, discounts and returns.
The final Power BI dashboard provides an interactive view of business performance through four pages:
1.	Executive Overview
2.	Products & Categories
3.	Regions & Sales
4.	Customers & Returns Analysis
The analysis can help management monitor sales performance, understand customer behavior, identify return patterns and make better decisions regarding discounts, products and sales channels.

## Dashboard Preview

### 1. Executive Overview
![Executive Overview](executive-overview.png)

### 2. Products & Categories
![Products & Categories](products-and-categories.png)

### 3. Regions & Channels
![Regions & Channels](regions-and-channels.png)

### 4. Customers & Returns Analysis
![Customers & Returns Analysis](customers-and-returns-analysis.png)

