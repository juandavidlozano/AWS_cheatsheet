# SQL Interview Cheat Sheet - Quick Reference

## 📌 Common Table Expressions (CTEs)

### Basic CTE
```sql
-- Simple CTE to filter and reuse
WITH active_customers AS (
    SELECT customer_id, name, email
    FROM customers
    WHERE status = 'active'
)
SELECT * FROM active_customers
WHERE email LIKE '%@gmail.com';
```

### Multiple CTEs
```sql
-- Chain multiple CTEs
WITH 
sales_2024 AS (
    SELECT customer_id, SUM(amount) AS total_sales
    FROM orders
    WHERE YEAR(order_date) = 2024
    GROUP BY customer_id
),
top_customers AS (
    SELECT customer_id, total_sales
    FROM sales_2024
    WHERE total_sales > 10000
)
SELECT c.name, tc.total_sales
FROM top_customers tc
JOIN customers c ON tc.customer_id = c.customer_id;
```

### Recursive CTE
```sql
-- Employee hierarchy (manager-employee chain)
WITH RECURSIVE employee_hierarchy AS (
    -- Anchor: Top-level managers
    SELECT employee_id, name, manager_id, 1 AS level
    FROM employees
    WHERE manager_id IS NULL
    
    UNION ALL
    
    -- Recursive: Get subordinates
    SELECT e.employee_id, e.name, e.manager_id, eh.level + 1
    FROM employees e
    JOIN employee_hierarchy eh ON e.manager_id = eh.employee_id
)
SELECT * FROM employee_hierarchy
ORDER BY level, name;
```

---

## 🔥 Common Interview Query Patterns

### 1. Top N per Group
```sql
-- Top 3 highest paid employees per department
WITH ranked_employees AS (
    SELECT 
        department_id,
        employee_name,
        salary,
        ROW_NUMBER() OVER (PARTITION BY department_id ORDER BY salary DESC) AS rn
    FROM employees
)
SELECT department_id, employee_name, salary
FROM ranked_employees
WHERE rn <= 3;
```

### 2. Running Totals / Cumulative Sum
```sql
-- Daily sales with running total
SELECT 
    order_date,
    daily_sales,
    SUM(daily_sales) OVER (ORDER BY order_date) AS cumulative_sales
FROM (
    SELECT order_date, SUM(amount) AS daily_sales
    FROM orders
    GROUP BY order_date
) daily;
```

### 3. Year-over-Year Growth
```sql
-- Compare sales to previous year
WITH yearly_sales AS (
    SELECT 
        YEAR(order_date) AS year,
        SUM(amount) AS total_sales
    FROM orders
    GROUP BY YEAR(order_date)
)
SELECT 
    year,
    total_sales,
    LAG(total_sales) OVER (ORDER BY year) AS prev_year_sales,
    ROUND(100.0 * (total_sales - LAG(total_sales) OVER (ORDER BY year)) 
          / LAG(total_sales) OVER (ORDER BY year), 2) AS growth_pct
FROM yearly_sales;
```

### 4. Find Duplicates
```sql
-- Find duplicate emails
SELECT email, COUNT(*) AS duplicate_count
FROM customers
GROUP BY email
HAVING COUNT(*) > 1;

-- Get full records of duplicates
WITH duplicates AS (
    SELECT email
    FROM customers
    GROUP BY email
    HAVING COUNT(*) > 1
)
SELECT c.*
FROM customers c
JOIN duplicates d ON c.email = d.email
ORDER BY c.email;
```

### 5. Gap Analysis / Missing Values
```sql
-- Find missing dates in a sequence
WITH RECURSIVE date_range AS (
    SELECT DATE('2024-01-01') AS date
    UNION ALL
    SELECT DATE(date, '+1 day')
    FROM date_range
    WHERE date < '2024-12-31'
)
SELECT dr.date
FROM date_range dr
LEFT JOIN orders o ON dr.date = o.order_date
WHERE o.order_date IS NULL;
```

### 6. Moving Average
```sql
-- 7-day moving average of sales
SELECT 
    order_date,
    amount,
    AVG(amount) OVER (
        ORDER BY order_date 
        ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
    ) AS moving_avg_7day
FROM daily_sales
ORDER BY order_date;
```

