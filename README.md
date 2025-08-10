-- Task3 & Task4: Data Analyst Internship
-- File: Task3_4_DataAnalyst.sql
-- Author: Abhay (prepare for submission)
-- Contents:
-- 1) Interview question answers (short) at top as SQL comments
-- 2) DDL to create a sample Ecommerce_SQL_Database (MySQL/Postgres compatible)
-- 3) Sample INSERTs (small dataset) to produce screenshots
-- 4) Required SQL queries: SELECT, WHERE, ORDER BY, GROUP BY, JOINs, subqueries, aggregates
-- 5) Views and index creation for optimization
-- 6) Notes on how to run and capture screenshots, and README instructions for GitHub

/* ------------------------------
   Interview Questions (brief answers)
   ------------------------------
1. What is the difference between WHERE and HAVING?
   - WHERE filters rows before grouping; HAVING filters groups after GROUP BY.
   - Example: WHERE price > 100; HAVING COUNT(*) > 5.

2. What are the different types of joins?
   - INNER JOIN: rows that match in both tables.
   - LEFT (LEFT OUTER) JOIN: all rows from left, matched rows from right (NULL if no match).
   - RIGHT (RIGHT OUTER) JOIN: all rows from right, matched rows from left (NULL if no match).
   - FULL OUTER JOIN: rows from either side (not supported natively in MySQL; use UNION of LEFT and RIGHT).
   - CROSS JOIN: Cartesian product.

3. How do you calculate average revenue per user in SQL?
   - AVG revenue per user (ARPU) = total_revenue / COUNT(DISTINCT user_id)
   - Example: SELECT SUM(total)/COUNT(DISTINCT user_id) AS arpu FROM orders;

4. What are subqueries?
   - A query nested inside another query (SELECT, FROM, WHERE). Can be correlated or uncorrelated.

5. How do you optimize a SQL query?
   - Create appropriate indexes (on join keys, where clauses).
   - Avoid SELECT *; only select needed columns.
   - Use LIMIT for large exploratory queries.
   - Use EXPLAIN to analyze query plan.
   - Denormalize or create materialized views for heavy aggregates if needed.

6. What is a view in SQL?
   - A virtual table defined by a stored query. Example: CREATE VIEW monthly_sales AS SELECT ...;
   - Views can simplify complex queries and encapsulate logic.

7. How would you handle null values in SQL?
   - Use COALESCE(column, default) or IFNULL (MySQL) to substitute defaults.
   - Filter with IS NULL / IS NOT NULL.
