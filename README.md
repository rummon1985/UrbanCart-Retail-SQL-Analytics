
# UrbanCart Retail Sales & Customer Analytics
### End-to-End Retail Data Analysis Using PostgreSQL

## Project Overview

UrbanCart Retail Analytics is a SQL-based data analytics project designed to examine retail business performance, customer purchasing behavior, product sales, inventory management, and payment trends.

Using PostgreSQL and pgAdmin 4, this project explores 24 business questions through SQL queries, data aggregation, table relationships, and visual reporting.

The objective is to transform transactional retail data into meaningful business insights that support sales optimization, customer engagement, inventory planning, and operational decision-making.

---


## Database Schema & Entity Relationship Diagram (ERD)

The UrbanCart database consists of five interconnected tables that organize customer information, product details, orders, purchased items, and payment records.

The Entity Relationship Diagram illustrates how primary and foreign keys connect these tables, enabling SQL analysis of sales performance, customer purchasing behavior, inventory management, and payment trends.

![UrbanCart Entity Relationship Diagram](UrbanCart-Slides/Urbancart_ER_Diagram.png)


---

## Dataset

The UrbanCart project uses five interconnected retail datasets containing customer information, product details, order transactions, purchased items, and payment records.

The datasets are organized in the repository's Data Folder and are used for SQL-based analysis of sales performance, customer behavior, inventory, and payment trends.

[View UrbanCart Datasets](Data%20Folder/)

---

## SQL Source Code

This project includes 24 SQL analyses covering sales performance, customer behavior, inventory management, payment methods, and operational reporting.

The complete SQL source file demonstrates the use of JOINs, CTEs, aggregation functions, date functions, conditional logic, and self-joins.

[View Complete UrbanCart SQL Queries](UrbanCartSQL.sql)

---



## Tools & Technologies

- **Database:** PostgreSQL
- **Database Management:** pgAdmin 4
- **Programming Language:** SQL
- **Data Processing:** SQL queries and aggregations
- **Data Visualization:** Charts, tables, and presentation slides
- **Documentation:** GitHub Markdown

## SQL Skills Demonstrated

- SELECT, WHERE, GROUP BY, ORDER BY
- INNER JOIN and LEFT JOIN
- COUNT, SUM, AVG, MIN
- DISTINCT and FILTER
- Common Table Expressions (CTEs)
- Subqueries
- CASE WHEN
- NULLIF and COALESCE concepts
- Date functions and EXTRACT
- Type casting
- String concatenation
- Self-joins
- Customer behavior and product affinity analysis

---

# Business Analysis & Visualizations

## Q01 — Total Orders Received

### Objective
Determine the total number of orders received by UrbanCart.

### Analysis
The analysis uses COUNT(DISTINCT order_id) to calculate the total number of unique orders recorded in the database.

### Key Finding
UrbanCart recorded **1,200 orders** in the analyzed dataset.

![Q01 - Total Orders](UrbanCart-Slides/Q01.jpg)

### Business Significance
Provides a fundamental business KPI for evaluating order volume and overall retail activity.

---

## Q02 — Orders and Revenue by City

### Objective
Identify which cities generate the highest number of orders and total revenue.

### Analysis
Customer, order, order-item, and product tables are joined to calculate order volume and revenue by city.

COUNT(DISTINCT order_id) measures order frequency, while SUM(unit_price * quantity) calculates revenue.

![Q02 - Orders and Revenue by City](UrbanCart-Slides/Q02.jpg)

### Business Significance
- Identifies important geographic markets.
- Supports regional sales and marketing strategies.
- Helps prioritize resource allocation based on city-level performance.

---

## Q03 — Percentage of Customers Using Gmail

### Objective
Determine what percentage of UrbanCart customers use Gmail as their email service.

### Analysis
SQL uses COUNT(), FILTER(), and percentage calculations to measure Gmail usage across the customer database.

### Key Finding
**76 out of 100 customers use Gmail**, representing 76% of the customer base.

![Q03 - Gmail Usage](UrbanCart-Slides/Q03.jpg)

### Business Significance
Provides insights into customer email preferences that may support communication and email marketing strategies.

---

## Q04 — Monthly Trend of Total Orders

### Objective
Analyze how total order volume changes over time.

### Analysis
EXTRACT(YEAR) and EXTRACT(MONTH) organize orders into monthly periods.

COUNT(DISTINCT order_id) calculates unique orders for each month.

![Q04 - Monthly Order Trends](UrbanCart-Slides/Q04.jpg)

### Business Significance
- Monitors monthly business activity.
- Identifies increases or decreases in order volume.
- Supports sales forecasting and operational planning.

