# Data analysis in 19 days: SQL, Tableau and Python projects

In December 2026 I followed a 19-day plan to learn data analysis. This page collects the projects from it. Each one has its own repository with the code, the results and what the data cannot say.

## Projects

### [Olist e-commerce: orders, delivery and reviews](https://github.com/Khaled-Mohammmed-Hamed/olist-ecommerce-sql)

Five business questions on 99,441 orders from a Brazilian marketplace, answered in PostgreSQL. Late orders average 2.26 stars and on-time orders 4.28.

[Dashboard on Tableau Public](https://public.tableau.com/app/profile/khaled.hamed3036/viz/OlistSalesandDeliveryDashboard_17982064741140/OlistDashboard) · [SQL files](https://github.com/Khaled-Mohammmed-Hamed/olist-ecommerce-sql/tree/main/sql)

[![Olist dashboard with revenue, orders, late delivery rate and delivery days](https://raw.githubusercontent.com/Khaled-Mohammmed-Hamed/olist-ecommerce-sql/main/images/dashboard.png)](https://github.com/Khaled-Mohammmed-Hamed/olist-ecommerce-sql)

### [IT incident analysis](https://github.com/Khaled-Mohammmed-Hamed/it-incident-analysis)

Which support tickets take longest to solve? 24,918 incidents, analysed with pandas. The Critical ones are the slowest, with a median of 3.3 days against 0.9 for Moderate.

[Dashboard on Tableau Public](https://public.tableau.com/app/profile/khaled.hamed3036/viz/ITIncidentDashboardandStory/Incidentdashboard) · [Notebooks](https://github.com/Khaled-Mohammmed-Hamed/it-incident-analysis/tree/main/notebooks) · [One-page memo](https://github.com/Khaled-Mohammmed-Hamed/it-incident-analysis/blob/main/report/memo.md)

[![IT incident dashboard with the median days to solve for each priority](https://raw.githubusercontent.com/Khaled-Mohammmed-Hamed/it-incident-analysis/main/images/dashboard.png)](https://github.com/Khaled-Mohammmed-Hamed/it-incident-analysis)

## What the plan covered

| Tool | Topics |
|---|---|
| Excel | Data cleaning, SUMIFS and COUNTIFS, PivotTables |
| SQL (PostgreSQL) | Filtering, GROUP BY and HAVING, CASE WHEN, joins, CTEs, window functions |
| Tableau | Calculated fields, LOD expressions, parameters, dashboards, Tableau Public |
| Python | pandas: cleaning, merging, grouping and charts |
| Statistics | Confidence intervals, A/B tests, p-values |

---

**Author:** Khaled Hamed ([LinkedIn](https://www.linkedin.com/in/khaled--hamed/))