### 7. Pivot Data
```sql
-- Sales by product and quarter
SELECT 
    product_name,
    SUM(CASE WHEN quarter = 'Q1' THEN sales ELSE 0 END) AS Q1_sales,
    SUM(CASE WHEN quarter = 'Q2' THEN sales ELSE 0 END) AS Q2_sales,
    SUM(CASE WHEN quarter = 'Q3' THEN sales ELSE 0 END) AS Q3_sales,
    SUM(CASE WHEN quarter = 'Q4' THEN sales ELSE 0 END) AS Q4_sales
FROM (
    SELECT 
        product_name,
        'Q' || CEIL(MONTH(order_date) / 3.0) AS quarter,
        SUM(amount) AS sales
    FROM orders
    GROUP BY product_name, quarter
) quarterly
GROUP BY product_name;
```

### 8. Self-Join (Find Pairs)
```sql
-- Find employees in same department
SELECT 
    e1.name AS employee1,
    e2.name AS employee2,
    e1.department
FROM employees e1
JOIN employees e2 
    ON e1.department = e2.department 
    AND e1.employee_id < e2.employee_id  -- Avoid duplicates
ORDER BY e1.department, e1.name;
```

### 9. Conditional Aggregation
```sql
-- Count orders by status per customer
SELECT 
    customer_id,
    COUNT(*) AS total_orders,
    SUM(CASE WHEN status = 'completed' THEN 1 ELSE 0 END) AS completed,
    SUM(CASE WHEN status = 'pending' THEN 1 ELSE 0 END) AS pending,
    SUM(CASE WHEN status = 'cancelled' THEN 1 ELSE 0 END) AS cancelled
FROM orders
GROUP BY customer_id;
```

### 10. First/Last Record per Group
```sql
-- Most recent order per customer
WITH ranked_orders AS (
    SELECT 
        customer_id,
        order_id,
        order_date,
        amount,
        ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY order_date DESC) AS rn
    FROM orders
)
SELECT customer_id, order_id, order_date, amount
FROM ranked_orders
WHERE rn = 1;
```

---

## 🎯 Window Functions Quick Reference

### Ranking Functions
```sql
SELECT 
    product_name,
    sales,
    ROW_NUMBER() OVER (ORDER BY sales DESC) AS row_num,    -- Unique rank
    RANK() OVER (ORDER BY sales DESC) AS rank,             -- Ties get same rank, gaps
    DENSE_RANK() OVER (ORDER BY sales DESC) AS dense_rank  -- Ties get same rank, no gaps
FROM products;
```

### Offset Functions
```sql
SELECT 
    order_date,
    amount,
    LAG(amount, 1) OVER (ORDER BY order_date) AS prev_day,     -- Previous row
    LEAD(amount, 1) OVER (ORDER BY order_date) AS next_day,    -- Next row
    FIRST_VALUE(amount) OVER (ORDER BY order_date) AS first,   -- First in window
    LAST_VALUE(amount) OVER (ORDER BY order_date 
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS last
FROM daily_sales;
```

---

## 🔍 Data Quality Queries

### Check for NULLs
```sql
-- Count NULLs in each column
SELECT 
    SUM(CASE WHEN customer_id IS NULL THEN 1 ELSE 0 END) AS null_customer_id,
    SUM(CASE WHEN email IS NULL THEN 1 ELSE 0 END) AS null_email,
    SUM(CASE WHEN phone IS NULL THEN 1 ELSE 0 END) AS null_phone
FROM customers;
```

### Data Profiling
```sql
-- Quick profile of a numeric column
SELECT 
    COUNT(*) AS total_rows,
    COUNT(DISTINCT customer_id) AS unique_customers,
    MIN(amount) AS min_amount,
    MAX(amount) AS max_amount,
    AVG(amount) AS avg_amount,
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY amount) AS median_amount
FROM orders;
```

### Outlier Detection
```sql
-- Find outliers using IQR method
WITH stats AS (
    SELECT 
        PERCENTILE_CONT(0.25) WITHIN GROUP (ORDER BY amount) AS q1,
        PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY amount) AS q3
    FROM orders
),
bounds AS (
    SELECT 
        q1 - 1.5 * (q3 - q1) AS lower_bound,
        q3 + 1.5 * (q3 - q1) AS upper_bound
    FROM stats
)
SELECT o.*
FROM orders o, bounds b
WHERE o.amount < b.lower_bound OR o.amount > b.upper_bound;
```

---

## 💡 Performance Tips

### Use EXISTS instead of IN (for large subqueries)
```sql
-- Better performance
SELECT c.customer_id, c.name
FROM customers c
WHERE EXISTS (
    SELECT 1 FROM orders o 
    WHERE o.customer_id = c.customer_id
);

-- Slower with large datasets
SELECT c.customer_id, c.name
FROM customers c
WHERE c.customer_id IN (SELECT customer_id FROM orders);
```

