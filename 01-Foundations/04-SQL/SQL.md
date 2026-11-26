# SQL

*Last updated: 27 November 2026 · Simple explanations, editable processes and detailed topic notes.*

**Contents**

- [01 · Start here](#sql-start)
- [02 · Follow one complete process](#sql-worked-process)
- [03 · Work from grain to query](#practice-work-from-grain-to-query)
- [04 · Database Basics](#database-basics)
- [05 · SELECT Queries](#select-queries)
- [06 · WHERE and Filtering](#where-and-filtering)
- [07 · JOINs](#joins)
    - [7.1 · INNER JOIN](#inner-join)
    - [7.2 · LEFT RIGHT JOIN](#left-right-join)
    - [7.3 · FULL OUTER JOIN](#full-outer-join)
    - [7.4 · CROSS JOIN](#cross-join)
- [08 · Aggregations GROUP BY](#aggregations-group-by)
- [09 · Subqueries](#subqueries)
- [10 · Window Functions](#window-functions)
- [11 · CTEs Common Table Expressions](#ctes-common-table-expressions)
- [12 · Data Manipulation](#data-manipulation)
- [13 · Query Optimization](#query-optimization)
- [14 · Find the latest valid status per parcel before counting](#practical-case)
- [15 · Database Query Language](#sql-database-query-language)
- [16 · SAMPLE DATABASE](#sql-sample-database)
- [17 · SELECT BASICS](#sql-select-basics)
- [18 · WHERE CLAUSE (FILTERING)](#sql-where-clause-filtering)
- [19 · AGGREGATIONS](#sql-aggregations)
- [20 · GROUP BY](#sql-group-by)
    - [20.1 · HAVING Clause](#sql-having-clause)
- [21 · ORDER BY & LIMIT](#sql-order-by--limit)
- [22 · CASE STATEMENTS](#sql-case-statements)
- [23 · CTEs (Common Table Expressions)](#sql-ctes-common-table-expressions)
- [24 · DATE FUNCTIONS](#sql-date-functions)
- [25 · STRING FUNCTIONS](#sql-string-functions)
- [26 · SQL INTERVIEW CHECKLIST](#sql-sql-interview-checklist)
    - [26.1 · Core Concepts:](#sql-core-concepts)
    - [26.2 · Practice Questions:](#sql-practice-questions)

<a id="sql-start"></a>
## 01 · Start here

**SQL is a language for querying and changing relational data.** A table stores rows with named columns; keys describe identity and relationships. Start by stating the grain: one row per order, customer or event.

| Concept | Simple meaning | Main trap |
|---|---|---|
| `SELECT` | Choose output expressions | Does not run first in logical query reasoning |
| `WHERE` | Filter individual input rows | Cannot generally filter an aggregate from the same level |
| `GROUP BY` | Form groups for aggregation | Changes the result grain |
| `HAVING` | Filter groups | Different from filtering input rows |
| Join | Match rows across tables | Many-to-many matches can multiply rows |
| Window function | Add a calculation over related rows | Keeps row identities; frame and tie rules matter |
| Transaction | Group changes into a commit/rollback unit | Isolation differs by database and level |

![Logical SQL order separates input filtering, grouping, selection and final ordering](../../images/curriculum/01-Foundations/04-SQL/001-sql-logical-query-order.png)

The optimizer can choose a different physical execution plan while preserving query meaning. SQL dialects differ: date arithmetic, quoting, upserts and some functions need engine-specific syntax.


<a id="sql-worked-process"></a>
## 02 · Follow one complete process

For each city, show every order and its running amount. The example uses SQLite, with the same core window-function idea described in [PostgreSQL](https://www.postgresql.org/docs/current/tutorial-window.html).

```python
import sqlite3
con = sqlite3.connect(":memory:")
con.execute("CREATE TABLE orders(id INTEGER PRIMARY KEY, city TEXT, amount INTEGER)")
con.executemany("INSERT INTO orders VALUES (?, ?, ?)", [(1,"A",100),(2,"A",200),(3,"B",50)])
rows = con.execute("""
 SELECT id, city, amount,
        SUM(amount) OVER (
          PARTITION BY city ORDER BY id
          ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
        ) AS running_amount
 FROM orders ORDER BY city, id
""").fetchall()
assert rows == [(1,"A",100,100),(2,"A",200,300),(3,"B",50,50)]
con.close()
```

![Running totals reset within each city while retaining order rows](../../images/curriculum/01-Foundations/04-SQL/002-sql-window-partitions.png)

| Decision | Meaning |
|---|---|
| `PARTITION BY city` | Start a separate calculation for each city |
| `ORDER BY id` inside the window | Define the accumulation order |
| Explicit `ROWS` frame | Add through the current row; avoid accidental peer/tie behavior |
| Final `ORDER BY` | Define display order; a table has no guaranteed default order |

**NULL means unknown/missing, not an ordinary value.** Use `IS NULL`, not `= NULL`. `COUNT(*)` counts rows; `COUNT(column)` counts non-NULL values. SQL uses three-valued logic, so `NOT IN` with a NULL in its comparison set can surprise you; reason through unknown results or use a suitable `NOT EXISTS` pattern.

An outer join followed by a `WHERE` condition on the nullable right side can remove unmatched rows. Decide whether the condition belongs in `ON` or `WHERE`.

Use parameters for values, not string interpolation. For writes, state keys, constraints, transaction boundaries and retry/idempotency behavior. Indexes can improve suitable access paths but cost storage and write work; inspect plans rather than assuming every index helps.

Reference: [transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html).


<a id="practice-work-from-grain-to-query"></a>
## 03 · Work from grain to query

A query is an accounting statement. Decide what a line item means before counting or joining it.


**Define grain** → **Join safely** → **Aggregate or window**

If a neighbourhood has two properties and five listing events, COUNT(*) on joined events gives five. COUNT(DISTINCT property_id) gives two. Which is right depends on whether the question concerns listings or properties.


| Situation | What to try |
| --- | --- |
| Keep unlisted properties | Use a left join and count a matched ID. |
| Rank each listing within its area | Use a window with a deterministic tie rule. |
| Summarize one row per area | Group by area and clarify the denominator. |


<a id="database-basics"></a>
## 04 · Database Basics

![Start with table grain and keys. orders(order_id, customer_id, amount) contains one row per order, while customers(customer_id, region) describes a customer. A primary key protects identity and foreign keys can protect valid relationships. Declaring a key is different from checking what historical imports actually contain.](../../images/curriculum/01-Foundations/01-Programming/04-SQL/003-database-basics.png)

Start with table grain and keys. `orders(order_id, customer_id, amount)` contains one row per order, while `customers(customer_id, region)` describes a customer. A primary key protects identity and foreign keys can protect valid relationships. Declaring a key is different from checking what historical imports actually contain.


<a id="select-queries"></a>
## 05 · SELECT Queries

![Project only needed columns and compute expressions with readable aliases. Results have no guaranteed order without ORDER BY, and a limit without deterministic ordering can return a different sample after a plan change.](../../images/curriculum/01-Foundations/01-Programming/04-SQL/004-select-queries.png)

Project only needed columns and compute expressions with readable aliases. Results have no guaranteed order without `ORDER BY`, and a limit without deterministic ordering can return a different sample after a plan change.


<a id="where-and-filtering"></a>
## 06 · WHERE and Filtering

![Use WHERE before aggregation, HAVING to filter groups, and IS NULL to test missing values. For timestamps prefer a half-open interval such as created_at >= start AND created_at < next_start so adjacent partitions do not overlap.](../../images/curriculum/01-Foundations/01-Programming/04-SQL/005-where-and-filtering.png)

Use `WHERE` before aggregation, `HAVING` to filter groups, and `IS NULL` to test missing values. For timestamps prefer a half-open interval such as `created_at >= start AND created_at < next_start` so adjacent partitions do not overlap.


<a id="joins"></a>
## 07 · JOINs

![Two records on the left and three on the right produce six matching pairs.](../../images/curriculum/01-Foundations/01-Programming/04-SQL/006-joins.png)

Check cardinality before joining. Two rows on the left matching three rows on the right create six output rows. If revenue unexpectedly triples, compare counts by key before debating aggregation formulas.

**⚠️ MOST IMPORTANT SQL TOPIC FOR INTERVIEWS!**

**💙 What are JOINs?**
JOINs combine rows from two or more tables based on a related column.

```mermaid
graph TD
    A[JOIN Types] --> B[INNER JOIN]
    A --> C[LEFT JOIN]
    A --> D[RIGHT JOIN]
    A --> E[FULL OUTER JOIN]
    A --> F[CROSS JOIN]
    
    B --> G[Only matching rows<br/>from both tables]
    C --> H[All from left<br/>Matching from right]
    D --> I[All from right<br/>Matching from left]
    E --> J[All rows<br/>from both tables]
    F --> K[Cartesian product<br/>Every combination]
    
    style B fill:#c8e6c9
    style C fill:#bbdefb
    style D fill:#fff9c4
    style E fill:#f8bbd0
    style F fill:#ffccbc
```

**INNER JOIN**


**✅ INNER JOIN - Most Common!**
```sql
-- Returns only matching rows from both tables
SELECT 
    e.name,
    e.department,
    e.salary,
    d.location
FROM employees e
INNER JOIN departments d ON e.department = d.dept_name;

-- Result:
+--------+------------+--------+-----------+
| name   | department | salary | location  |
+--------+------------+--------+-----------+
| Raj    | IT         | 50000  | Mumbai    |
| Priya  | HR         | 60000  | Delhi     |
| Amit   | IT         | 55000  | Mumbai    |
| Neha   | Sales      | 52000  | Bangalore |
| Vikram | IT         | 58000  | Mumbai    |
+--------+------------+--------+-----------+
```

**💙 Visual Representation**
```
INNER JOIN

Table A          Table B
  ●●●              ●●●
  ●●●    ───►      ●●●
  ●●●              ●●●
  
  Only the overlapping part (●●)
```

**LEFT JOIN**


**✅ LEFT JOIN - Keep all from left table**
```sql
-- Returns all rows from left table + matching from right
SELECT 
    e.name,
    e.department,
    s.amount
FROM employees e
LEFT JOIN sales s ON e.emp_id = s.emp_id;

-- Result: All employees, even those without sales
+--------+------------+--------+
| name   | department | amount |
+--------+------------+--------+
| Raj    | IT         | NULL   |  -- No sales
| Priya  | HR         | NULL   |  -- No sales
| Amit   | IT         | 2000   |
| Neha   | Sales      | 1000   |
| Neha   | Sales      | 1500   |
| Vikram | IT         | NULL   |  -- No sales
+--------+------------+--------+
```

**💙 Visual Representation**
```
LEFT JOIN

Table A (LEFT)   Table B (RIGHT)
  ●●●              ●●●
  ●●●    ───►      ●●●
  ●●●              ●●●
  
  All of A + matching from B
```

**RIGHT JOIN**


**✅ RIGHT JOIN - Keep all from right table**
```sql
-- Returns all rows from right table + matching from left
SELECT 
    e.name,
    e.department,
    s.amount
FROM employees e
RIGHT JOIN sales s ON e.emp_id = s.emp_id;

-- Result: All sales, even if employee doesn't exist
-- (In our example, all sales have employees)
```

**FULL OUTER JOIN**


**✅ FULL OUTER JOIN - Keep all from both**
```sql
-- Returns all rows from both tables
SELECT 
    e.name,
    e.department,
    s.amount
FROM employees e
FULL OUTER JOIN sales s ON e.emp_id = s.emp_id;

-- Result: All employees + all sales
-- Note: Not supported in MySQL (use UNION of LEFT and RIGHT)
```

**Multiple JOINs**


**✅ Joining Multiple Tables**
```sql
-- Join 3 tables
SELECT 
    e.name,
    e.salary,
    d.location,
    s.amount
FROM employees e
INNER JOIN departments d ON e.department = d.dept_name
LEFT JOIN sales s ON e.emp_id = s.emp_id;
```

**💎 Interview Question: JOINs**

**Q: What's the difference between INNER JOIN and LEFT JOIN?**

**Perfect Answer:**
"INNER JOIN returns only rows that have matching values in BOTH tables. LEFT JOIN returns ALL rows from the left table, plus matching rows from the right table - if there's no match, NULL values are returned for right table columns.

Example:
- Employees table: 5 employees
- Sales table: 3 sales (only from 2 employees)

INNER JOIN: Returns 3 rows (only employees with sales)
LEFT JOIN: Returns 5 rows (all employees, with NULL for those without sales)

Use INNER JOIN when you only want matching records.
Use LEFT JOIN when you want to keep all records from the main table even if there's no match."

---


<a id="inner-join"></a>
### 7.1 · INNER JOIN

![An inner join emits matching pairs and drops unmatched rows. Use it when only matched records answer the question, such as orders with a valid currency conversion. Count excluded rows to detect coverage problems.](../../images/curriculum/01-Foundations/01-Programming/04-SQL/007-inner-join.png)

An inner join emits matching pairs and drops unmatched rows. Use it when only matched records answer the question, such as orders with a valid currency conversion. Count excluded rows to detect coverage problems.


<a id="left-right-join"></a>
### 7.2 · LEFT RIGHT JOIN

![Customer and order rows. A has an open order, B has a closed order, and C has no order. Filter in ON. LEFT JOIN ... ON id matches AND status = 'open' returns A: open, B: NULL, and C: NULL. Filter in WHERE. LEFT JOIN ... ON id matches WHERE status = 'open' preserves only A. NULL does not satisfy the WHERE test.](../../images/curriculum/01-Foundations/01-Programming/04-SQL/008-left-right-join.png)

A left join retains every left row and fills right columns with nulls for misses. A right join preserves the opposite table. Putting a right-side condition in `WHERE` can discard unmatched rows. Put it in `ON` when it should limit matches while preserving the left rows.

Suppose customer A has one open order, B one closed order, and C no orders. LEFT JOIN orders ON IDs match AND status = 'open' keeps A, B, and C with only A matched. A LEFT JOIN on IDs followed by WHERE status = 'open' keeps only A. The first query supports open orders per all customers; the second answers a question just about open orders.


<a id="full-outer-join"></a>
### 7.3 · FULL OUTER JOIN

![A full outer join retains matched and unmatched rows from both inputs. Use it to reconcile two source extracts and classify missing keys on either side. Deduplicate expected unique keys first so fanout cannot make reconciliation counts misleading.](../../images/curriculum/01-Foundations/01-Programming/04-SQL/009-full-outer-join.png)

A full outer join retains matched and unmatched rows from both inputs. Use it to reconcile two source extracts and classify missing keys on either side. Deduplicate expected unique keys first so fanout cannot make reconciliation counts misleading.


<a id="cross-join"></a>
### 7.4 · CROSS JOIN

![A cross join forms all pairs. It is useful for a small calendar-by-region scaffold and dangerous for large inputs. Count both sides and multiply their row counts before executing it intentionally.](../../images/curriculum/01-Foundations/01-Programming/04-SQL/010-cross-join.png)

A cross join forms all pairs. It is useful for a small calendar-by-region scaffold and dangerous for large inputs. Count both sides and multiply their row counts before executing it intentionally.


<a id="aggregations-group-by"></a>
## 08 · Aggregations GROUP BY

![Name the grouping grain and clarify denominators. For example, SELECT customer_id, SUM(amount) AS revenue FROM orders GROUP BY customer_id yields one row per customer with observed orders. Before counting customers, distinguish order count, distinct customer count, and non-null metric count.](../../images/curriculum/01-Foundations/01-Programming/04-SQL/011-aggregations-group-by.png)

Name the grouping grain and clarify denominators. For example, `SELECT customer_id, SUM(amount) AS revenue FROM orders GROUP BY customer_id` yields one row per customer with observed orders. Before counting customers, distinguish order count, distinct customer count, and non-null metric count.


<a id="subqueries"></a>
## 09 · Subqueries

![Use a scalar subquery only when it returns at most one row. An EXISTS filter can ask whether a related row exists without duplicating the parent. Use NOT EXISTS for an anti-match when nulls in a NOT IN list would give surprising results.](../../images/curriculum/01-Foundations/01-Programming/04-SQL/012-subqueries.png)

Use a scalar subquery only when it returns at most one row. An `EXISTS` filter can ask whether a related row exists without duplicating the parent. Use `NOT EXISTS` for an anti-match when nulls in a `NOT IN` list would give surprising results.

**💙 Queries Within Queries**

**✅ Subqueries in WHERE**
```sql
-- Employees earning more than average
SELECT name, salary
FROM employees
WHERE salary > (
    SELECT AVG(salary) 
    FROM employees
);

-- Employees in departments with >1 employee
SELECT name, department
FROM employees
WHERE department IN (
    SELECT department
    FROM employees
    GROUP BY department
    HAVING COUNT(*) > 1
);
```

**✅ Subqueries in FROM (Derived Tables)**
```sql
-- Average of department averages
SELECT AVG(dept_avg) AS overall_avg
FROM (
    SELECT AVG(salary) AS dept_avg
    FROM employees
    GROUP BY department
) AS dept_averages;
```

**✅ Correlated Subqueries**
```sql
-- Employees earning more than their department average
SELECT name, department, salary
FROM employees e1
WHERE salary > (
    SELECT AVG(salary)
    FROM employees e2
    WHERE e2.department = e1.department
);
```

---


<a id="window-functions"></a>
## 10 · Window Functions

![Windows calculate across related rows without changing their row grain. ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY created_at DESC, order_id DESC) ranks recent orders deterministically. Compute the rank in a CTE or subquery, then filter it in the outer query. PostgreSQL window functions](../../images/curriculum/01-Foundations/01-Programming/04-SQL/013-window-functions.png)

<details class="note-animation">

![Animated progression. First order. Amount 10 → running sum 10. The first row stays in the output. Second order. Amount 20 → running sum 30. The previous order remains in the frame. Third order. Amount 15 → running sum 45. GROUP BY would return only one row with 45.](../../images/curriculum/01-Foundations/01-Programming/04-SQL/014-window-functions-animation.gif)


Windows calculate across related rows without changing their row grain. `ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY created_at DESC, order_id DESC)` ranks recent orders deterministically. Compute the rank in a CTE or subquery, then filter it in the outer query. [PostgreSQL window functions](https://www.postgresql.org/docs/current/tutorial-window.html)

For customer A with dated orders worth 10, 20, 15, a running sum is 10, 30, 45. SUM preserves three rows when called OVER (PARTITION BY customer_id ORDER BY order_time, order_id ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW); GROUP BY returns one row with 45. Use a stable tie-breaker so same-time events have a consistent order. A ROWS frame counts ordered rows; other frame types can include peers together.

**Worked process — A SQL window retains rows while expanding the aggregate frame**

![A SQL window retains rows while expanding the aggregate frame. One customer has ordered amounts 10,20,15 with a stable event sequence. Running sums are 10; 10+20=30; 10+20+15=45. Three original rows remain present. GROUP BY customer would instead return one row with total 45. Choose the operation from the required output grain.](../../images/curriculum/01-Foundations/01-Programming/04-SQL/019-window-functions-worked-calculation.png)

One customer has ordered amounts 10,20,15 with a stable event sequence.

Partition by customer and order by event timestamp plus an immutable tie-breaker. A ROWS frame extends from the first row through the current row.

Running sums are 10; 10+20=30; 10+20+15=45. Three original rows remain present.

GROUP BY customer would instead return one row with total 45. Choose the operation from the required output grain.

**When this helps.** Use a window for per-row comparisons, ranks, and cumulative states.

**Check before applying.** Default frame behavior and timestamp ties can change results. Specify the intended frame and tie order.

**⚠️ ADVANCED - But asked in senior interviews!**

**💙 What are Window Functions?**
Perform calculations across rows related to the current row, WITHOUT grouping.

```mermaid
graph TD
    A[Window Functions] --> B[Ranking]
    A --> C[Aggregate]
    A --> D[Analytic]
    
    B --> E[ROW_NUMBER<br/>RANK<br/>DENSE_RANK]
    C --> F[SUM OVER<br/>AVG OVER<br/>COUNT OVER]
    D --> G[LAG<br/>LEAD<br/>FIRST_VALUE]
    
    style B fill:#c8e6c9
    style C fill:#bbdefb
    style D fill:#fff9c4
```

**✅ Ranking Functions**
```sql
-- ROW_NUMBER: Unique sequential number
SELECT 
    name,
    department,
    salary,
    ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num
FROM employees;

-- RANK: Same rank for ties, skips numbers
SELECT 
    name,
    salary,
    RANK() OVER (ORDER BY salary DESC) AS rank
FROM employees;

-- DENSE_RANK: Same rank for ties, no gaps
SELECT 
    name,
    salary,
    DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_rank
FROM employees;

-- Rank within partition
SELECT 
    name,
    department,
    salary,
    ROW_NUMBER() OVER (
        PARTITION BY department 
        ORDER BY salary DESC
    ) AS dept_rank
FROM employees;
-- Ranks employees within each department
```

**✅ Aggregate Window Functions**
```sql
-- Running total
SELECT 
    name,
    salary,
    SUM(salary) OVER (ORDER BY hire_date) AS running_total
FROM employees;

-- Compare to department average
SELECT 
    name,
    department,
    salary,
    AVG(salary) OVER (PARTITION BY department) AS dept_avg,
    salary - AVG(salary) OVER (PARTITION BY department) AS diff_from_avg
FROM employees;
```

**✅ LAG and LEAD**
```sql
-- Compare with previous row
SELECT 
    name,
    salary,
    LAG(salary) OVER (ORDER BY hire_date) AS prev_salary,
    salary - LAG(salary) OVER (ORDER BY hire_date) AS salary_diff
FROM employees;

-- Compare with next row
SELECT 
    name,
    salary,
    LEAD(salary) OVER (ORDER BY hire_date) AS next_salary
FROM employees;
```

---


<a id="ctes-common-table-expressions"></a>
## 11 · CTEs Common Table Expressions

![Use WITH to make a complex query readable as stages such as filtered orders, customer totals, and ranked regions. Name stages by their grain. Query planners differ in how they inline or materialize CTEs, so inspect the plan when runtime matters.](../../images/curriculum/01-Foundations/01-Programming/04-SQL/015-ctes-common-table-expressions.png)

Use `WITH` to make a complex query readable as stages such as filtered orders, customer totals, and ranked regions. Name stages by their grain. Query planners differ in how they inline or materialize CTEs, so inspect the plan when runtime matters.


<a id="data-manipulation"></a>
## 12 · Data Manipulation

![INSERT, UPDATE, and DELETE change stored data. Preview the same predicate with SELECT and use a transaction for related writes. Validate affected counts before committing and make recurring loads safe against retries.](../../images/curriculum/01-Foundations/01-Programming/04-SQL/016-data-manipulation.png)

`INSERT`, `UPDATE`, and `DELETE` change stored data. Preview the same predicate with `SELECT` and use a transaction for related writes. Validate affected counts before committing and make recurring loads safe against retries.


<a id="query-optimization"></a>
## 13 · Query Optimization

![Inspect the execution plan first. Look for large scans, row-estimate errors, broad joins, and sorts or hashes exceeding memory. An index can speed a selective query but costs storage and write maintenance. Verify equivalent results and compare repeated execution under similar conditions.](../../images/curriculum/01-Foundations/01-Programming/04-SQL/017-query-optimization.png)

Inspect the execution plan first. Look for large scans, row-estimate errors, broad joins, and sorts or hashes exceeding memory. An index can speed a selective query but costs storage and write maintenance. Verify equivalent results and compare repeated execution under similar conditions. [PostgreSQL SQL tutorial](https://www.postgresql.org/docs/current/tutorial.html)


<a id="practical-case"></a>
## 14 · Find the latest valid status per parcel before counting

![Situation. A parcel may have several status events with the same timestamp. Define the output grain as one row per parcel and use ROW_NUMBER partitioned by parcel_id with ordering by event_time descending and an immutable event_id tie-breaker. Reason through it. Filter status to the reporting cut-off before ranking. Keep rows with rank 1 and left join them to parcels. Apply a time predicate to the event source or ON clause, since a WHERE predicate on the outer-joined event can remove parcels with no events. Verify. One parcel with three events should contribute one to the denominator. Compare COUNT(*) with COUNT(event_id) on the deduplicated join, and include a fixture with a tie and a parcel with no events.](../../images/curriculum/01-Foundations/01-Programming/04-SQL/018-practical-case.png)

A parcel may have several status events with the same timestamp. Define the output grain as one row per parcel and use ROW_NUMBER partitioned by parcel_id with ordering by event_time descending and an immutable event_id tie-breaker.

Filter status to the reporting cut-off before ranking. Keep rows with rank 1 and left join them to parcels. Apply a time predicate to the event source or ON clause, since a WHERE predicate on the outer-joined event can remove parcels with no events.

One parcel with three events should contribute one to the denominator. Compare COUNT(*) with COUNT(event_id) on the deduplicated join, and include a fixture with a tie and a parcel with no events.


<a id="sql-database-query-language"></a>
## 15 · Database Query Language

**⭐ EVERY DATA JOB NEEDS SQL!**
SQL is THE language for working with databases. 90%+ of data jobs require SQL skills!

**Time to Complete:** 2-3 weeks  
**Difficulty:** ⭐⭐ Beginner-Friendly  
**Interview Weight:** ⭐⭐⭐ CRITICAL - Asked in 95%+ of interviews!

---


<a id="sql-sample-database"></a>
## 16 · SAMPLE DATABASE

**💙 We'll use this example throughout**

```sql
-- EMPLOYEES Table
+--------+-----------+------------+--------+-------------+
| emp_id | name      | department | salary | hire_date   |
+--------+-----------+------------+--------+-------------+
| 1      | Raj       | IT         | 50000  | 2020-01-15  |
| 2      | Priya     | HR         | 60000  | 2019-03-20  |
| 3      | Amit      | IT         | 55000  | 2021-06-10  |
| 4      | Neha      | Sales      | 52000  | 2020-08-05  |
| 5      | Vikram    | IT         | 58000  | 2018-11-30  |
+--------+-----------+------------+--------+-------------+

-- DEPARTMENTS Table
+--------+------------+----------+
| dept_id| dept_name  | location |
+--------+------------+----------+
| 1      | IT         | Mumbai   |
| 2      | HR         | Delhi    |
| 3      | Sales      | Bangalore|
+--------+------------+----------+

-- SALES Table
+--------+--------+------------+--------+
| sale_id| emp_id | sale_date  | amount |
+--------+--------+------------+--------+
| 1      | 4      | 2024-01-10 | 1000   |
| 2      | 4      | 2024-01-15 | 1500   |
| 3      | 3      | 2024-01-12 | 2000   |
+--------+--------+------------+--------+
```

---


<a id="sql-select-basics"></a>
## 17 · SELECT BASICS

**💙 SELECT - The Foundation of SQL**
Every SQL query starts with SELECT. It retrieves data from tables.

**✅ Basic SELECT Queries**
```sql
-- Select all columns
SELECT * 
FROM employees;

-- Select specific columns
SELECT name, salary 
FROM employees;

-- Select with alias (rename columns)
SELECT 
    name AS employee_name,
    salary AS annual_salary
FROM employees;

-- Select distinct values (remove duplicates)
SELECT DISTINCT department 
FROM employees;
-- Result: IT, HR, Sales (no duplicates)

-- Select with calculations
SELECT 
    name,
    salary,
    salary * 12 AS yearly_salary,
    salary * 0.1 AS bonus
FROM employees;
```

**💡 Best Practices**
```sql
-- ❌ DON'T: Select everything if you don't need it
SELECT * FROM employees;  -- Wastes resources

-- ✅ DO: Select only needed columns
SELECT name, salary FROM employees;  -- Faster and clearer

-- ✅ DO: Use meaningful aliases
SELECT salary * 12 AS annual_income  -- Clear meaning
```

---


<a id="sql-where-clause-filtering"></a>
## 18 · WHERE CLAUSE (FILTERING)

**💙 WHERE - Filter Your Data**
WHERE lets you filter rows based on conditions.

**✅ Basic WHERE Conditions**
```sql
-- Equal to
SELECT * FROM employees 
WHERE department = 'IT';

-- Greater than
SELECT * FROM employees 
WHERE salary > 55000;

-- Between range
SELECT * FROM employees 
WHERE salary BETWEEN 50000 AND 60000;

-- IN list
SELECT * FROM employees 
WHERE department IN ('IT', 'Sales');

-- NOT IN
SELECT * FROM employees 
WHERE department NOT IN ('HR');

-- LIKE pattern matching
SELECT * FROM employees 
WHERE name LIKE 'A%';  -- Starts with 'A'

SELECT * FROM employees 
WHERE name LIKE '%a%';  -- Contains 'a'

-- NULL checks
SELECT * FROM employees 
WHERE department IS NULL;

SELECT * FROM employees 
WHERE department IS NOT NULL;
```

**✅ Combining Conditions (AND, OR, NOT)**
```sql
-- AND: Both conditions must be true
SELECT * FROM employees 
WHERE department = 'IT' 
  AND salary > 52000;

-- OR: At least one condition must be true
SELECT * FROM employees 
WHERE department = 'IT' 
   OR department = 'Sales';

-- NOT: Negates condition
SELECT * FROM employees 
WHERE NOT department = 'HR';

-- Complex combinations (use parentheses!)
SELECT * FROM employees 
WHERE (department = 'IT' OR department = 'Sales')
  AND salary > 52000;
```

**⚠️ Common Mistakes**
```sql
-- ❌ WRONG: Using = with NULL
SELECT * FROM employees WHERE department = NULL;  -- Returns nothing!

-- ✅ CORRECT: Use IS NULL
SELECT * FROM employees WHERE department IS NULL;

-- ❌ WRONG: String comparison without quotes
SELECT * FROM employees WHERE department = IT;  -- Error!

-- ✅ CORRECT: Strings need quotes
SELECT * FROM employees WHERE department = 'IT';
```

---


<a id="sql-aggregations"></a>
## 19 · AGGREGATIONS

**💙 Aggregate Functions**
Calculate summary statistics across rows.

**✅ Common Aggregate Functions**
```sql
-- COUNT: Number of rows
SELECT COUNT(*) AS total_employees 
FROM employees;
-- Result: 5

SELECT COUNT(DISTINCT department) AS num_departments
FROM employees;
-- Result: 3

-- SUM: Total of numeric column
SELECT SUM(salary) AS total_payroll 
FROM employees;
-- Result: 275000

-- AVG: Average
SELECT AVG(salary) AS average_salary 
FROM employees;
-- Result: 55000

-- MIN: Minimum value
SELECT MIN(salary) AS lowest_salary 
FROM employees;
-- Result: 50000

-- MAX: Maximum value
SELECT MAX(salary) AS highest_salary 
FROM employees;
-- Result: 60000

-- Multiple aggregations
SELECT 
    COUNT(*) AS num_employees,
    AVG(salary) AS avg_salary,
    MIN(salary) AS min_salary,
    MAX(salary) AS max_salary,
    SUM(salary) AS total_salary
FROM employees;
```

**💡 COUNT(*) vs COUNT(column)**
```sql
-- COUNT(*): Counts all rows
SELECT COUNT(*) FROM employees;  -- 5

-- COUNT(column): Counts non-NULL values in column
SELECT COUNT(department) FROM employees;  -- Ignores NULLs

-- COUNT(DISTINCT column): Counts unique non-NULL values
SELECT COUNT(DISTINCT department) FROM employees;  -- 3
```

---


<a id="sql-group-by"></a>
## 20 · GROUP BY

**⚠️ SUPER IMPORTANT - Asked in EVERY SQL interview!**

**💙 What is GROUP BY?**
GROUP BY groups rows with same values and lets you aggregate each group.

```mermaid
graph LR
    A[All Rows] --> B[Group by Department]
    B --> C[IT Group]
    B --> D[HR Group]
    B --> E[Sales Group]
    C --> F[Aggregate IT]
    D --> G[Aggregate HR]
    E --> H[Aggregate Sales]
    F --> I[Final Results]
    G --> I
    H --> I
    
    style A fill:#e1f5fe
    style I fill:#c8e6c9
```

**✅ Basic GROUP BY**
```sql
-- Average salary by department
SELECT 
    department,
    AVG(salary) AS avg_salary
FROM employees
GROUP BY department;

-- Result:
+------------+------------+
| department | avg_salary |
+------------+------------+
| IT         | 54333.33   |
| HR         | 60000.00   |
| Sales      | 52000.00   |
+------------+------------+

-- Count employees per department
SELECT 
    department,
    COUNT(*) AS num_employees
FROM employees
GROUP BY department;

-- Result:
+------------+---------------+
| department | num_employees |
+------------+---------------+
| IT         | 3             |
| HR         | 1             |
| Sales      | 1             |
+------------+---------------+
```

**✅ GROUP BY with Multiple Columns**
```sql
-- Average salary by department and year
SELECT 
    department,
    YEAR(hire_date) AS hire_year,
    COUNT(*) AS employees,
    AVG(salary) AS avg_salary
FROM employees
GROUP BY department, YEAR(hire_date)
ORDER BY department, hire_year;
```


<a id="sql-having-clause"></a>
### 20.1 · HAVING Clause

**⭐ HAVING - Filter AFTER grouping**
```sql
-- WHERE filters BEFORE grouping
-- HAVING filters AFTER grouping

-- Departments with average salary > 53000
SELECT 
    department,
    AVG(salary) AS avg_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 53000;

-- Result:
+------------+------------+
| department | avg_salary |
+------------+------------+
| IT         | 54333.33   |
| HR         | 60000.00   |
+------------+------------+

-- Departments with more than 1 employee
SELECT 
    department,
    COUNT(*) AS num_employees
FROM employees
GROUP BY department
HAVING COUNT(*) > 1;

-- Result:
+------------+---------------+
| department | num_employees |
+------------+---------------+
| IT         | 3             |
+------------+---------------+
```

**⚠️ WHERE vs HAVING**
```sql
-- ❌ WRONG: Can't use aggregate in WHERE
SELECT department, AVG(salary)
FROM employees
WHERE AVG(salary) > 53000  -- ERROR!
GROUP BY department;

-- ✅ CORRECT: Use HAVING for aggregates
SELECT department, AVG(salary)
FROM employees
GROUP BY department
HAVING AVG(salary) > 53000;  -- ✓

-- Use BOTH:
-- WHERE filters rows before grouping
-- HAVING filters groups after aggregation
SELECT 
    department,
    AVG(salary) AS avg_salary
FROM employees
WHERE hire_date >= '2020-01-01'  -- Filter rows first
GROUP BY department
HAVING AVG(salary) > 50000;      -- Filter groups after
```

**💎 Interview Question: WHERE vs HAVING**

**Q: What's the difference between WHERE and HAVING?**

**Perfect Answer:**
"WHERE filters individual rows BEFORE grouping, while HAVING filters groups AFTER aggregation.

Key differences:
1. **Timing**: WHERE happens first, HAVING happens after GROUP BY
2. **What they filter**: WHERE filters rows, HAVING filters groups
3. **Aggregates**: WHERE can't use aggregate functions, HAVING can

Example:
```sql
SELECT department, AVG(salary)
FROM employees
WHERE salary > 50000      -- Filter: only high earners
GROUP BY department
HAVING COUNT(*) > 1;      -- Filter: departments with >1 employee
```

Execution order: WHERE → GROUP BY → HAVING → SELECT"

---


<a id="sql-order-by--limit"></a>
## 21 · ORDER BY & LIMIT

**💙 Sorting and Limiting Results**

**✅ ORDER BY**
```sql
-- Sort ascending (default)
SELECT name, salary 
FROM employees
ORDER BY salary;

-- Sort descending
SELECT name, salary 
FROM employees
ORDER BY salary DESC;

-- Sort by multiple columns
SELECT name, department, salary 
FROM employees
ORDER BY department, salary DESC;
-- First by department (A-Z), then by salary (high to low)

-- Sort by column position (not recommended)
SELECT name, salary 
FROM employees
ORDER BY 2 DESC;  -- Sort by 2nd column (salary)
```

**✅ LIMIT**
```sql
-- Top 3 highest salaries
SELECT name, salary 
FROM employees
ORDER BY salary DESC
LIMIT 3;

-- Skip first 2, get next 3 (pagination)
SELECT name, salary 
FROM employees
ORDER BY salary DESC
LIMIT 3 OFFSET 2;

-- Alternative syntax (MySQL)
SELECT name, salary 
FROM employees
ORDER BY salary DESC
LIMIT 2, 3;  -- Skip 2, get 3
```

---


<a id="sql-case-statements"></a>
## 22 · CASE STATEMENTS

**💙 IF-THEN Logic in SQL**

**✅ CASE Statements**
```sql
-- Salary categories
SELECT 
    name,
    salary,
    CASE 
        WHEN salary < 52000 THEN 'Low'
        WHEN salary BETWEEN 52000 AND 56000 THEN 'Medium'
        ELSE 'High'
    END AS salary_category
FROM employees;

-- Result:
+--------+--------+------------------+
| name   | salary | salary_category  |
+--------+--------+------------------+
| Raj    | 50000  | Low              |
| Priya  | 60000  | High             |
| Amit   | 55000  | Medium           |
| Neha   | 52000  | Medium           |
| Vikram | 58000  | High             |
+--------+--------+------------------+

-- CASE with aggregation
SELECT 
    department,
    SUM(CASE WHEN salary > 55000 THEN 1 ELSE 0 END) AS high_earners,
    SUM(CASE WHEN salary <= 55000 THEN 1 ELSE 0 END) AS low_earners
FROM employees
GROUP BY department;
```

---


<a id="sql-ctes-common-table-expressions"></a>
## 23 · CTEs (Common Table Expressions)

**💙 WITH Clause - Named Subqueries**
CTEs make complex queries more readable!

**✅ Basic CTE**
```sql
-- Calculate department stats, then filter
WITH dept_stats AS (
    SELECT 
        department,
        AVG(salary) AS avg_salary,
        COUNT(*) AS num_employees
    FROM employees
    GROUP BY department
)
SELECT *
FROM dept_stats
WHERE avg_salary > 53000;
```

**✅ Multiple CTEs**
```sql
-- Multiple CTEs separated by commas
WITH 
dept_avg AS (
    SELECT department, AVG(salary) AS avg_sal
    FROM employees
    GROUP BY department
),
high_earners AS (
    SELECT *
    FROM employees
    WHERE salary > 55000
)
SELECT 
    h.name,
    h.department,
    h.salary,
    d.avg_sal
FROM high_earners h
JOIN dept_avg d ON h.department = d.department;
```

**💡 CTE vs Subquery**
```sql
-- ❌ Subquery (hard to read)
SELECT *
FROM (
    SELECT department, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department
) AS dept_stats
WHERE avg_salary > 53000;

-- ✅ CTE (much clearer!)
WITH dept_stats AS (
    SELECT department, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department
)
SELECT *
FROM dept_stats
WHERE avg_salary > 53000;
```

---


<a id="sql-date-functions"></a>
## 24 · DATE FUNCTIONS

**💙 Working with Dates**

**✅ Common Date Functions**
```sql
-- Current date/time
SELECT CURRENT_DATE;        -- 2024-01-15
SELECT CURRENT_TIMESTAMP;   -- 2024-01-15 14:30:00
SELECT NOW();               -- 2024-01-15 14:30:00

-- Extract parts
SELECT 
    hire_date,
    YEAR(hire_date) AS year,
    MONTH(hire_date) AS month,
    DAY(hire_date) AS day,
    DAYOFWEEK(hire_date) AS day_of_week
FROM employees;

-- Date arithmetic
SELECT 
    hire_date,
    DATE_ADD(hire_date, INTERVAL 1 YEAR) AS anniversary,
    DATEDIFF(CURRENT_DATE, hire_date) AS days_employed
FROM employees;

-- Format dates
SELECT 
    hire_date,
    DATE_FORMAT(hire_date, '%Y-%m-%d') AS iso_format,
    DATE_FORMAT(hire_date, '%d/%m/%Y') AS dd_mm_yyyy
FROM employees;
```

---


<a id="sql-string-functions"></a>
## 25 · STRING FUNCTIONS

**💙 Text Manipulation**

**✅ Common String Functions**
```sql
-- Concatenation
SELECT 
    CONCAT(name, ' - ', department) AS employee_info
FROM employees;

-- Case conversion
SELECT 
    UPPER(name) AS uppercase,
    LOWER(name) AS lowercase
FROM employees;

-- Substring
SELECT 
    name,
    SUBSTRING(name, 1, 3) AS first_3_chars,
    LEFT(name, 3) AS left_3,
    RIGHT(name, 3) AS right_3
FROM employees;

-- Length
SELECT 
    name,
    LENGTH(name) AS name_length
FROM employees;

-- Trim whitespace
SELECT 
    TRIM('  Hello  ') AS trimmed,
    LTRIM('  Hello') AS left_trim,
    RTRIM('Hello  ') AS right_trim;

-- Replace
SELECT 
    REPLACE(name, 'a', 'X') AS replaced
FROM employees;
```

---


<a id="sql-sql-interview-checklist"></a>
## 26 · SQL INTERVIEW CHECKLIST

**⚠️ MUST KNOW for Interviews**


<a id="sql-core-concepts"></a>
### 26.1 · Core Concepts:

- [ ] SELECT, WHERE basics
- [ ] JOINs (INNER, LEFT especially)
- [ ] GROUP BY with HAVING
- [ ] Aggregations (COUNT, SUM, AVG)
- [ ] Subqueries
- [ ] CASE statements
- [ ] Window functions (ROW_NUMBER, RANK)
- [ ] CTEs


<a id="sql-practice-questions"></a>
### 26.2 · Practice Questions:

**💎 Top Interview Questions**

**Q1: Find 2nd highest salary**
```sql
-- Method 1: Using LIMIT
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;

-- Method 2: Using subquery
SELECT MAX(salary)
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);

-- Method 3: Using window function
WITH ranked AS (
    SELECT 
        salary,
        DENSE_RANK() OVER (ORDER BY salary DESC) AS rank
    FROM employees
)
SELECT DISTINCT salary
FROM ranked
WHERE rank = 2;
```

**💎 Q2: Find duplicate records**
```sql
-- Find duplicates
SELECT name, COUNT(*) as count
FROM employees
GROUP BY name
HAVING COUNT(*) > 1;

-- Delete duplicates (keep one)
DELETE FROM employees
WHERE id NOT IN (
    SELECT MIN(id)
    FROM employees
    GROUP BY name
);
```

**💎 Q3: Employees earning more than manager**
```sql
-- Assuming manager_id column exists
SELECT e.name AS employee
FROM employees e
JOIN employees m ON e.manager_id = m.emp_id
WHERE e.salary > m.salary;
```

---
