# 🗄️ SQL Practice: Window Functions to Business Analysis

SQL scripts I wrote while learning to answer real business questions with data. The main project is an e-commerce sales analysis in PostgreSQL.

[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![SQL](https://img.shields.io/badge/SQL-Analysis-informational?style=flat-square)](#)

## What is inside

| Folder / file | What it covers |
|---|---|
| [`ecommerce-sales-analysis/`](ecommerce-sales-analysis) | 7 numbered SQL scripts (schema, analysis, data operations, CASE, NULL and COALESCE, string functions, joins) plus written business insights |
| `day01_window_functions.sql` | Window functions practice (ranking and running totals) |

## Project: E-commerce Sales Analysis

- **Data:** 3 tables (customers, products, orders)
- **Questions answered:** revenue and average order value, payment method performance, repeat customers, high-value orders, cancelled and returned order rates
- **Concepts used:** JOINs, GROUP BY and HAVING, subqueries, CASE WHEN, COALESCE, string functions, window functions
- **Insights:** see [`business_insights.md`](ecommerce-sales-analysis/insights/business_insights.md) and [`business_questions.md`](ecommerce-sales-analysis/insights/business_questions.md)

## How to run

1. Create a PostgreSQL database and open pgAdmin 4.
2. Run `ecommerce-sales-analysis/sql/01_schema.sql`, then the scripts in numbered order.

## Author

Gaurav Nikam | [LinkedIn](https://www.linkedin.com/in/gaurav-nikam-ds) | [Portfolio](https://gauravnikam.vercel.app)