---

## Q05 — Total Revenue Generated

### Objective
Calculate the total revenue generated from completed orders.

### Analysis
Order items are joined with product information and order status.

Revenue is calculated using:

Total Revenue = SUM(Unit Price × Quantity)

Only completed orders are included.

### Key Finding
UrbanCart generated **1,296,095** in completed-order revenue.

![Q05 - Total Revenue](UrbanCart-Slides/Q05.jpg)

### Business Significance
Establishes an important financial KPI for assessing overall sales performance.

---

## Q06 — Product Category Revenue Contribution

### Objective
Determine which product categories contribute most to total revenue.

### Analysis
Product, order-item, and order data are combined to calculate completed-order revenue across product categories.

The results are used to compare category-level revenue contributions.

![Q06 - Category Revenue](UrbanCart-Slides/Q06.jpg)

### Business Significance
- Identifies important revenue-generating product categories.
- Supports product assortment decisions.
- Helps management focus on high-performing categories.

---

## Q07 — Highest Revenue-Generating Products

### Objective
Identify individual products that generate the highest total revenue.

### Analysis
SQL calculates the total revenue for each product using unit price multiplied by quantity sold.

Products are ranked by revenue in descending order.

![Q07 - Top Revenue Products](UrbanCart-Slides/Q07.jpg)

### Business Significance
- Identifies high-performing products.
- Supports product-level sales planning.
- Helps prioritize inventory and promotional activities.

---

## Q08 — Average Order Value and Basket Size

### Objective
Calculate Average Order Value (AOV) and Average Basket Size.

### Analysis

**Average Order Value**

AOV = Total Revenue / Total Completed Orders

**Average Basket Size**

Average Basket Size = Total Quantity Sold / Total Completed Orders

A Common Table Expression (CTE) is used to calculate the underlying totals.

![Q08 - AOV and Basket Size](UrbanCart-Slides/Q08.jpg)

### Business Significance
- Evaluates customer spending per completed order.
- Measures the average number of units purchased.
- Supports cross-selling and basket-size improvement strategies.

---

## Q09 — Product Stock-Out Risk Analysis

### Objective
Identify products potentially at risk of stock-out based on sales volume and available inventory.

### Analysis
Product inventory is compared with historical sales volume using a stock-to-sales ratio.

Stock-to-Sales Ratio = Available Stock / Total Units Sold

Products are classified into risk categories using SQL CASE WHEN conditions.

### Key Findings
- **Medium Risk:** Power Bank 10000mAh
- **Low Risk:** 40 other products
- **High Risk:** No products identified

![Q09 - Stock-Out Risk Analysis](UrbanCart-Slides/Q09.jpg)

### Business Significance
- Helps identify products that may require inventory replenishment.
- Supports proactive inventory monitoring.
- Reduces the likelihood of product unavailability.

**Note:** The analysis uses historical sales and current stock rather than a time-based demand forecast.

---

## Q10 — Customers Contributing the Highest Revenue

### Objective
Identify customers generating the highest total sales revenue.

### Analysis
Customer, order, order-item, and product tables are joined to calculate completed-order revenue for each customer.

Customers are ranked from highest to lowest revenue contribution.

![Q10 - Top Customers by Revenue](UrbanCart-Slides/Q10.jpg)

### Business Significance
- Identifies high-value customers.
- Supports customer segmentation.
- Helps develop targeted loyalty and retention strategies.

---

## Q11 — Customer Cancellation Rates by City

### Objective
Measure order cancellation rates for individual customers and identify their cities.

### Analysis
SQL uses COUNT(DISTINCT), FILTER(), NULLIF(), and GROUP BY to calculate cancellation percentages.

Cancellation Rate = Cancelled Orders / Total Orders × 100

The report displays each customer's cancellation rate alongside their city.

![Q11 - Customer Cancellation Rates](UrbanCart-Slides/Q11.jpg)

### Business Significance
- Identifies customers with higher cancellation rates.
- Helps investigate potential order fulfillment or service issues.
- Supports customer-level cancellation monitoring.

---

## Q12 — Purchasing Patterns by Gender and Category

### Objective
Examine whether male and female customers demonstrate different purchasing patterns across product categories.

### Analysis
Customer gender, product category, and completed-order data are combined to count unique orders for each gender-category combination.

![Q12 - Gender Purchasing Patterns](UrbanCart-Slides/Q12.jpg)

### Business Significance
- Highlights differences in category purchasing activity.
- Supports customer segmentation.
- Provides insights for targeted marketing and category promotions.

