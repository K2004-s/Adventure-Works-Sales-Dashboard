# 🚴 Adventure Works – Sales Performance Analytics

<p align="center">
  <img src="https://img.shields.io/badge/PROJECT-ADVENTURE%20WORKS-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/DOMAIN-SALES%20ANALYTICS-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/STATUS-ANALYSIS%20COMPLETED-brightgreen?style=for-the-badge">
</p>

---

## 📌 Project Overview

The **Adventure Works Sales Performance Analytics** project focuses on analyzing business sales data to understand revenue, production costs, profitability, customer behaviour, product performance and regional sales trends.

The project transforms raw transactional data into meaningful business insights using **SQL, Microsoft Excel, Tableau and Power BI**.

The analysis helps businesses:

- Monitor overall sales and revenue performance.
- Evaluate production costs and net profit.
- Identify high-performing products and regions.
- Analyze monthly, quarterly and yearly sales trends.
- Understand customer purchasing behaviour.
- Track important business KPIs.
- Support data-driven business decisions.

---

## 🎯 Project Objectives

1. **Sales Performance Analysis:** Monitor total sales, monthly sales and year-wise revenue.

2. **Profitability Analysis:** Calculate production costs, net profit and profit margin.

3. **Product Analysis:** Identify top-performing products and product lines.

4. **Regional Analysis:** Compare sales and profit across different countries and regions.

5. **Customer Analysis:** Analyze customer counts, order quantities and high-value customers.

6. **Trend Analysis:** Identify seasonal sales patterns and quarterly performance.

---

## 🛠️ Tools & Technologies

| Tools | Purpose |
|---|---|
| SQL | Data querying and KPI calculations |
| Microsoft Excel | Data analysis and reporting |
| Tableau | Interactive sales dashboards |
| Power BI | Planned operational dashboard |

---

## 📊 Key Performance Indicators (KPIs)

| KPI | Value |
|---|---:|
| Total Sales | 29.36M |
| Net Profit | 12.08M |
| Profit Margin | 41.15% |
| Highest Yearly Sales (2013) | 16.35M |
| Highest Quarterly Sales (Q4) | 9.11M |
| Highest Monthly Sales (December) | 3.21M |
| Total Customers | 18,484 |
| Units Sold | 60,398 |

---

## 📈 Dashboard Analysis

### 1. Excel Dashboard

Proposed dashboard layout includes:

- Summary KPI cards.
- Monthly sales trend.
- Product performance table.
- Pivot tables and ad-hoc analysis.
- Exportable CSV reports.

### 2. Tableau Dashboard

The existing Tableau dashboard focuses on:

- Total Sales.
- Production Cost.
- Monthly Sales Trend.
- Quarterly Sales Breakdown.
- Product Performance.
- Interactive filters and drill-through analysis.

### 3. Power BI Dashboard

Planned complementary dashboard features:

- Operational performance monitoring.
- Near-real-time data connections.
- Regional Row-Level Security.
- Pre-built dashboard bookmarks.

---

## 🗄️ SQL Analysis

SQL was used to analyze sales performance and calculate business KPIs.

**Database:** `adventure_works`

### 1. Total Sales

```sql
SELECT ROUND(SUM(SalesAmount) / 1000000, 2) AS Total_Sales
FROM fact_sales;
```

### 2. Production Cost

```sql
SELECT ROUND(SUM(TotalProductCost) / 1000000, 2) AS Production_Cost
FROM fact_sales;
```

### 3. Net Profit

```sql
SELECT ROUND(
    (SUM(SalesAmount) - SUM(TotalProductCost)) / 1000000, 2
) AS Profit
FROM fact_sales;
```

### 4. Profit Margin

```sql
SELECT ROUND(
    (SUM(SalesAmount) - SUM(TotalProductCost))
    / NULLIF(SUM(SalesAmount), 0) * 100, 2
) AS Profit_Margin_Percentage
FROM fact_sales;
```

### 5. Customer Count

```sql
SELECT COUNT(DISTINCT CustomerKey) AS Total_Customers
FROM fact_sales;
```

### 6. Monthly Sales Analysis

```sql
SELECT
    YEAR(Order_Date) AS Sales_Year,
    MONTHNAME(Order_Date) AS Sales_Month,
    ROUND(SUM(SalesAmount) / 1000000, 2) AS Total_Sales
FROM vw_sales_star
GROUP BY
    YEAR(Order_Date),
    MONTH(Order_Date),
    MONTHNAME(Order_Date);
```

### 7. Quarterly Sales Analysis

```sql
SELECT
    YEAR(Order_Date) AS Sales_Year,
    QUARTER(Order_Date) AS Sales_Quarter,
    ROUND(SUM(SalesAmount) / 1000000, 2) AS Total_Sales
FROM vw_sales_star
GROUP BY
    YEAR(Order_Date),
    QUARTER(Order_Date)
ORDER BY
    YEAR(Order_Date),
    QUARTER(Order_Date);
```

### 8. Year-wise Sales Analysis

```sql
SELECT
    YEAR(Order_Date) AS Sales_Year,
    ROUND(SUM(SalesAmount) / 1000000, 2) AS Total_Sales
FROM vw_sales_star
GROUP BY YEAR(Order_Date)
ORDER BY YEAR(Order_Date);
```

---

## 🔍 Key Business Insights

### 1. Revenue Performance

Total sales reached **29.36M**, with a net profit of **12.08M** and a profit margin of **41.15%**.

### 2. Yearly Sales Trends

2013 recorded the highest yearly sales of **16.35M**, contributing more than half of the total revenue.

### 3. Seasonal Sales Trends

- Quarter 4 recorded the highest sales of 9.11M.
- December recorded the highest monthly sales of 3.21M.
- February recorded sales of 1.74M.

### 4. Regional Performance

- Australia: 9.06M
- Southwest: 5.72M
- Northwest: 3.65M

Australia was the highest-performing country.

### 5. Product Performance

- Road Bikes: 14.62M
- Mountain Bikes: 10.25M

Road and Mountain bikes were the major revenue contributors.

### 6. Customer Analysis

- Total Customers: 18,484
- Units Sold: 60,398
- Distinct Orders: Approximately 27.66K

---

## 📚 Key Learnings

- Data cleaning and transformation.
- SQL queries and aggregate functions.
- KPI calculations and profitability analysis.
- Sales trend and seasonal analysis.
- Customer and product performance analysis.
- Data visualization using Tableau.
- Business intelligence and reporting.

---

## 🏁 Conclusion

The Adventure Works Sales Performance Analytics project demonstrates how business data can be transformed into meaningful insights using data analytics tools.

By analyzing sales, production costs, profitability, customer behaviour and regional performance, the project helps identify business growth opportunities and improve decision-making.

**Data-driven insights lead to better business decisions.**

---

<p align="center">
  <b>SQL | Excel | Tableau | Power BI</b>
</p>
