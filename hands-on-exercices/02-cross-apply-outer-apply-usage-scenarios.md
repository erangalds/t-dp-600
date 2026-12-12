# CROSS APPPLY and OUTER APPLY Usage Scenarios

In T-SQL, **`APPLY`** (`CROSS APPLY` and `OUTER APPLY`) lets you join a left-hand table to a **table-valued expression** (such as a table-valued function or a correlated subquery) that is evaluated **once for every row** of the left-hand table.

Think of `APPLY` as a **for-each loop** over the left table:

* **`CROSS APPLY`** acts like an **`INNER JOIN`**: if the right-hand expression returns **0 rows** for a left-hand row, that left-hand row is **dropped** from the output.
* **`OUTER APPLY`** acts like a **`LEFT OUTER JOIN`**: if the right-hand expression returns **0 rows** for a left-hand row, that left-hand row is **kept** in the output with `NULL`s in the right-hand columns.

---

### 1. Sample Data Tables

Suppose you have an **`Employees`** table and an **`Orders`** table:

**`Employees` Table**

| EmployeeID | EmployeeName | Department |
| --- | --- | --- |
| 1 | Alice | Sales |
| 2 | Bob | Sales |
| 3 | Charlie | Marketing |

**`Orders` Table**

| OrderID | EmployeeID | OrderDate | Amount |
| --- | --- | --- | --- |
| 101 | 1 | 2026-12-01 | $500 |
| 102 | 1 | 2026-12-03 | $900 |
| 103 | 1 | 2026-12-05 | $300 |
| 104 | 2 | 2026-12-02 | $750 |

*(Notice: **Alice** has 3 orders, **Bob** has 1 order, and **Charlie** has 0 orders.)*

---

### 2. Core Usage Scenario 1: Top-N Records Per Group (Correlated Subquery)

A standard `JOIN` cannot easily say *"Join each employee to ONLY their 2 most recent orders"* because you cannot reference `e.EmployeeID` inside a normal `JOIN` subquery's `WHERE` clause. `APPLY` solves this cleanly.

#### A. `CROSS APPLY` (Drops Employees with 0 Orders)

```sql
SELECT e.EmployeeID,
       e.EmployeeName,
       recent.OrderID,
       recent.OrderDate,
       recent.Amount
FROM Employees AS e
CROSS APPLY (
    SELECT TOP (2) o.OrderID, o.OrderDate, o.Amount
    FROM Orders AS o
    WHERE o.EmployeeID = e.EmployeeID   -- Correlated reference to left table!
    ORDER BY o.OrderDate DESC
) AS recent;

```

**Output (`CROSS APPLY`):**

| EmployeeID | EmployeeName | OrderID | OrderDate | Amount |
| --- | --- | --- | --- | --- |
| 1 | Alice | 103 | 2026-12-05 | $300 |
| 1 | Alice | 102 | 2026-12-03 | $900 |
| 2 | Bob | 104 | 2026-12-02 | $750 |

* **Alice** had 3 orders $\rightarrow$ `TOP (2)` kept her 2 most recent (`103`, `102`).
* **Bob** had 1 order $\rightarrow$ `TOP (2)` returned his 1 order (`104`).
* **Charlie** had 0 orders $\rightarrow$ **`CROSS APPLY` dropped Charlie completely.**

---

#### B. `OUTER APPLY` (Keeps Employees with 0 Orders)

Change just one keyword from `CROSS APPLY` to `OUTER APPLY`:

```sql
SELECT e.EmployeeID,
       e.EmployeeName,
       recent.OrderID,
       recent.OrderDate,
       recent.Amount
FROM Employees AS e
OUTER APPLY (
    SELECT TOP (2) o.OrderID, o.OrderDate, o.Amount
    FROM Orders AS o
    WHERE o.EmployeeID = e.EmployeeID
    ORDER BY o.OrderDate DESC
) AS recent;

```

**Output (`OUTER APPLY`):**

| EmployeeID | EmployeeName | OrderID | OrderDate | Amount |
| --- | --- | --- | --- | --- |
| 1 | Alice | 103 | 2026-12-05 | $300 |
| 1 | Alice | 102 | 2026-12-03 | $900 |
| 2 | Bob | 104 | 2026-12-02 | $750 |
| **3** | **Charlie** | **`NULL`** | **`NULL`** | **`NULL`** |

* **Charlie** is preserved in the output with `NULL` values for `OrderID`, `OrderDate`, and `Amount`—the exact behavior shown in Question 117 (`OUTER APPLY Dimension.GetDirectReports(e.[Employee Key])`).

---

### 3. Core Usage Scenario 2: Calling a Table-Valued Function (TVF) Per Row

In SQL, you cannot pass a column from a table into a Table-Valued Function inside a standard `INNER JOIN` or `LEFT JOIN` (writing `LEFT JOIN dbo.GetOrderHistory(e.EmployeeID)` throws a syntax error). `APPLY` is required whenever you pass column values into a TVF.

```sql
-- Valid with APPLY (Invalid with JOIN):
SELECT e.EmployeeName, fn.*
FROM Employees AS e
OUTER APPLY dbo.GetEmployeeDirectReports(e.EmployeeID) AS fn;

```

---

### 4. Core Usage Scenario 3: Splitting Delimited Strings or JSON Arrays (`STRING_SPLIT` / `OPENJSON`)

Built-in T-SQL functions like `STRING_SPLIT()` and `OPENJSON()` are table-valued functions. When a column contains comma-separated tags or JSON arrays, `APPLY` expands each row into multiple rows:

**`Products` Table**

| ProductID | ProductName | Tags |
| --- | --- | --- |
| 1 | Laptop | `electronics,work` |
| 2 | Desk | `NULL` |

```sql
SELECT p.ProductID,
       p.ProductName,
       s.value AS Tag
FROM Products AS p
OUTER APPLY STRING_SPLIT(p.Tags, ',') AS s;

```

**Output:**

| ProductID | ProductName | Tag |
| --- | --- | --- |
| 1 | Laptop | `electronics` |
| 1 | Laptop | `work` |
| 2 | Desk | `NULL` *(preserved because of `OUTER APPLY`; `CROSS APPLY` would drop Desk)* |

---

### 5. Core Usage Scenario 4: Reusing Computed Column Aliases in the Same `SELECT`

In standard T-SQL, you cannot define a calculated alias in `SELECT` and immediately reuse it in another `SELECT` expression or `WHERE` clause. `CROSS APPLY (VALUES (...))` lets you define intermediate calculations cleanly without repeating formulas:

```sql
SELECT o.OrderID,
       o.Amount,
       calc.TaxAmount,
       o.Amount + calc.TaxAmount AS TotalWithTax
FROM Orders AS o
CROSS APPLY (
    VALUES (o.Amount * 0.15)
) AS calc(TaxAmount)
WHERE calc.TaxAmount > 100;

```

---

### Quick Summary for DP-600

| Feature | `CROSS APPLY` | `OUTER APPLY` |
| --- | --- | --- |
| **Join Equivalent** | `INNER JOIN` | `LEFT OUTER JOIN` |
| **Right-Hand Input** | Table-valued function (TVF) or correlated subquery | Table-valued function (TVF) or correlated subquery |
| **When Right Side Returns 0 Rows** | Left row is **excluded** | Left row is **included** with `NULL`s |
| **Primary Use Cases** | Top-N per group (matching only), `STRING_SPLIT` / `OPENJSON` (non-empty), inline reusable expressions | Top-N per group (keep all parents), TVFs like `GetDirectReports` where 0 matches still need the parent row |

