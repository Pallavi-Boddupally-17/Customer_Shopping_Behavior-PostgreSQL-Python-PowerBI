<div align="center">

# Customer Shopping Behavior Analysis

**An end-to-end data analytics project: Python, PostgreSQL, SQL and Power BI**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-F2A33A)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![Pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)

</div>

## Overview

This project analyses the shopping behaviour of **3,900 retail customers** to find out what drives revenue, how discounts and shipping options relate to spend, and whether subscribers and loyal customers are more valuable. The data is cleaned in Python, stored in PostgreSQL, analysed with 10 SQL queries and presented in an interactive Power BI dashboard.

## Dashboard

<p align="center">
  <img src="images/dashboard.png" alt="Power BI Customer Behavior Dashboard" width="900">
</p>

The dashboard is connected to the PostgreSQL `customer` table and includes:

- **3 KPI cards:** number of customers, average purchase amount, average review rating
- **4 slicers:** subscription status, gender, category, shipping type
- **5 charts:** subscription donut, revenue by category, sales by category, revenue by age group, sales by age group

## Key Results

| Metric | Value |
|---|---|
| Customers analysed | 3,900 |
| Total revenue | $233,081 |
| Average purchase | $59.76 |
| Average review rating | 3.75 / 5 |

## Key Insights

- **Clothing drives revenue:** $104,264 (44.7% of total), followed by Accessories ($74,200).
- **Spend per order is even:** men generate 67.7% of revenue but are also 68% of customers (average $59.54 vs $60.25 for women).
- **Subscribers do not spend more:** $59.49 average vs $59.87 for non-subscribers, and they are only 27% of customers.
- **Discounts are common:** 43% of purchases used one, with Hat, Sneakers and Coat above 49%.
- **Express shipping** orders average $2.02 more than Standard orders.
- **Loyalty is strong:** about 80% of customers have more than 10 previous purchases.

## Visual Insights

<table>
  <tr>
    <td><img src="images/revenue_by_category.png" alt="Revenue by category"></td>
    <td><img src="images/revenue_by_gender.png" alt="Revenue by gender"></td>
  </tr>
  <tr>
    <td><img src="images/revenue_by_age_group.png" alt="Revenue by age group"></td>
    <td><img src="images/avg_spend_subscription.png" alt="Average spend by subscription status"></td>
  </tr>
  <tr>
    <td><img src="images/top_discounted_products.png" alt="Top discounted products"></td>
    <td><img src="images/loyalty_segments.png" alt="Customers by loyalty segment"></td>
  </tr>
</table>

## Recommendations

1. Add real benefits to the subscription (such as free Express shipping) and test whether spend rises.
2. Use discounts selectively on products where the discount rate is already high.
3. Grow the female customer base, who spend as much per order as men but are only 32% of customers.

## Workflow

```
CSV (3,900 rows, 18 columns)
   -> Python: cleaning + feature engineering (pandas)
   -> PostgreSQL: table `customer` loaded with SQLAlchemy
   -> SQL: 10 business questions
   -> Power BI: dashboard connected to PostgreSQL
```

### 1. Data preparation (Python)
- Imputed 37 missing `Review Rating` values with the category median
- Renamed columns to snake_case
- Created `age_group` (quartiles: 18-31, 32-44, 45-57, 58-70)
- Created `purchase_frequency_days` from purchase frequency
- Dropped `promo_code_used` (identical to `discount_applied`)

### 2. Database (PostgreSQL)
The cleaned data is loaded into database `CUSTOMER_BEHAVIOR`, table `customer`, using SQLAlchemy and psycopg2.

### 3. SQL analysis
The 10 questions answered in [`sql/CUSTOMER_BEHAVIOR.sql`](sql/CUSTOMER_BEHAVIOR.sql):

1. Revenue by gender
2. Discounted customers who still spent above average
3. Top 5 products by average rating
4. Average spend: Standard vs Express shipping
5. Subscribers vs non-subscribers
6. Top 5 products by discount rate
7. Customer segments: New, Returning, Loyal
8. Top 3 products in each category
9. Do repeat buyers subscribe?
10. Revenue by age group

Techniques: aggregations, subqueries, `CASE`, CTEs and the `ROW_NUMBER()` window function.

### 4. Power BI
In Power BI Desktop: **Get Data > PostgreSQL database**, enter your server and `CUSTOMER_BEHAVIOR`, select the `customer` table. DAX measures: `number of customers`, `Average Purchase Amount`, `Average Review Rating`.

## Repository Structure

```
customer-shopping-behavior-analysis/
|-- README.md
|-- requirements.txt
|-- data/customer_shopping_behavior.csv
|-- notebooks/customer_shopping_behavior.ipynb
|-- sql/CUSTOMER_BEHAVIOR.sql
|-- powerbi/Customer_behavior.pbix
|-- images/                      # dashboard.png + insight charts
|-- docs/
    |-- Customer_Shopping_Behavior_Documentation.docx
    |-- Customer_Shopping_Behavior_Presentation.pptx
```

## How to Run

```bash
git clone https://github.com/boddupallipallavi6-0417/customer-shopping-behavior-analysis.git
cd customer-shopping-behavior-analysis
pip install -r requirements.txt

# Set database credentials (never commit passwords)
export PG_USER=postgres
export PG_PASSWORD=your_password      # Windows: set PG_PASSWORD=your_password
```

1. Create an empty PostgreSQL database named `CUSTOMER_BEHAVIOR`.
2. Run `notebooks/customer_shopping_behavior.ipynb` to clean the data and load the `customer` table.
3. Run the queries in `sql/CUSTOMER_BEHAVIOR.sql`.
4. Open `powerbi/Customer_behavior.pbix`, point the data source to your server and refresh.

## Limitations

- No purchase dates in the data, so trends over time cannot be analysed.
- Findings show association, not causation; recommendations should be validated with A/B tests.

## Documentation

- [Project documentation (Word)](docs/Customer_Shopping_Behavior_Documentation.docx)
- [Presentation (PowerPoint)](docs/Customer_Shopping_Behavior_Presentation.pptx)

## Author

**Pallavi Boddupally**
[LinkedIn](https://linkedin.com/in/pallavi-boddupally) | [GitHub](https://github.com/boddupallipallavi6-0417) | boddupallipallavi6@gmail.com
