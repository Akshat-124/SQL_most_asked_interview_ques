# 🎯 Top 15 SQL Interview Questions & Answers

A comprehensive, curated repository containing the **15 most frequently asked SQL interview questions**, organized by difficulty level (Freshers, Intermediate, and Advanced). 

This guide includes detailed explanations, SQL code examples, comparison tables, and execution order insights to help software engineers, data analysts, and database administrators ace their technical interviews.

---

## 📌 Table of Contents

- [🌱 Category 1: Freshers (Beginner Level)](#-category-1-freshers-beginner-level)
  - [1. Difference between DBMS and RDBMS](#1-difference-between-dbms-and-rdbms)
  - [2. Primary Key vs. Foreign Key](#2-primary-key-vs-foreign-key)
  - [3. SQL Constraints and Their Types](#3-sql-constraints-and-their-types)
  - [4. DDL vs. DML Commands](#4-ddl-vs-dml-commands)
  - [5. DELETE vs. TRUNCATE vs. DROP](#5-delete-vs-truncate-vs-drop)
- [⚡ Category 2: Intermediate Level](#-category-2-intermediate-level)
  - [6. GROUP BY vs. ORDER BY](#6-group-by-vs-order-by)
  - [7. WHERE vs. HAVING Clause](#7-where-vs-having-clause)
  - [8. Aggregate Functions](#8-aggregate-functions)
  - [9. Indexing and Clustered Indexing](#9-indexing-and-clustered-indexing)
  - [10. Database Normalization (1NF, 2NF, 3NF, BCNF)](#10-database-normalization-1nf-2nf-3nf-bcnf)
- [🚀 Category 3: Advanced Level (Experienced Professionals)](#-category-3-advanced-level-experienced-professionals)
  - [11. UNION vs. UNION ALL](#11-union-vs-union-all)
  - [12. How to Find the Second Highest Salary](#12-how-to-find-the-second-highest-salary)
  - [13. Database Views](#13-database-views)
  - [14. Convert Text to Date Format](#14-convert-text-to-date-format)
  - [15. Database Triggers](#15-database-triggers)
- [💡 Quick SQL Query Execution Order](#-quick-sql-query-execution-order)
- [❓ Summary: All 15 Questions Only](#-summary-all-15-questions-only)

---

## 🌱 Category 1: Freshers (Beginner Level)

### 1. Difference between DBMS and RDBMS

- **DBMS (Database Management System):** Stores data as individual files or hierarchical trees. It does not enforce relationships between datasets, leading to data redundancy and slower complex retrieval.
- **RDBMS (Relational Database Management System):** Stores data in tabular formats (rows and columns) with predefined relationships between tables using keys (Primary/Foreign). It enforces ACID properties and normalization.

#### 📊 Comparison Table
| Feature | DBMS | RDBMS |
| :--- | :--- | :--- |
| **Data Storage** | Files, XML, or Tree structure | Tabular (Tables with Rows & Columns) |
| **Relationships** | No relational mapping between files | Established via Primary and Foreign Keys |
| **Data Redundancy** | High | Minimal (reduced via Normalization) |
| **Data Integrity & ACID** | Not strictly enforced | Strictly enforced |
| **Examples** | XML, File System, MS Access (basic) | MySQL, PostgreSQL, Oracle, SQL Server |

---

### 2. Primary Key vs. Foreign Key

- **Primary Key (PK):** A column (or set of columns) that uniquely identifies each row in a database table. It cannot contain `NULL` values and must be unique.
- **Foreign Key (FK):** A column (or set of columns) in one table that references the Primary Key of another table, creating a parent-child relationship and ensuring referential integrity.

```sql
-- Creating Parent Table
CREATE TABLE Departments (
    dept_id INT PRIMARY KEY, -- Primary Key
    dept_name VARCHAR(50) NOT NULL
);

-- Creating Child Table
CREATE TABLE Employees (
    emp_id INT PRIMARY KEY,  -- Primary Key
    emp_name VARCHAR(50) NOT NULL,
    dept_id INT,
    FOREIGN KEY (dept_id) REFERENCES Departments(dept_id) -- Foreign Key
);
```

---

### 3. SQL Constraints and Their Types

Constraints are rules applied to table columns to enforce data accuracy, integrity, and reliability.

1. **`NOT NULL`**: Prevents insertion of `NULL` or missing values into a column.
2. **`UNIQUE`**: Guarantees that all values in a column are distinct from one another.
3. **`PRIMARY KEY`**: Combination of `NOT NULL` and `UNIQUE`. Uniquely identifies each row.
4. **`FOREIGN KEY`**: Maintains referential integrity between linked tables.
5. **`CHECK`**: Enforces a specific logical condition on values before allowing insertion/update.
6. **`DEFAULT`**: Supplies an automatic fallback value if no value is provided during insertion.

```sql
CREATE TABLE Products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(100) NOT NULL,
    sku_code VARCHAR(50) UNIQUE,
    price DECIMAL(10,2) CHECK (price > 0),
    stock_quantity INT DEFAULT 0
);
```

---

### 4. DDL vs. DML Commands

- **DDL (Data Definition Language):** Defines, creates, or alters the database structure and schema objects. Changes are auto-committed.
- **DML (Data Manipulation Language):** Deals with manipulating and querying the actual data stored inside the tables. Changes can be managed using transactions (`COMMIT` / `ROLLBACK`).

#### 📊 Comparison Table
| Feature | DDL (Data Definition Language) | DML (Data Manipulation Language) |
| :--- | :--- | :--- |
| **Purpose** | Defines schema and structure | Manipulates records/data |
| **Commands** | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` | `INSERT`, `UPDATE`, `DELETE`, `SELECT` |
| **Auto-Commit** | Yes (Permanent immediately) | No (Can be rolled back if in a transaction) |
| **Scope** | Whole table structure | Specific rows or dataset |

---

### 5. DELETE vs. TRUNCATE vs. DROP

| Command | Type | Action | Rollbackable? | Speed | Structure Preserved? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`DELETE`** | DML | Removes specific rows based on `WHERE` clause. Fires triggers. | Yes | Slower (logs row by row) | Yes |
| **`TRUNCATE`** | DDL | Removes ALL rows from a table instantly. Resets identity seed. | No (DB dependent) | Fast (deallocates pages) | Yes |
| **`DROP`** | DDL | Completely deletes table data AND table structure from database. | No | Fast | No |

```sql
-- DELETE: Remove specific employee
DELETE FROM Employees WHERE emp_id = 101;

-- TRUNCATE: Wipe all data, keep structure
TRUNCATE TABLE Employees;

-- DROP: Destroy table completely
DROP TABLE Employees;
```

---

## ⚡ Category 2: Intermediate Level

### 6. GROUP BY vs. ORDER BY

- **`GROUP BY`**: Groups rows that have identical values into summary rows. It is used alongside aggregate functions like `COUNT()`, `SUM()`, `AVG()`.
- **`ORDER BY`**: Sorts the resulting dataset in either ascending (`ASC`, default) or descending (`DESC`) order based on one or more columns.

```sql
SELECT dept_id, AVG(salary) AS avg_salary
FROM Employees
GROUP BY dept_id         -- Groups records by department
ORDER BY avg_salary DESC; -- Sorts aggregated results high to low
```

---

### 7. WHERE vs. HAVING Clause

- **`WHERE`**: Filters rows **before** any grouping or aggregation takes place. Cannot contain aggregate functions directly.
- **`HAVING`**: Filters groups or aggregated results **after** the `GROUP BY` operation has executed.

```sql
SELECT dept_id, COUNT(emp_id) AS total_employees
FROM Employees
WHERE salary > 50000       -- Filters individual rows first
GROUP BY dept_id
HAVING COUNT(emp_id) > 5;  -- Filters aggregated groups next
```

---

### 8. Aggregate Functions

Aggregate functions operate on a collection of values across multiple rows and return a single scalar summary value.

| Function | Description | Example SQL |
| :--- | :--- | :--- |
| **`COUNT()`** | Returns total number of rows/non-null entries | `SELECT COUNT(*) FROM Employees;` |
| **`SUM()`** | Calculates total sum of numeric column | `SELECT SUM(salary) FROM Employees;` |
| **`AVG()`** | Calculates mean value of numeric column | `SELECT AVG(salary) FROM Employees;` |
| **`MIN()`** | Finds smallest value | `SELECT MIN(hire_date) FROM Employees;` |
| **`MAX()`** | Finds largest value | `SELECT MAX(salary) FROM Employees;` |

---

### 9. Indexing and Clustered Indexing

An **Index** is a data structure (typically a B-Tree) created on table columns to accelerate search and query performance by reducing full-table scans.

- **Clustered Index:** Physically reorganizes the actual data rows in the table on disk based on the key values. A table can have **only ONE** Clustered Index (typically automatically created on the Primary Key).
- **Non-Clustered Index:** Creates a separate logical index structure containing index key values and pointers (RID or primary key) to the physical data rows. A table can have **multiple** Non-Clustered Indexes.

```sql
-- Creating a Non-Clustered Index on frequently searched column
CREATE INDEX idx_emp_email ON Employees(email);
```

---

### 10. Database Normalization (1NF, 2NF, 3NF, BCNF)

Normalization is the technique of organizing database schemas to eliminate data redundancy and anomaly risks (Insertion, Update, Deletion anomalies).

1. **1NF (First Normal Form):** Ensures column values are **atomic** (indivisible) and each record is unique (no repeating groups).
2. **2NF (Second Normal Form):** Must be in 1NF **AND** eliminate Partial Dependencies (every non-key attribute must fully depend on the complete Primary Key).
3. **3NF (Third Normal Form):** Must be in 2NF **AND** eliminate Transitive Dependencies (non-key columns must not depend on other non-key columns).
4. **BCNF (Boyce-Codd Normal Form):** A stricter version of 3NF where for every functional dependency $X \rightarrow Y$, $X$ must be a Super Key.

---

## 🚀 Category 3: Advanced Level (Experienced Professionals)

### 11. UNION vs. UNION ALL

Both operators combine the result sets of two or more `SELECT` queries into a single output.

- **`UNION`**: Combines result sets and **removes duplicate rows** by applying a distinct filter. (Requires extra sorting overhead).
- **`UNION ALL`**: Combines result sets and **retains all duplicate rows**. Fast and high performance.

```sql
-- UNION (Removes duplicates)
SELECT city FROM Customers
UNION
SELECT city FROM Suppliers;

-- UNION ALL (Preserves duplicates, faster)
SELECT city FROM Customers
UNION ALL
SELECT city FROM Suppliers;
```

---

### 12. How to Find the Second Highest Salary

There are multiple standard ways to solve this classic interview question:

#### Approach 1: Subquery with `MAX()`
```sql
SELECT MAX(salary) AS SecondHighestSalary
FROM Employees
WHERE salary < (SELECT MAX(salary) FROM Employees);
```

#### Approach 2: Window Function `DENSE_RANK()` (Recommended)
```sql
WITH RankedSalaries AS (
    SELECT salary,
           DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM Employees
)
SELECT salary AS SecondHighestSalary
FROM RankedSalaries
WHERE rnk = 2;
```

#### Approach 3: `LIMIT` & `OFFSET` (MySQL/PostgreSQL)
```sql
SELECT DISTINCT salary
FROM Employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

---

### 13. Database Views

A **View** is a virtual table defined by an underlying SQL `SELECT` query. It does not store actual data on disk (unless materialized); instead, it dynamically retrieves data when queried.

#### Benefits of Views:
1. **Security:** Restricts direct column/row access without altering underlying tables.
2. **Simplicity:** Encapsulates complex joins and aggregations into a simple query interface.
3. **Consistency:** Centralizes business query logic.

```sql
-- Creating a view
CREATE VIEW vw_HighEarners AS
SELECT emp_id, emp_name, salary
FROM Employees
WHERE salary > 75000;

-- Querying the view
SELECT * FROM vw_HighEarners;
```

---

### 14. Convert Text to Date Format

Strings imported into databases often come formatted as text (e.g., `'31-12-2023'`). SQL provides functions to parse strings into proper `DATE` or `DATETIME` data types.

```sql
-- MySQL: STR_TO_DATE(string, format)
SELECT STR_TO_DATE('23-07-2026', '%d-%m-%Y') AS formatted_date;

-- PostgreSQL: TO_DATE(string, format)
SELECT TO_DATE('2026-07-23', 'YYYY-MM-DD') AS formatted_date;

-- SQL Server: CAST or CONVERT
SELECT CONVERT(DATETIME, '2026-07-23', 120) AS formatted_date;
```

---

### 15. Database Triggers

A **Trigger** is a procedural block of SQL code stored in the database that automatically executes (fires) in response to specified Data Modification Events (`INSERT`, `UPDATE`, or `DELETE`) on a specified table.

#### Common Use Cases:
- Automated Audit Logging
- Stock Inventory Auto-deduction upon sales
- Enforcing complex domain business rules

```sql
-- Example Trigger: Audit log on salary update
CREATE TRIGGER trg_AuditSalaryUpdate
AFTER UPDATE ON Employees
FOR EACH ROW
BEGIN
    IF OLD.salary <> NEW.salary THEN
        INSERT INTO AuditLog (emp_id, old_salary, new_salary, change_date)
        VALUES (NEW.emp_id, OLD.salary, NEW.salary, NOW());
    END IF;
END;
```

---

## 💡 Quick SQL Query Execution Order

When writing SQL queries, understanding the order of execution is crucial for optimization and debugging:

```text
1. FROM / JOIN     --> Identify and combine source tables
2. WHERE           --> Filter individual base rows
3. GROUP BY        --> Aggregate data into groups
4. HAVING          --> Filter aggregated groups
5. SELECT          --> Evaluate expressions & projections
6. DISTINCT        --> Remove duplicates
7. ORDER BY        --> Sort final result set
8. LIMIT / OFFSET  --> Paginate output records
```

---

## ❓ Summary: All 15 Questions Only

Here is the quick list of all 15 interview questions for rapid self-testing:

1. **What is the difference between DBMS and RDBMS?**
2. **What is the difference between a Primary Key and a Foreign Key?**
3. **What are SQL Constraints and what are their common types?**
4. **What is the difference between DDL and DML commands?**
5. **What is the difference between DELETE, TRUNCATE, and DROP?**
6. **What is the difference between GROUP BY and ORDER BY?**
7. **What is the difference between WHERE and HAVING clauses?**
8. **What are SQL Aggregate Functions and how are they used?**
9. **What is Indexing, and what is the difference between Clustered and Non-Clustered Indexes?**
10. **What is Database Normalization (1NF, 2NF, 3NF, BCNF)?**
11. **What is the difference between UNION and UNION ALL?**
12. **How do you find the Second Highest Salary in SQL?**
13. **What is a Database View, and what are its primary benefits?**
14. **How do you convert Text/String data into Date format in SQL?**
15. **What are Database Triggers, and what are their typical use cases?**

---

## 📄 License & Sharing
Feel free to star ⭐️, fork, and use this guide for your interview preparation or study group!