---

## Q13 — Customers Who Ordered in October and December

### Objective
Identify customers who placed orders in both October and December 2025.

### Analysis
Two CTEs generate distinct customer lists for October and December.

An INNER JOIN identifies customers appearing in both periods.

![Q13 - Repeat Customer Analysis](UrbanCart-Slides/Q13.jpg)

### Business Significance
- Identifies customers active in both selected months.
- Supports repeat-customer analysis.
- Provides a starting point for evaluating customer engagement.

---

## Q14 — Customer Churn Analysis

### Objective
Identify customers who ordered in October 2025 but did not place an order in December 2025.

### Analysis
Separate CTEs identify customers active in October and December.

A LEFT JOIN combined with IS NULL identifies October customers without matching December orders.

![Q14 - Customer Churn Analysis](UrbanCart-Slides/Q14.jpg)

### Business Significance
- Identifies potentially inactive customers.
- Supports customer re-engagement campaigns.
- Helps prioritize retention analysis.

**Note:** Absence of an order in December is an inactivity indicator, not definitive proof of customer churn.

---

## Q15 — Most Frequently Used Payment Methods

### Objective
Determine which payment methods are used most frequently.

### Analysis
Payment methods are grouped using GROUP BY, and COUNT() measures their usage frequency.

Results are ranked from most frequently used to least frequently used.

![Q15 - Payment Method Frequency](UrbanCart-Slides/Q15.jpg)

### Business Significance
- Identifies popular payment options.
- Helps prioritize payment infrastructure.
- Supports payment experience improvements.

---

## Q16 — Relationship Between Payment Method and Order Status

### Objective
Examine how order statuses differ across payment methods.

### Analysis
Payment information is joined with order records.

GROUP BY organizes payment-method and order-status combinations, while COUNT(DISTINCT order_id) calculates unique order counts.

![Q16 - Payment Methods and Order Status](UrbanCart-Slides/Q16.jpg)

### Business Significance
- Compares completed, cancelled, and pending orders across payment methods.
- Supports payment-related operational analysis.
- Highlights patterns that may warrant further investigation.

---

## Q17 — Payment Method Preferences by City

### Objective
Identify payment methods frequently used by customers in different cities.

### Analysis
Customer location, order, and payment records are combined using SQL JOIN operations.

GROUP BY calculates payment frequency for each city-payment-method combination.

![Q17 - Payment Preferences by City](UrbanCart-Slides/Q17.jpg)

### Business Significance
- Identifies geographic payment preferences.
- Supports location-specific payment strategies.
- Helps improve customer payment convenience.

---

## Q18 — Higher-Value Orders and Payment Methods

### Objective
Determine whether higher-value orders are associated with specific payment methods.

### Analysis
SQL calculates total revenue, unique orders, and Average Order Value for each payment method.

Average Order Value = Total Order Value / Total Orders

Payment methods are ranked by their calculated AOV.

![Q18 - AOV by Payment Method](UrbanCart-Slides/Q18.jpg)

### Business Significance
- Identifies payment methods associated with higher average order values.
- Supports customer spending analysis.
- Provides insights for payment-related marketing strategies.

---

## Q19 — Average Number of Items per Order by Payment Method

### Objective
Compare the average number of items purchased per order across payment methods.

### Analysis
The total quantity of items is divided by the number of distinct orders for each payment method.

Average Items per Order = SUM(Quantity) / COUNT(DISTINCT Order ID)

SQL type casting ensures that the average is calculated with decimal precision.

![Q19 - Average Items per Order](UrbanCart-Slides/Q19.jpg)

### Business Significance
- Compares purchasing quantities across payment methods.
- Helps understand basket-size differences.
- Supports customer purchasing behavior analysis.

---

## Q20 — Product Price vs. Category Average

### Objective
Compare individual product prices with the average price of products within the same category.

### Analysis
A Common Table Expression calculates average unit prices by product category.

The category averages are then joined with individual products to calculate price differences.

Price Difference = Product Price − Category Average Price

A positive value indicates a product is priced above the category average, while a negative value indicates it is priced below the average.

### Product Price Comparison Report

![Q20 - Product Price Comparison](UrbanCart-Slides/Q20_Report.jpg)

### SQL Query

![Q20 - SQL Query](UrbanCart-Slides/Q20_SQL.jpg)

### Business Significance
- Identifies products priced above or below category averages.
- Supports product pricing reviews.
- Helps management evaluate product positioning and potential pricing opportunities.

---

## Q21 — Frequently Purchased Product Pairs

### Objective
Identify combinations of products that customers frequently purchase together.

