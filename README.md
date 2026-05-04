# 🗃️ SQL — Complete Notes

> A structured, comprehensive reference for **Structured Query Language (SQL)** covering all core concepts from basics to advanced topics.

---

## 📋 Table of Contents

1. [What is SQL?](#1-what-is-sql)
2. [Components of a SQL System](#2-components-of-a-sql-system)
3. [Naming Rules](#3-naming-rules)
4. [SQL Command Categories](#4-sql-command-categories)
5. [SQL Data Types](#5-sql-data-types)
6. [Special Operators & Pattern Matching](#6-special-operators--pattern-matching)
7. [Database Commands](#7-database-commands)
8. [Table Commands](#8-table-commands)
9. [SQL Clauses](#9-sql-clauses)
10. [Set Operators & Advanced Operators](#10-set-operators--advanced-operators)
11. [Aggregate Functions](#11-aggregate-functions)
12. [Data Constraints](#12-data-constraints)
13. [SQL Joins](#13-sql-joins)
14. [SQL Functions](#14-sql-functions)
15. [Subqueries](#15-subqueries)
16. [Views](#16-views)
17. [Indexes](#17-indexes)
18. [Foreign Key Constraints & Actions](#18-foreign-key-constraints--actions)
19. [Window Functions — ROW_NUMBER, RANK, DENSE_RANK](#19-window-functions--row_number-rank-dense_rank)

---

## 1. What is SQL?

> **SQL** (Structured Query Language) is the standard language used to interact with **relational databases**.
> It allows users to **store, retrieve, update, and manage data** efficiently through simple commands.

---

## 2. Components of a SQL System

| Component | Description |
|---|---|
| **Database** | A structured collection of data stored in tables with rows and columns |
| **Tables** | Store data and apply rules to keep it accurate and consistent |
| **Indexes** | Help the database find data faster without scanning the whole table |
| **Views** | Virtual tables created from SELECT queries for easy access to data |
| **Stored Procedures** | Pre-saved SQL code that runs tasks and improves performance and security |
| **Transactions** | Group of SQL actions that either all succeed or all fail to keep data safe |
| **Security & Permissions** | Control who can view, change, or manage database data |
| **Joins** | Combine data from different tables based on relationships |

---

## 3. Naming Rules

- ✅ Start with a **letter**
- ✅ Max **30 characters**
- ✅ Only use **letters, numbers, and underscores** (`_`)

---

## 4. SQL Command Categories

### Overview

| Category | Full Form | Purpose |
|---|---|---|
| **DDL** | Data Definition Language | Define or modify structure of database |
| **DML** | Data Manipulation Language | Change data inside a table |
| **DQL** | Data Query Language | Fetch/retrieve data |
| **DCL** | Data Control Language | Control access and permissions |
| **TCL** | Transaction Control Language | Manage transactions |

---

### 1️⃣ DDL — Data Definition Language

> Used to **define or modify** the structure of a database.

| Command | Meaning |
|---|---|
| `CREATE` | Create table/database |
| `ALTER` | Modify table structure |
| `DROP` | Delete table permanently |
| `TRUNCATE` | Remove all data (faster than DELETE) |

```sql
-- Create a table
CREATE TABLE users (
  id INT,
  name VARCHAR(50)
);

-- Add a column
ALTER TABLE users ADD age INT;

-- Delete the table
DROP TABLE users;

-- Remove all data (keep structure)
TRUNCATE TABLE users;
```

---

### 2️⃣ DML — Data Manipulation Language

> Used to **change data** inside a table.

| Command | Meaning |
|---|---|
| `INSERT` | Add new data |
| `UPDATE` | Modify existing data |
| `DELETE` | Remove data |

```sql
-- Insert a row
INSERT INTO users VALUES (1, 'Kavya');

-- Update a row
UPDATE users SET name = 'Ram' WHERE id = 1;

-- Delete a row
DELETE FROM users WHERE id = 1;
```

---

### 3️⃣ DQL — Data Query Language

> Used to **fetch/retrieve** data.

| Command | Meaning |
|---|---|
| `SELECT` | Retrieve data from a table |

```sql
SELECT * FROM users;
```

---

### 4️⃣ DCL — Data Control Language

> Used to **control access** (permissions).

| Command | Meaning |
|---|---|
| `GRANT` | Give permission to a user |
| `REVOKE` | Remove permission from a user |

```sql
GRANT SELECT ON users TO user1;

REVOKE SELECT ON users FROM user1;
```

---

### 5️⃣ TCL — Transaction Control Language

> Used to **manage transactions**.

| Command | Meaning |
|---|---|
| `COMMIT` | Save all changes permanently |
| `ROLLBACK` | Undo changes |
| `SAVEPOINT` | Set a checkpoint within a transaction |

```sql
BEGIN;  -- Start transaction

UPDATE users SET name = 'A';

ROLLBACK;  -- Undo changes

COMMIT;    -- Save changes
```

---

## 5. SQL Data Types

### 1️⃣ Numeric Types

| Type | Use |
|---|---|
| `INT` | Whole numbers |
| `BIGINT` | Very large whole numbers |
| `FLOAT` | Decimal numbers (approximate) |
| `DECIMAL(p,s)` | Exact decimal — ideal for money |

```sql
CREATE TABLE product (
  id INT,
  price DECIMAL(10, 2)  -- total 10 digits, 2 after decimal
);
```

---

### 2️⃣ String Types

| Type | Use |
|---|---|
| `CHAR(n)` | Fixed-length text |
| `VARCHAR(n)` | Variable-length text |
| `TEXT` | Large text |

```sql
CREATE TABLE users (
  name VARCHAR(50),
  bio TEXT
);
```

---

### 3️⃣ Date & Time Types

| Type | Use |
|---|---|
| `DATE` | Only date (year, month, day) |
| `TIME` | Only time (hour, minute, second) |
| `DATETIME` | Date + time combined |
| `TIMESTAMP` | Auto time tracking |

```sql
CREATE TABLE orders (
  order_date DATE,
  created_at TIMESTAMP
);
```

---

### 4️⃣ Boolean Type

| Type | Use |
|---|---|
| `BOOLEAN` | `true` / `false` |

```sql
CREATE TABLE users (
  is_active BOOLEAN
);
```

---

### 5️⃣ Other Useful Types

| Type | Use |
|---|---|
| `BLOB` | Binary data (images/files) |
| `JSON` | Store JSON data |
| `ENUM` | Predefined set of values |

```sql
CREATE TABLE config (
  settings JSON
);
```

---

## 6. Special Operators & Pattern Matching

> SQL provides special operators for filtering data based on ranges, patterns, nulls, and existence.

### Setup Example

```sql
CREATE TABLE Students (
    ID INT,
    Name VARCHAR(50),
    Marks INT
);

INSERT INTO Students VALUES
(1, 'Amit',  85),
(2, 'Neha',  70),
(3, 'Ravi',  55),
(4, 'Kiran', NULL);
```

---

### Special Operators

| Operator | Description | Example |
|---|---|---|
| `BETWEEN` | Matches a range of values | `Marks BETWEEN 60 AND 90` |
| `IN` | Matches any value in a list | `Name IN ('Amit', 'Ravi')` |
| `LIKE` | Pattern match with `%` and `_` | `Name LIKE 'N%'` |
| `IS NULL` | Checks for NULL values | `Marks IS NULL` |
| `EXISTS` | True if subquery returns any rows | See example below |

```sql
-- BETWEEN
SELECT * FROM Students WHERE Marks BETWEEN 60 AND 90;

-- IN
SELECT * FROM Students WHERE Name IN ('Amit', 'Ravi');

-- LIKE (names starting with N)
SELECT * FROM Students WHERE Name LIKE 'N%';

-- IS NULL
SELECT * FROM Students WHERE Marks IS NULL;

-- EXISTS (checks if any student scored > 80)
SELECT * FROM Students s
WHERE EXISTS (
    SELECT * FROM Students WHERE Marks > 80
);
```

---

### `[ ]` Wildcard

The `[ ]` wildcard specifies a **set or range of characters** to match.

```sql
-- Names starting with A, B, or C
SELECT * FROM Customer WHERE LastName REGEXP '[A-C]';

-- Names NOT containing 'y' or 'z'
SELECT * FROM Students WHERE LastName NOT LIKE '%[y-z]%';
```

---

### REGEXP — Advanced Pattern Matching

> `REGEXP` is used for **advanced pattern matching** in text data.

| Pattern | Meaning | Example |
|---|---|---|
| `^A` | Starts with A | `REGEXP '^A'` |
| `n$` | Ends with n | `REGEXP 'n$'` |
| `A` | Contains A anywhere | `REGEXP 'A'` |
| `[A-C]` | Contains A, B, or C | `REGEXP '[A-C]'` |

```sql
-- Starts with A
SELECT * FROM Customer WHERE LastName REGEXP '^A';

-- Ends with n
SELECT * FROM Customer WHERE LastName REGEXP 'n$';

-- Contains A anywhere
SELECT * FROM Customer WHERE LastName REGEXP 'A';

-- Contains A, B, or C
SELECT * FROM Customer WHERE LastName REGEXP '[A-C]';
```

---

## 7. Database Commands

> Used to **create, manage, and delete** databases.

### 1️⃣ CREATE DATABASE
```sql
CREATE DATABASE mydb;
-- Creates a database named mydb
```

### 2️⃣ USE (Select Database)
```sql
USE mydb;
-- All operations now happen inside mydb
```

### 3️⃣ DROP DATABASE
```sql
DROP DATABASE mydb;
-- ⚠️ Permanently deletes database + all data (cannot undo)
```

### 4️⃣ RENAME DATABASE
```sql
ALTER DATABASE old_database_name
MODIFY NAME = new_database_name;
```

---

## 8. Table Commands

> Tables store data in **rows (records)** and **columns (fields)**.

### 1️⃣ CREATE TABLE
```sql
CREATE TABLE users (
  id   INT,
  name VARCHAR(50)
);
```

### 2️⃣ DROP TABLE
```sql
DROP TABLE users;
-- Deletes table structure + all data
```

### 3️⃣ RENAME TABLE
```sql
RENAME TABLE users TO customers;
```

### 4️⃣ TRUNCATE TABLE
```sql
TRUNCATE TABLE users;
-- Removes all data but keeps table structure (faster than DELETE)
```

### 5️⃣ COPY TABLE

```sql
-- Structure + Data
CREATE TABLE new_table AS SELECT * FROM users;

-- Structure only
CREATE TABLE new_table LIKE users;
```

### 6️⃣ TEMP TABLE
```sql
-- Exists only for the current session
CREATE TEMPORARY TABLE temp_users (
  id   INT,
  name VARCHAR(50)
);
```

### 7️⃣ ALTER TABLE
```sql
-- Add a column
ALTER TABLE users ADD age INT;

-- Drop a column
ALTER TABLE users DROP COLUMN age;

-- Modify a column
ALTER TABLE users MODIFY name VARCHAR(100);
```

### 8️⃣ AUTO INCREMENT
```sql
CREATE TABLE users (
  id   INT AUTO_INCREMENT PRIMARY KEY,   -- custom way: IDENTITY(start_val, increment)
  name VARCHAR(50)
);
-- Automatically increases id value for each new row
```

### 9️⃣ SEQUENCES *(PostgreSQL/Oracle)*
```sql
CREATE SEQUENCE seq_id START WITH 1 INCREMENT BY 1;

-- Use sequence
SELECT nextval('seq_id');
```

---

## 9. SQL Clauses

> Clauses are used to **filter, organize, and control** query results.

### 🔁 Standard Clause Order

```
SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT
```

---

### 1️⃣ WHERE — Filter Rows
```sql
SELECT * FROM users WHERE age > 18;
```

### 2️⃣ WITH — CTE (Common Table Expression)
> Creates a **temporary named result set** for use within a query.
```sql
WITH temp AS (
  SELECT * FROM users WHERE age > 18
)
SELECT * FROM temp;
```

### 3️⃣ HAVING — Filter Groups
> Filters **grouped data** after `GROUP BY` (like `WHERE` but for groups).
```sql
SELECT age, COUNT(*)
FROM users
GROUP BY age
HAVING COUNT(*) > 2;
```

### 4️⃣ ORDER BY — Sort Results
```sql
SELECT * FROM users ORDER BY age DESC;
-- ASC = ascending (default), DESC = descending
```

### 5️⃣ GROUP BY — Group Rows
```sql
SELECT age, COUNT(*) FROM users GROUP BY age;
-- Groups rows with the same age value
```

### 6️⃣ LIMIT — Restrict Rows
```sql
SELECT * FROM users LIMIT 5;
-- Returns only the first 5 rows
```

### 7️⃣ DISTINCT — Remove Duplicates
```sql
SELECT DISTINCT city FROM users;
```

### 8️⃣ FETCH (Row Limiting — Alternative to LIMIT)
```sql
SELECT * FROM users FETCH FIRST 5 ROWS ONLY;
```

### 9️⃣ Aliases — Temporary Names
```sql
SELECT name AS username FROM users;
-- Gives column a temporary display name
```

---

## 10. Set Operators & Advanced Operators

### Set Operators

| Operator | Description |
|---|---|
| `UNION` | Combines results of two queries — **removes duplicates** |
| `UNION ALL` | Combines results of two queries — **keeps duplicates** |
| `EXCEPT` | Returns rows from first query **NOT in** second query |
| `INTERSECT` | Returns **common rows** between two queries |

```sql
-- UNION (no duplicates)
SELECT name FROM users
UNION
SELECT name FROM employees;

-- UNION ALL (with duplicates)
SELECT name FROM users
UNION ALL
SELECT name FROM employees;

-- EXCEPT
SELECT name FROM users
EXCEPT
SELECT name FROM employees;
-- MySQL alternative:
SELECT name FROM users
WHERE name NOT IN (SELECT name FROM employees);

-- INTERSECT
SELECT name FROM users
INTERSECT
SELECT name FROM employees;
-- MySQL alternative:
SELECT name FROM users
WHERE name IN (SELECT name FROM employees);
```

---

### Comparison Operators

| Operator | Description | Example |
|---|---|---|
| `ALL` | Condition must be true for **all** values in subquery | `age > ALL (...)` |
| `ANY` | Condition must be true for **at least one** value | `age > ANY (...)` |
| `EXISTS` | Returns true if subquery returns **any rows** | `WHERE EXISTS (...)` |

```sql
-- ALL: older than every intern
SELECT * FROM users WHERE age > ALL (SELECT age FROM interns);

-- ANY: older than at least one intern
SELECT * FROM users WHERE age > ANY (SELECT age FROM interns);

-- EXISTS: users who have placed an order
SELECT * FROM users u
WHERE EXISTS (
  SELECT 1 FROM orders o WHERE o.user_id = u.id
);
```

---

### CASE — Conditional Logic

> Works like **if-else** inside SQL.

```sql
SELECT name,
  CASE
    WHEN age < 18 THEN 'Minor'
    WHEN age >= 18 THEN 'Adult'
    -- ELSE 'Unknown'  (optional)
  END AS status
FROM users;
```

---

## 11. Aggregate Functions

> Used to perform **calculations on multiple rows** and return a **single value**.
> `Many rows → One result`

| Function | Description | Example |
|---|---|---|
| `COUNT()` | Counts number of rows | `COUNT(*)` |
| `SUM()` | Calculates total of a column | `SUM(salary)` |
| `MIN()` | Returns smallest value | `MIN(price)` |
| `MAX()` | Returns largest value | `MAX(price)` |
| `AVG()` | Calculates average value | `AVG(salary)` |

```sql
-- Count all rows
SELECT COUNT(*) FROM users;

-- Count with condition
SELECT COUNT(*) FROM users WHERE age > 18;

-- Sum
SELECT SUM(salary) FROM employees;

-- Min / Max
SELECT MIN(price) FROM products;
SELECT MAX(price) FROM products;

-- Average
SELECT AVG(salary) FROM employees;
```

---

## 12. Data Constraints

> **Constraints** are rules applied to table columns to ensure **data accuracy, consistency, and validity**.

| Constraint | Description | Syntax Example |
|---|---|---|
| `NOT NULL` | Column cannot have NULL values | `name VARCHAR(50) NOT NULL` |
| `PRIMARY KEY` | Uniquely identifies each row (NOT NULL + UNIQUE) | `id INT PRIMARY KEY` |
| `FOREIGN KEY` | Links one table to another | `FOREIGN KEY (user_id) REFERENCES users(id)` |
| `COMPOSITE KEY` | Primary key made of multiple columns | `PRIMARY KEY (user_id, product_id)` |
| `UNIQUE` | All values in the column must be distinct | `email VARCHAR(100) UNIQUE` |
| `ALTERNATE KEY` | A candidate key not chosen as primary key | Usually implemented via `UNIQUE` |
| `CHECK` | Restricts values based on a condition | `age INT CHECK (age >= 18)` |
| `DEFAULT` | Assigns a default value when none is provided | `status VARCHAR(20) DEFAULT 'active'` |

```sql
-- NOT NULL
CREATE TABLE users (id INT, name VARCHAR(50) NOT NULL);

-- PRIMARY KEY
CREATE TABLE users (id INT PRIMARY KEY, name VARCHAR(50));

-- FOREIGN KEY
CREATE TABLE orders (
  order_id INT,
  user_id  INT,
  FOREIGN KEY (user_id) REFERENCES users(id)
);

-- COMPOSITE KEY
CREATE TABLE orders (
  user_id    INT,
  product_id INT,
  PRIMARY KEY (user_id, product_id)
);

-- UNIQUE
CREATE TABLE users (email VARCHAR(100) UNIQUE);

-- CHECK
CREATE TABLE users (age INT CHECK (age >= 18));

-- DEFAULT
CREATE TABLE users (status VARCHAR(20) DEFAULT 'active');
```

---

## 13. SQL Joins

> **Joins** combine data from multiple tables using a **related column** (like `id`).
> `Table A + Table B → Combined result`

### Join Types Overview

| Join | Returns |
|---|---|
| `INNER JOIN` | Only matching rows from both tables |
| `LEFT JOIN` | All rows from left + matching from right (NULL if no match) |
| `RIGHT JOIN` | All rows from right + matching from left (NULL if no match) |
| `FULL JOIN` | All rows from both tables |
| `CROSS JOIN` | All possible combinations (Cartesian product) |
| `SELF JOIN` | Table joined with itself |

---

### 1️⃣ INNER JOIN
```sql
SELECT u.name, o.order_id
FROM users u
INNER JOIN orders o ON u.id = o.user_id;
-- Returns only rows where user has an order
```

### 2️⃣ LEFT JOIN
```sql
SELECT u.name, o.order_id
FROM users u
LEFT JOIN orders o ON u.id = o.user_id;
-- All users returned; unmatched orders → NULL
```

### 3️⃣ RIGHT JOIN
```sql
SELECT u.name, o.order_id
FROM users u
RIGHT JOIN orders o ON u.id = o.user_id;
-- All orders returned; unmatched users → NULL
```

### 4️⃣ FULL JOIN
```sql
-- Not directly supported in MySQL
-- Use LEFT JOIN + UNION instead:
SELECT u.name, o.order_id FROM users u LEFT JOIN orders o ON u.id = o.user_id
UNION
SELECT u.name, o.order_id FROM users u RIGHT JOIN orders o ON u.id = o.user_id;
```

### 5️⃣ CROSS JOIN
```sql
SELECT u.name, p.product
FROM users u
CROSS JOIN products p;
-- Returns every user × every product combination
```

### 6️⃣ SELF JOIN
```sql
SELECT a.name, b.name AS manager
FROM employees a
JOIN employees b ON a.manager_id = b.id;
-- Joins table with itself to find manager names
```

### 7️⃣ UPDATE with JOIN
```sql
UPDATE users u
JOIN orders o ON u.id = o.user_id
SET u.status = 'active'
WHERE o.amount > 1000;
```

### 8️⃣ DELETE with JOIN
```sql
DELETE u
FROM users u
JOIN orders o ON u.id = o.user_id
WHERE o.amount < 100;
```

### 9️⃣ RECURSIVE JOIN (CTE)
> Used for **hierarchical data** (like tree/org structures).
```sql
WITH RECURSIVE emp_tree AS (
  -- Base case: top-level employees (no manager)
  SELECT id, name, manager_id
  FROM employees
  WHERE manager_id IS NULL

  UNION ALL

  -- Recursive case: employees with a manager
  SELECT e.id, e.name, e.manager_id
  FROM employees e
  JOIN emp_tree et ON e.manager_id = et.id
)
SELECT * FROM emp_tree;
```

---

## 14. SQL Functions

> Functions **manipulate data, perform calculations, and format output**.
> `Input → Function → Output`

### 1️⃣ Date Functions
```sql
SELECT NOW();           -- Current date & time
SELECT CURDATE();       -- Current date only
SELECT YEAR(NOW());     -- Extract year from current date
```

### 2️⃣ String Functions
```sql
SELECT LENGTH(name) FROM users;                        -- Length of string
SELECT CONCAT(first_name, ' ', last_name) FROM users;  -- Concatenate strings
SELECT SUBSTRING(name, 1, 3) FROM users;               -- Extract substring
SELECT UPPER('xyz');                                   -- Convert to uppercase
SELECT LTRIM('   hello');                              -- Remove left spaces
SELECT RTRIM('hello   ');                              -- Remove right spaces
```

### 3️⃣ Numeric Functions
```sql
SELECT ROUND(3.567, 2);   -- Result: 3.57
SELECT ABS(-10);          -- Result: 10
SELECT CEIL(4.2);         -- Result: 5
```

### 4️⃣ Statistical / Aggregate Functions
```sql
SELECT AVG(salary) FROM employees;
SELECT COUNT(*) FROM users;
SELECT SUM(price) FROM products;
```

### 5️⃣ JSON Functions
```sql
SELECT JSON_EXTRACT(data, '$.name') FROM users;
```

### 6️⃣ Conversion Functions
```sql
SELECT CAST('123' AS INT);
SELECT CONVERT('2026-01-01', DATE);
```

### 7️⃣ Datatype / Character Functions
```sql
SELECT CHAR_LENGTH('Hello');  -- Returns 5
```

### 8️⃣ Regular Expressions in Functions
```sql
SELECT * FROM users WHERE name REGEXP '^A';
-- Returns users whose name starts with A
```

### 📊 String Functions Quick Reference

| Function | Description | Example Result |
|---|---|---|
| `LENGTH(s)` | Length of string | `LENGTH('hello')` → 5 |
| `CONCAT(a, b)` | Join strings | `CONCAT('Hi', ' ', 'there')` → `Hi there` |
| `SUBSTRING(s, pos, len)` | Extract part of string | `SUBSTRING('hello', 1, 3)` → `hel` |
| `UPPER(s)` | Convert to uppercase | `UPPER('abc')` → `ABC` |
| `LOWER(s)` | Convert to lowercase | `LOWER('ABC')` → `abc` |
| `LTRIM(s)` | Remove left spaces | `LTRIM('  hi')` → `hi` |
| `RTRIM(s)` | Remove right spaces | `RTRIM('hi  ')` → `hi` |
| `ROUND(n, d)` | Round to d decimals | `ROUND(3.567, 2)` → `3.57` |
| `ABS(n)` | Absolute value | `ABS(-10)` → `10` |
| `CEIL(n)` | Round up | `CEIL(4.2)` → `5` |

---

## 15. Subqueries

> A **subquery** is a query nested **inside** another query.
> `Inner query runs first → Outer query uses its result`

---

### 1️⃣ Single-Row Subquery
> Returns **only one value**.

```sql
SELECT * FROM employees
WHERE salary > (
  SELECT AVG(salary) FROM employees
);
-- Inner query → returns one value (average salary)
-- Outer query → compares each employee's salary with it
```

---

### 2️⃣ Multi-Row Subquery
> Returns **multiple values**.

```sql
SELECT * FROM employees
WHERE department_id IN (
  SELECT department_id FROM departments WHERE location = 'Delhi'
);
-- Inner query → returns many department IDs
-- Outer query → uses IN to filter
```

---

### 3️⃣ Correlated Subquery
> Inner query **depends on the outer query** — runs once for **each row**.

```sql
SELECT * FROM employees e
WHERE salary > (
  SELECT AVG(salary)
  FROM employees
  WHERE department_id = e.department_id
);
-- For each employee:
--   → Calculate avg salary of THEIR department
--   → Compare with their salary
```

---

### 📊 Subquery Types Summary

| Type | Returns | Dependency | Use With |
|---|---|---|---|
| Single-Row | One value | Independent | `=`, `>`, `<` |
| Multi-Row | Multiple values | Independent | `IN`, `ANY`, `ALL` |
| Correlated | One value (per outer row) | Depends on outer query | `EXISTS`, `=` |

---

## 16. Views

> A **View** is a **virtual table** based on a query.
> It does **not store data** — it shows data from real tables dynamically.

### Why Use Views?
- Simplify complex queries
- Hide sensitive data from certain users
- Create reusable query logic

---

### 1️⃣ CREATE VIEW
```sql
CREATE VIEW active_users AS
SELECT id, name
FROM users
WHERE status = 'active';

-- Use it like a table:
SELECT * FROM active_users;
```

### 2️⃣ UPDATE VIEW
```sql
-- MySQL uses CREATE OR REPLACE
CREATE OR REPLACE VIEW active_users AS
SELECT id, name, email
FROM users
WHERE status = 'active';
```

### 3️⃣ RENAME VIEW
```sql
-- In MySQL, views are renamed like tables
RENAME TABLE active_users TO active_customers;
```

### 4️⃣ DROP VIEW
```sql
DROP VIEW active_users;
```

---

## 17. Indexes

> **Indexes** speed up queries — like a book index for fast lookup.

```
Without index → Full table scan ❌ (slow)
With index    → Direct lookup  ✅ (fast)
```

---

### Basic Index Commands

```sql
-- Create index
CREATE INDEX idx_name ON users(name);

-- Drop index
DROP INDEX idx_name ON users;

-- View indexes
SHOW INDEXES FROM users;

-- Unique index (ensures unique values + fast lookup)
CREATE UNIQUE INDEX idx_email ON users(email);
```

---

### 🔹 Clustered vs Non-Clustered Index

| Feature | Clustered | Non-Clustered |
|---|---|---|
| Data order | Physically sorted by index | Separate pointer-based structure |
| Count per table | Only **one** (usually PK) | Multiple allowed |
| Speed | Very fast for range queries | Fast for exact lookups |

```sql
-- Clustered Index (automatically created with PRIMARY KEY)
CREATE TABLE users (
  id   INT PRIMARY KEY,  -- clustered index created here
  name VARCHAR(50)
);

-- Non-Clustered Index
CREATE INDEX idx_email ON users(email);
```

> 💡 **Rule of Thumb:** Don't index every column.
> Extra indexes = more memory + slower `INSERT`/`UPDATE` + maintenance overhead.

---

## 18. Foreign Key Constraints & Actions

> A **Foreign Key** ensures that a value in one table **must exist** in the referenced table.

```sql
-- Setup
CREATE TABLE Student (
    id   INT PRIMARY KEY,
    name VARCHAR(50)
);

CREATE TABLE Orders (
    order_id   INT PRIMARY KEY,
    student_id INT,
    FOREIGN KEY (student_id) REFERENCES Student(id)
);
```

---

### 📌 ON DELETE / ON UPDATE Actions

#### 1. ON DELETE CASCADE
> If parent row is deleted → **child rows are automatically deleted**

```sql
FOREIGN KEY (student_id)
REFERENCES Student(id)
ON DELETE CASCADE;
-- Delete Student id=1 → all their Orders are also deleted
```

#### 2. ON DELETE SET NULL
> If parent row is deleted → **child foreign key becomes NULL**

```sql
FOREIGN KEY (student_id)
REFERENCES Student(id)
ON DELETE SET NULL;
-- Delete Student id=1 → Orders remain, but student_id = NULL
-- ⚠️ Column must allow NULL
```

#### 3. ON DELETE RESTRICT (or NO ACTION)
> **Prevent deletion** if child records exist

```sql
FOREIGN KEY (student_id)
REFERENCES Student(id)
ON DELETE RESTRICT;
-- Try to delete Student id=1 → ❌ Error if Orders exist
```

#### 4. ON UPDATE CASCADE
> If parent key changes → **child key updates automatically**

```sql
FOREIGN KEY (student_id)
REFERENCES Student(id)
ON UPDATE CASCADE;
-- Change Student id 1 → 10 → Orders.student_id also becomes 10
```

#### 5. ON UPDATE SET NULL
> If parent key changes → **child foreign key becomes NULL**

```sql
FOREIGN KEY (student_id)
REFERENCES Student(id)
ON UPDATE SET NULL;
```

---

### 📊 Foreign Key Actions Summary

| Action | ON DELETE | ON UPDATE | Effect |
|---|---|---|---|
| `CASCADE` | ✅ | ✅ | Child rows deleted/updated automatically |
| `SET NULL` | ✅ | ✅ | Child FK becomes NULL |
| `RESTRICT` | ✅ | ✅ | Operation blocked if child exists |
| `NO ACTION` | ✅ | ✅ | Same as RESTRICT (deferred check) |

### 🧠 Real-Life Intuition

| Action | Mental Model |
|---|---|
| `CASCADE` | *"If parent dies, children die too"* |
| `SET NULL` | *"Parent gone, but child survives alone"* |
| `RESTRICT` | *"Can't delete parent if children exist"* |

---

## 19. Window Functions — ROW_NUMBER, RANK, DENSE_RANK

> **Window Functions** perform calculations **across a set of rows related to the current row** — without collapsing them into a single result like aggregate functions do.
> They use the `OVER()` clause to define the "window" (partition + order) of rows to operate on.

```
Aggregate Function  →  Many rows collapse into ONE result
Window Function     →  Many rows, each row KEEPS its own result
```

### Syntax

```sql
FUNCTION_NAME() OVER (
  PARTITION BY column    -- optional: divide into groups
  ORDER BY column        -- required for ranking functions
)
```

| Clause | Purpose |
|---|---|
| `PARTITION BY` | Divides rows into groups (like GROUP BY, but rows are not collapsed) |
| `ORDER BY` | Defines the order within each partition for ranking |

---

### Setup Example

```sql
CREATE TABLE employees (
  id         INT,
  name       VARCHAR(50),
  department VARCHAR(50),
  salary     INT
);

INSERT INTO employees VALUES
(1, 'Amit',   'HR',      60000),
(2, 'Neha',   'HR',      70000),
(3, 'Ravi',   'HR',      70000),
(4, 'Kavya',  'IT',      90000),
(5, 'Arjun',  'IT',      85000),
(6, 'Simran', 'IT',      85000),
(7, 'Dev',    'Finance', 75000);
```

---

### 1️⃣ ROW_NUMBER()

> Assigns a **unique sequential number** to each row within its partition.
> Even if two rows have the **same value**, they get **different numbers** — no ties allowed.

```sql
SELECT
  name,
  department,
  salary,
  ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) AS row_num
FROM employees;
```

**Result:**

| name   | department | salary | row_num |
|--------|------------|--------|---------|
| Neha   | HR         | 70000  | 1       |
| Ravi   | HR         | 70000  | 2       |
| Amit   | HR         | 60000  | 3       |
| Kavya  | IT         | 90000  | 1       |
| Arjun  | IT         | 85000  | 2       |
| Simran | IT         | 85000  | 3       |
| Dev    | Finance    | 75000  | 1       |

> 💡 Notice: Neha and Ravi both earn 70000 in HR, but get row numbers **1 and 2** — no tie.
> The tie is broken arbitrarily (or by a secondary sort column if specified).

**Use Case:** Picking exactly the **top 1 row** per group (e.g., highest-paid employee per department).

```sql
-- Get the highest-paid employee in each department
SELECT * FROM (
  SELECT
    name, department, salary,
    ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) AS rn
  FROM employees
) ranked
WHERE rn = 1;
```

---

### 2️⃣ RANK()

> Assigns a **rank** to each row within its partition based on order.
> If two rows have the **same value**, they get the **same rank** — but the next rank **skips** (gap created).

```sql
SELECT
  name,
  department,
  salary,
  RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS rnk
FROM employees;
```

**Result:**

| name   | department | salary | rnk |
|--------|------------|--------|-----|
| Neha   | HR         | 70000  | 1   |
| Ravi   | HR         | 70000  | 1   |
| Amit   | HR         | 60000  | 3   |
| Kavya  | IT         | 90000  | 1   |
| Arjun  | IT         | 85000  | 2   |
| Simran | IT         | 85000  | 2   |
| Dev    | Finance    | 75000  | 1   |

> 💡 Neha and Ravi are both rank **1** (tie). The next rank jumps to **3** — rank 2 is **skipped**.
> Arjun and Simran are both rank **2** in IT. Next would be rank **4** (rank 3 skipped).

**Use Case:** Competition-style ranking where **ties share a rank** and gaps are acceptable (e.g., Olympic medals — two gold = no silver).

---

### 3️⃣ DENSE_RANK()

> Same as `RANK()` — tied rows get the **same rank** — but the next rank does **NOT skip** (no gaps).

```sql
SELECT
  name,
  department,
  salary,
  DENSE_RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS dense_rnk
FROM employees;
```

**Result:**

| name   | department | salary | dense_rnk |
|--------|------------|--------|-----------|
| Neha   | HR         | 70000  | 1         |
| Ravi   | HR         | 70000  | 1         |
| Amit   | HR         | 60000  | 2         |
| Kavya  | IT         | 90000  | 1         |
| Arjun  | IT         | 85000  | 2         |
| Simran | IT         | 85000  | 2         |
| Dev    | Finance    | 75000  | 1         |

> 💡 Neha and Ravi are both rank **1** (tie). Next rank is **2** — no gap.
> Compare with `RANK()` where it jumped to 3.

**Use Case:** When you want **no gaps** in ranking sequence (e.g., salary grade levels, leaderboard tiers).

---

### 📊 Side-by-Side Comparison

Using just the HR department for clarity:

| name  | salary | ROW_NUMBER | RANK | DENSE_RANK |
|-------|--------|------------|------|------------|
| Neha  | 70000  | 1          | 1    | 1          |
| Ravi  | 70000  | 2          | 1    | 1          |
| Amit  | 60000  | 3          | 3    | 2          |

| Function | Ties get same rank? | Gaps in sequence? | Unique per row? |
|---|---|---|---|
| `ROW_NUMBER()` | ❌ No | ❌ No | ✅ Always unique |
| `RANK()` | ✅ Yes | ✅ Yes (skips) | ❌ Not unique |
| `DENSE_RANK()` | ✅ Yes | ❌ No (no gaps) | ❌ Not unique |

---

### 🧠 Quick Memory Trick

```
ROW_NUMBER  →  "Just count — no mercy for ties"         → 1, 2, 3, 4
RANK        →  "Fair tie, but gap after"                → 1, 1, 3, 4
DENSE_RANK  →  "Fair tie, no gap, stay close"           → 1, 1, 2, 3
```

---

### Without PARTITION BY

> If you omit `PARTITION BY`, the function treats the **entire table** as one single group.

```sql
SELECT
  name,
  salary,
  RANK() OVER (ORDER BY salary DESC) AS overall_rank
FROM employees;
```

> 💡 This gives a **global ranking** across all departments, not per-department.

---

*Made with ❤️ — SQL Complete Notes*