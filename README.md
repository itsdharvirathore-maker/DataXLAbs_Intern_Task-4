# DataXLAbs_Intern_Task-4
Mysql for data analysis

Task 4: SQL for Data Analysis — Ecommerce Database

A complete MySQL data analysis project built on a custom ecommerce dataset.

Covers all core SQL concepts: filtering, aggregation, joins, subqueries, views, and indexes.


Files

FileDescriptionecommerce_analysis.sqlAll SQL queries — run top to bottomoutput_screenshots/MySQL terminal screenshots of query results


Database Schema

customers ──< orders ──< order_items >── products >── categories

5 tables: customers, categories, products, orders, order_items

Dataset: 10 customers · 12 products · 15 orders · 25 order line items


Concepts Covered

✅ SELECT, WHERE, ORDER BY


Products priced above $100
Customers filtered by country
Orders filtered by year and status


✅ GROUP BY + Aggregate Functions (SUM, AVG, COUNT)


Total revenue per product and per category
Average order value per customer
Monthly revenue trend


✅ JOINs

TypeUsed ForINNER JOINFull order details (customer + product)LEFT JOINAll customers including those with no ordersRIGHT JOINAll products including those never ordered

✅ Subqueries


Products with revenue above average (inline subquery)
Top-spending customer (scalar subquery)
Customers who bought Electronics (EXISTS subquery)


✅ Views

ViewPurposevw_order_summaryPer-order totals with customer infovw_product_performanceUnits sold + revenue per productvw_customer_ltvCustomer lifetime value

✅ Indexes

sqlidx_orders_customer      -- ON orders(customer_id)
idx_orders_date          -- ON orders(order_date)
idx_orders_status        -- ON orders(status)
idx_order_items_order    -- ON order_items(order_id)
idx_order_items_product  -- ON order_items(product_id)
idx_products_category    -- ON products(category_id)

Verified with SHOW INDEX and EXPLAIN.


📊 Key Findings


Top product by revenue: Laptop Pro 15 — $3,600
Top category: Electronics — $5,983 (83% of total)
Top customer: Alice Johnson — $2,685 lifetime spend
Order success rate: 66.7% delivered, 6.7% cancelled
Low-stock alert: 4 products below 100 units