### Analysis
A self-join on the order-item table identifies products purchased within the same order.

The condition product_id1 < product_id2 avoids reversed duplicate combinations.

COUNT(DISTINCT order_id) measures how frequently each product pair appears.

![Q21 - Product Affinity Analysis](UrbanCart-Slides/Q21.jpg)

### Business Significance
- Identifies commonly purchased product combinations.
- Supports cross-selling opportunities.
- Helps develop product bundles and promotional offers.

---

## Q22 — Revenue Generated by Product Pairs

### Objective
Identify product pairs associated with the highest combined revenue when purchased together.

### Analysis
A self-join identifies product pairs appearing within the same order.

Revenue is calculated by adding the quantity-adjusted revenue of both products in each pair.

The results are ranked by combined pair revenue.

![Q22 - Product Pair Revenue](UrbanCart-Slides/Q22.jpg)

### Business Significance
- Highlights potentially valuable product combinations.
- Supports product bundling strategies.
- Helps identify cross-selling opportunities.

**Note:** Product revenue may appear in multiple pairs when an order contains more than two products.

---

## Q23 — Daily Orders and Revenue Report

### Objective
Develop a daily operational report containing:

- Order Date
- Total Orders
- Total Items
- Completed Orders
- Cancelled Orders
- Total Revenue

### Analysis
Order, order-item, and product tables are joined to generate daily performance metrics.

SQL aggregation functions calculate order counts, item quantities, and completed-order revenue.

GROUP BY organizes the results by calendar date, while FILTER separates completed and cancelled orders.

### Daily Performance Report

![Q23 - Daily Sales Report](UrbanCart-Slides/Q23_Report.jpg)

### SQL Query

![Q23 - SQL Query](UrbanCart-Slides/Q23_SQL.jpg)

### Business Significance
- Monitors daily sales and order activity.
- Tracks completed and cancelled orders.
- Identifies fluctuations in revenue.
- Supports operational planning and management reporting.

---

## Q24 — Customer Purchasing Behavior Over Time

### Objective
Examine how customer purchasing activity changes over time since their first recorded order.

### Analysis
A Common Table Expression identifies each customer's earliest order date using MIN(order_date).

PostgreSQL AGE() and EXTRACT() functions calculate the elapsed months since the first order.

Purchasing activity is analyzed by month to identify changes in order frequency.

### Customer Purchasing Behavior Chart

![Q24 - Customer Purchasing Behavior](UrbanCart-Slides/Q24_Chart.jpg)

### SQL Query

![Q24 - SQL Query](UrbanCart-Slides/Q24_SQL.jpg)

### Key Findings
- **First Month:** 5.10 orders per active customer.
- **Second Month:** 3.87 orders per active customer.
- **Third Month:** 3.33 orders per active customer.
- **Change:** Approximately 34.7% decrease from the first to the third month.

The results indicate that purchasing frequency among active customers decreased over the observed account-age periods.

### Business Significance
- Identifies changes in repeat-purchase frequency.
- Supports customer engagement analysis.
- Highlights opportunities for loyalty and retention initiatives.
- Provides insights into purchasing behavior following the first order.

**Note:** The analysis uses the first recorded order as a proxy for account creation. It measures orders per active customer, not overall customer retention.

---

# Overall Business Insights

The UrbanCart Retail Analytics project demonstrates how SQL can be used to evaluate several important dimensions of retail operations.

### Sales Performance
Order counts, revenue, Average Order Value, and monthly trends help evaluate commercial performance.

### Customer Analytics
Customer revenue contribution, cancellation patterns, repeat purchases, and purchasing frequency provide insights into customer behavior.

### Product & Inventory Analytics
Product performance, category pricing, product affinity, and stock-out risk analysis support merchandising and inventory decisions.

### Payment Analytics
Payment frequency, geographic preferences, order status, and average purchase values help evaluate payment-related customer behavior.

### Operational Reporting
Daily reporting combines order volume, item quantities, cancellations, and completed-order revenue into a structured management view.

---

# Conclusion

This project demonstrates the practical application of PostgreSQL and SQL to retail business analytics.

Through 24 analytical questions, the project applies database joins, aggregation functions, conditional calculations, CTEs, date functions, and self-joins to investigate sales, customer behavior, product performance, inventory risk, and payment patterns.

The analysis illustrates how structured SQL queries and clear data visualizations can transform transactional data into useful business information.

---

## Project Skills

**SQL | PostgreSQL | Data Analysis | Retail Analytics | Customer Analytics | Sales Analysis | Inventory Analysis | Business Intelligence | Data Visualization**