### Index-Friendly Queries
```sql
-- Good: Uses index on order_date
SELECT * FROM orders WHERE order_date >= '2024-01-01';

-- Bad: Function on column prevents index use
SELECT * FROM orders WHERE YEAR(order_date) = 2024;
```

### Avoid SELECT *
```sql
-- Good: Only get needed columns
SELECT customer_id, name FROM customers WHERE status = 'active';

-- Bad: Retrieves all columns
SELECT * FROM customers WHERE status = 'active';
```

---

## 🧪 Common Join Patterns

### INNER JOIN
```sql
-- Only matching records from both tables
SELECT o.order_id, c.name, o.amount
FROM orders o
INNER JOIN customers c ON o.customer_id = c.customer_id;
```

### LEFT JOIN (find missing)
```sql
-- Customers with no orders
SELECT c.customer_id, c.name
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

### Cross Join (Cartesian Product)
```sql
-- All combinations of products and stores
SELECT p.product_name, s.store_name
FROM products p
CROSS JOIN stores s;
```

---

## 📊 Aggregation Cheat Sheet

```sql
-- Common aggregations
SELECT 
    department,
    COUNT(*) AS total_employees,
    COUNT(DISTINCT job_title) AS unique_roles,
    AVG(salary) AS avg_salary,
    MIN(salary) AS min_salary,
    MAX(salary) AS max_salary,
    SUM(salary) AS total_payroll,
    STDDEV(salary) AS salary_stddev,
    STRING_AGG(employee_name, ', ') AS employee_list  -- PostgreSQL/Redshift
FROM employees
GROUP BY department
HAVING COUNT(*) > 5  -- Filter after grouping
ORDER BY avg_salary DESC;
```

---

## 🚀 Quick Interview Templates

### "Remove duplicates, keep latest"
```sql
WITH ranked AS (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY email ORDER BY created_at DESC) AS rn
    FROM users
)
SELECT * FROM ranked WHERE rn = 1;
```

### "Find second highest salary"
```sql
SELECT MAX(salary) AS second_highest
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);

-- Or with OFFSET
SELECT DISTINCT salary 
FROM employees 
ORDER BY salary DESC 
LIMIT 1 OFFSET 1;
```

### "Customers who bought product A and B"
```sql
SELECT customer_id
FROM orders
WHERE product_id IN ('A', 'B')
GROUP BY customer_id
HAVING COUNT(DISTINCT product_id) = 2;
```

### "Active users in last 30 days"
```sql
SELECT COUNT(DISTINCT user_id) AS active_users
FROM events
WHERE event_date >= CURRENT_DATE - INTERVAL '30 days';
```

### "Month-over-month change"
```sql
WITH monthly AS (
    SELECT 
        DATE_TRUNC('month', order_date) AS month,
        SUM(amount) AS revenue
    FROM orders
    GROUP BY 1
)
SELECT 
    month,
    revenue,
    revenue - LAG(revenue) OVER (ORDER BY month) AS mom_change,
    ROUND(100.0 * (revenue - LAG(revenue) OVER (ORDER BY month)) 
          / LAG(revenue) OVER (ORDER BY month), 2) AS mom_change_pct
FROM monthly;
```

---

## ✅ Quick Syntax Reminders

### DATE Functions
```sql
-- Current date/time
CURRENT_DATE, CURRENT_TIMESTAMP, NOW()

-- Extract parts
YEAR(date), MONTH(date), DAY(date), EXTRACT(YEAR FROM date)

-- Date arithmetic
DATE_ADD(date, INTERVAL 7 DAY)
DATEDIFF(end_date, start_date)
DATE_TRUNC('month', timestamp)
```

### STRING Functions
```sql
UPPER(text), LOWER(text), TRIM(text)
SUBSTRING(text, start, length)
CONCAT(str1, str2) or str1 || str2
REPLACE(text, 'old', 'new')
SPLIT_PART(text, delimiter, position)  -- Redshift/PostgreSQL
```

### NULL Handling
```sql
COALESCE(col1, col2, 'default')  -- First non-null
NULLIF(col1, col2)                -- NULL if equal
IFNULL(col, 'default')            -- MySQL
NVL(col, 'default')               -- Oracle
```

### CASE Statement
```sql
SELECT 
    CASE 
        WHEN score >= 90 THEN 'A'
        WHEN score >= 80 THEN 'B'
        WHEN score >= 70 THEN 'C'
        ELSE 'F'
    END AS grade
FROM students;
```
