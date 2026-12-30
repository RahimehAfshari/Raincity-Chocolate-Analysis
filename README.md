# Raincity Apparel: Retail Sales Analysis

**Note:** Raincity is a fictional brand. All data is synthetic, generated with AI for SQL practice.

## Tables
| Table | One row is | Joins on |
|---|---|---|
| sales | one sale line (2025) | store_id, product_id |
| products | one product and colour | product_id |
| stores | one store or the online channel | store_id |
| returns | one returned sale line (whole line) | sale_id |
| inventory | units received per store and product in 2025 | store_id + product_id |
| targets | monthly revenue target per store | store_id + month |

## Setup (MySQL Workbench)
Open `setup.sql` and run the whole script. It drops and recreates the `raincity` database.

## Questions
1. What were the 10 largest sales? (SELECT, ORDER BY)
2. What are revenue and gross margin by category? (JOIN, GROUP BY)
3. Which stores missed their monthly targets? (JOIN, CTE)
4. What is the sell-through rate by category and store? (CTE)
5. How does the return rate differ between online and stores, and why? (LEFT JOIN)
6. What are the top 3 products in each category? (window functions)
7. How did revenue change month over month? (LAG)
8. Do discounted sales earn less margin, and by how much? (CASE)

## My findings
_To be completed._
