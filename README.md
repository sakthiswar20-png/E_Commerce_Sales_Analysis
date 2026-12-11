# E-Commerce Sales Analysis | SQL & Power BI

An end-to-end data analytics project focused on analyzing e-commerce sales, profitability, customer orders, product categories, and regional performance using SQL and Power BI.

## 1. Dashboard Preview

![E-Commerce Sales Dashboard](Dashboard_Screenshot.png)

## 2. Business Problem & Objective

This project aims to analyze e-commerce sales data and generate meaningful insights into business performance.

The analysis helps business stakeholders understand sales trends, profitability, product performance, and regional contributions.

### Key Business Questions

- What are the overall sales, profit, order volume, and quantity sold?
- Which product categories generate the highest sales?
- Which regions contribute the most profit?
- How do sales change over time?
- Which payment methods are most commonly used?
- What is the cumulative sales performance over time?

## 3. Dataset Overview

The dataset contains 5,000 e-commerce orders with 14 columns.

### Dataset Columns

- Order ID
- Order Date
- Customer Name
- Region
- City
- Category
- Sub-Category
- Product Name
- Quantity
- Unit Price
- Discount
- Sales
- Profit
- Payment Mode

**Dataset Source:** [Add your dataset source and link here.]

## 4. Tools & Technologies

| Tool | Purpose |
|---|---|
| PostgreSQL | Data analysis and business queries |
| Power BI Desktop | Data modeling and visualization |
| Power Query | Data transformation |
| DAX | KPI calculations and measures |

## 5. Project Workflow

1. Imported the dataset into PostgreSQL.
2. Performed SQL-based data analysis.
3. Created queries to answer business questions.
4. Imported the dataset into Power BI.
5. Created fact and dimension tables.
6. Established relationships using a star schema.
7. Created DAX measures for key performance indicators.
8. Developed an interactive Power BI dashboard.

## 6. SQL Analysis

Used SQL to perform business analysis, including:

- Aggregate functions.
- GROUP BY and HAVING.
- Joins.
- Subqueries and Common Table Expressions (CTEs).
- Window functions.
- Ranking and sorting.
- Category, product, customer, and regional analysis.

### Sample SQL Queries

**1. Which sub-categories and products generate the highest revenue.**

```sql
SELECT sub_category, 
       product_name,
       SUM(sales) AS total_revenue    
FROM ecommerce_orders
GROUP BY sub_category, product_name 
ORDER BY total_revenue DESC; 
```

**2. Who are the top 10 customers based on total purchase value.**

```sql
SELECT customer_name, SUM(sales) AS total_purchase
FROM ecommerce_orders
GROUP BY customer_name
ORDER BY total_purchase DESC
LIMIT 10;
```

**3. Which product generates the highest revenue within each category.**

```sql
WITH product_details AS (
			SELECT category, 
			       product_name, 
                        sum(sales) AS total_revenue,
                        ROW_NUMBER() OVER(PARTITION BY category ORDER BY SUM(sales) DESC) AS rn
			FROM ecommerce_orders
			GROUP BY category, product_name
)			
SELECT category,
       product_name,
	   total_revenue
FROM product_details
WHERE rn = 1
ORDER BY total_revenue DESC;
```

**Complete SQL Analysis:** [View SQL Analysis](SQL_Ecommerce_Sales_Analysis.sql)

## 7. Power BI Dashboard

Developed a single-page interactive dashboard named **Sales Overview**.

### Key Performance Indicators

- Total Sales: ₹53,36,66,024
- Total Profit: ₹7,97,08,735
- Total Orders: 5,000
- Total Quantity: 15,000

### Dashboard Visualizations

- Top 7 Categories by Sales
- Profit by Region
- Sales Performance Trend
- Order Distribution by Payment Method
- Cumulative Sales

### Interactive Filters

- Category
- Year
- Region

## 8. Key Insights

The analysis focuses on the following business insights:

- Identifying the categories contributing the most to total sales.
- Understanding profit contribution across different regions.
- Analyzing sales performance across different time periods.
- Understanding order distribution by payment method.
- Evaluating cumulative sales performance over time.

*Add specific findings and supporting figures from your completed SQL analysis and dashboard.*

## 9. Business Recommendations

Based on the analysis, businesses can consider the following actions:

- Focus on product categories that generate strong sales and profitability.
- Review regional performance to identify opportunities for improving profitability.
- Monitor sales trends to support better business planning.
- Use payment method preferences to improve the customer checkout experience.
- Evaluate product performance to identify opportunities for sales growth.

## 10. Repository Structure

```text
E_Commerce_Sales_Analysis/
│
├── Dashboard_Screenshot.png
│
├── E-Commerce_Sales_Dashboard.pbix
│
├── E-commerce_Sales_dataset.csv
│
├── SQL_Ecommerce_Sales_Analysis.sql
│
└── README.md
```

## 11. Key Learning Outcomes

- Writing SQL queries for business analysis.
- Data modeling using fact and dimension tables.
- Building relationships using a star schema.
- Creating DAX measures in Power BI.
- Developing interactive dashboards.
- Translating business questions into data-driven analysis.

## 12. Conclusion

This project demonstrates an end-to-end data analytics workflow, from SQL-based business analysis to data modeling and interactive dashboard development.

It helped develop practical skills in analyzing business data and presenting insights through data visualization.

## 13. Author

**Sakthiswar M**

[LinkedIn](https://www.linkedin.com/in/msiswar20/) | [Email](mailto:sakthiswar20@gmail.com) | [Portfolio](https://github.com/sakthiswar20-png)
