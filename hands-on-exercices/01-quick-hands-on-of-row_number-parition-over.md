### Part 1: The Theory — Why These 4 Components Exist in T-SQL

In standard SQL, filtering and grouping are traditionally handled by `GROUP BY` and `HAVING`. However, `GROUP BY` has a major limitation: **it collapses multiple rows into a single summary row**, destroying individual column details (such as the specific `CustomerName` or `PostalCode` tied to the latest timestamp).

To solve problems like *"keep the entire row with the latest date per customer"* without losing row-level detail, T-SQL combines **Window Functions** with **Common Table Expressions (CTEs)**.

---

#### 1. `ROW_NUMBER()` (The Row-Level Counter)

* **What it is:** A window ranking function that assigns a unique, sequential integer (`1, 2, 3, 4...`) to each row in a result set.
* **Why it exists in T-SQL:** Standard aggregate functions (`MAX()`, `SUM()`, `COUNT()`) squish rows together. `ROW_NUMBER()` lets you evaluate rows relative to one another **while keeping every individual row and its columns intact**. Even if two rows have identical values (a tie), `ROW_NUMBER()` guarantees distinct sequential numbers (`1` and `2`), making it ideal for picking a single winner.

##### Runnable Mini-Examples for `ROW_NUMBER()`

**Mini-Example 1A: Tie-Breaking Behavior (`ROW_NUMBER()` vs. `RANK()`)**

* **Setup & Data:**

```sql
CREATE TABLE dbo.TieDemo (
    OrderID INT,
    OrderTime TIME(0)
);

INSERT INTO dbo.TieDemo VALUES
(101, '10:00:00'),
(102, '10:00:00'), -- Exact same timestamp as 101
(103, '10:05:00');

```

* **Query & Behavior:**

```sql
SELECT 
    OrderID,
    OrderTime,
    ROW_NUMBER() OVER (ORDER BY OrderTime) AS RowNum, -- Assigns 1, 2, 3 (no ties)
    RANK() OVER (ORDER BY OrderTime)       AS RankNum -- Assigns 1, 1, 3 (ties share rank)
FROM dbo.TieDemo;

```

**Mini-Example 1B: Keeping Detail Columns vs. `GROUP BY` Collapsing Them**

Show why you cannot use GROUP BY to solve "get the full row for the latest record," whereas ROW_NUMBER() solves it cleanly.

* **Setup & Data:**

```sql
CREATE TABLE dbo.CityLog (
    CustomerID INT,
    City VARCHAR(30),
    UpdatedAt DATE
);

INSERT INTO dbo.CityLog VALUES
(1, 'Colombo', '2026-01-01'),
(1, 'Kandy',   '2026-06-01');

```

* **Query & Behavior:**

```sql
-- What happends if we try to put the City in to the query. 

SELECT CustomerID, City, MAX(UpdatedAt) AS LatestDate
FROM dbo.CityLog
GROUP BY CustomerID;

-- Result: T-SQL Error (Msg 8120) — Column 'dbo.CityLog.City' is invalid in the select list because it is not contained in either an aggregate function or the GROUP BY clause.

-- Why: Because GROUP BY CustomerID squashes both rows for Customer 1 into a single output row, SQL doesn't know whether to display 'Colombo' or 'Kandy' in that single row.

-- What will happen if we put the City into the GROUP By section 

SELECT CustomerID, City, MAX(UpdatedAt) AS LatestDate
FROM dbo.CityLog
GROUP BY CustomerID, City;

-- Outputs
-- CustomerID City LatestDate
-- 1 Colombo, 2026-01-01
-- 1 Kandy, 2026-06-01

-- Why it fails the goal: Adding City to GROUP BY forces SQL to create separate groups for (1, Colombo) and (1, Kandy)—so you still get both rows back instead of isolating only the latest record (Kandy).

-- GROUP BY loses 'City' (cannot select City without adding it to GROUP BY):
SELECT CustomerID, MAX(UpdatedAt) AS LatestDate
FROM dbo.CityLog
GROUP BY CustomerID;

-- ROW_NUMBER() preserves 'City' on every row while numbering them:
SELECT 
    CustomerID,
    City,
    UpdatedAt,
    ROW_NUMBER() OVER (PARTITION BY CustomerID ORDER BY UpdatedAt DESC) AS RowNum
FROM dbo.CityLog;

-- Outpus
-- CustomerID City LatestDate
-- 1 Colombo, 2026-01-01, 1 --> Row Numbers added as the last column
-- 1 Kandy, 2026-06-01, 2 --> Row Numbers added as the last column

-- What this demonstrates: Even without GROUP BY, PARTITION BY CustomerID groups the numbering per customer while keeping City attached to its exact matching date. Wrapping this in a CTE and filtering WHERE RowNum = 1 gives you (1, 'Kandy', '2026-06-01')—something GROUP BY alone cannot do without a self-join.
```

**Mini-Example 1C: Generating Sequential Line Numbers for Exports**

* **Setup & Data:**

```sql
CREATE TABLE dbo.CatalogItems (
    SKU VARCHAR(10),
    ProductName VARCHAR(30)
);

INSERT INTO dbo.CatalogItems VALUES
('P-900', 'Laptop'),
('P-100', 'Monitor'),
('P-450', 'Keyboard');

```

* **Query & Behavior:**

```sql
SELECT 
    ROW_NUMBER() OVER (ORDER BY SKU ASC) AS LineNo,
    SKU,
    ProductName
FROM dbo.CatalogItems;

```

---

#### 2. `OVER (PARTITION BY ... ORDER BY ...)` (The Window Definition)

* **What it is:** The `OVER()` clause defines the "window" (subset of rows) that `ROW_NUMBER()` looks at when assigning numbers:
* **`PARTITION BY <column>`:** Splits the dataset into logical buckets based on the column value. Every time the partition value changes, the row counter **resets back to `1`**. *(If omitted, the entire table is treated as one single partition.)*
* **`ORDER BY <column> [ASC|DESC]`:** Determines the sequence in which rows inside each partition receive their numbers (`1` goes to the first row in that sort order).


* **Why it exists in T-SQL:** Without `OVER()`, `ROW_NUMBER()` wouldn't know *where* to start counting from `1` or *which* row deserves to be `#1`. `PARTITION BY` gives you `GROUP BY`-style isolation without collapsing rows, while `ORDER BY` lets you control priority (e.g., newest timestamp first via `DESC`, or lowest price first via `ASC`).

##### Runnable Mini-Examples for `OVER (PARTITION BY ... ORDER BY ...)`

**Mini-Example 2A: Single-Column Partition (Resetting per Country)**

* **Setup & Data:**

```sql
CREATE TABLE dbo.CountrySales (
    Country VARCHAR(20),
    RepName VARCHAR(20),
    Sales INT
);

INSERT INTO dbo.CountrySales VALUES
('Sri Lanka', 'Nimal',  5000),
('Sri Lanka', 'Kasun',  8000),
('Singapore', 'Wei',    9500),
('Singapore', 'Rachel', 7200);

```

* **Query & Behavior:**

```sql
SELECT 
    Country,
    RepName,
    Sales,
    ROW_NUMBER() OVER (PARTITION BY Country ORDER BY Sales DESC) AS CountryRank
FROM dbo.CountrySales;
-- Kasun = 1, Nimal = 2 (Sri Lanka); Wei = 1, Rachel = 2 (Singapore)

```

**Mini-Example 2B: Multi-Column Partition (Resetting per Year + Month)**

* **Setup & Data:**

```sql
CREATE TABLE dbo.MonthlyInvoices (
    InvYear INT,
    InvMonth INT,
    InvoiceID VARCHAR(10),
    Amount INT
);

INSERT INTO dbo.MonthlyInvoices VALUES
(2026, 1, 'INV-01', 300),
(2026, 1, 'INV-02', 900),
(2026, 2, 'INV-03', 450),
(2026, 2, 'INV-04', 700);

```

* **Query & Behavior:**

```sql
SELECT 
    InvYear,
    InvMonth,
    InvoiceID,
    Amount,
    ROW_NUMBER() OVER (PARTITION BY InvYear, InvMonth ORDER BY Amount DESC) AS MonthRank
FROM dbo.MonthlyInvoices;
-- Resets back to 1 whenever either InvYear or InvMonth changes

-- Outputs
-- InvYear  InvMonth  InvoiceID  Amount  MonthRank
-- 2026     1         INV-02     900     1 --> Highest amount in (2026, 1) partition
-- 2026     1         INV-01     300     2 --> Second highest in (2026, 1) partition
-- 2026     2         INV-04     700     1 --> Resets to 1 for (2026, 2) partition (highest amount)
-- 2026     2         INV-03     450     2 --> Second highest in (2026, 2) partition

```

**Mini-Example 2C: Multi-Column `ORDER BY` Tie-Breaker**

* **Setup & Data:**

```sql
CREATE TABLE dbo.AuditEvents (
    AuditID INT,
    CustomerID INT,
    UpdatedAt DATETIME2(0),
    Status VARCHAR(20)
);

INSERT INTO dbo.AuditEvents VALUES
(1, 50, '2026-05-10 12:00:00', 'Pending'),
(2, 50, '2026-05-10 12:00:00', 'Approved'); -- Same timestamp, higher AuditID

```

* **Query & Behavior:**

```sql
SELECT 
    AuditID,
    CustomerID,
    UpdatedAt,
    Status,
    ROW_NUMBER() OVER (
        PARTITION BY CustomerID 
        ORDER BY UpdatedAt DESC, AuditID DESC
    ) AS PriorityRank
FROM dbo.AuditEvents;
-- AuditID 2 gets PriorityRank = 1 deterministically

-- Outputs
-- AuditID  CustomerID  UpdatedAt            Status    PriorityRank
-- 2        50          2026-05-10 12:00:00  Approved  1 --> Same UpdatedAt tie broken by higher AuditID (2 > 1)
-- 1        50          2026-05-10 12:00:00  Pending   2 --> Lower AuditID gets PriorityRank = 2
```

---

#### 3. All Ways to Use the `OVER()` Clause (With & Without `PARTITION BY`)

* **What it is:** `PARTITION BY` is completely optional inside `OVER()`. The full syntax of `OVER()` supports **three optional sub-clauses**, and depending on the window function used, `OVER()` can even be left completely empty:
```sql
<Window_Function>() OVER (
    [PARTITION BY <column_list>]
    [ORDER BY <column_list> [ASC|DESC]]
    [ROWS | RANGE BETWEEN <start_boundary> AND <end_boundary>]
)

```


* **Why it exists in T-SQL:** Different analytical problems require different window scopes—sometimes you want a grand total across the entire table (empty `OVER()`), sometimes a cumulative running total over time (`ORDER BY` only), sometimes a group subtotal alongside detail rows (`PARTITION BY` only), and sometimes a sliding moving average (`ROWS BETWEEN`).

##### Runnable Mini-Examples for `OVER()` Variations

**Shared Setup & Data for 3A & 3B:**

```sql
CREATE TABLE dbo.DailyRevenue (
    OrderDate DATE,
    ProductName VARCHAR(20),
    DailySales DECIMAL(10,2)
);

INSERT INTO dbo.DailyRevenue VALUES
('2026-06-01', 'Laptop',  1000.00),
('2026-06-02', 'Monitor',  500.00),
('2026-06-03', 'Keyboard', 300.00),
('2026-06-04', 'Mouse',    200.00);

```

**Mini-Example 3A: Empty `OVER()` — Grand Totals & Percentage of Whole**

* **Query & Behavior:**

```sql
SELECT 
    ProductName,
    DailySales,
    SUM(DailySales) OVER () AS GrandTotal,
    CAST(DailySales * 100.0 / SUM(DailySales) OVER () AS DECIMAL(5,2)) AS PctOfTotal
FROM dbo.DailyRevenue;
-- Stamps 2000.00 on every row so you can compute % share without a subquery

```

**Mini-Example 3B: `OVER (ORDER BY ...)` Only — Cumulative Running Totals & Sliding Moving Averages**

* **Query & Behavior:**

```sql
SELECT 
    OrderDate,
    DailySales,
    SUM(DailySales) OVER (ORDER BY OrderDate ASC) AS RunningTotal,
    AVG(DailySales) OVER (
        ORDER BY OrderDate ASC
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) AS MovingAvg3Day
FROM dbo.DailyRevenue;
-- RunningTotal accumulates 1000 -> 1500 -> 1800 -> 2000
-- MovingAvg3Day averages the current row + up to 2 preceding rows

```

**Mini-Example 3C: `OVER (PARTITION BY ...)` Only — Group Subtotals Without `ORDER BY**`

* **Setup & Data:**

```sql
CREATE TABLE dbo.DeptPay (
    Department VARCHAR(20),
    EmpName VARCHAR(20),
    Salary INT
);

INSERT INTO dbo.DeptPay VALUES
('IT', 'Nimal', 100000),
('IT', 'Kasun', 140000),
('HR', 'Amaya',  80000),
('HR', 'Ruwan',  90000);

```

* **Query & Behavior:**

```sql
SELECT 
    Department,
    EmpName,
    Salary,
    AVG(Salary) OVER (PARTITION BY Department) AS DeptAvgSalary,
    Salary - AVG(Salary) OVER (PARTITION BY Department) AS DiffFromDeptAvg
FROM dbo.DeptPay;
-- IT average = 120000, HR average = 85000, shown alongside every individual employee

```

##### Quick Reference: Which Functions Require Which `OVER()` Clauses?

| Function Category | Examples | `PARTITION BY` | `ORDER BY` | Frame (`ROWS`/`RANGE`) |
| --- | --- | --- | --- | --- |
| **Aggregate Window Functions** | `SUM()`, `AVG()`, `COUNT()`, `MIN()`, `MAX()` | Optional | Optional *(creates running total if added)* | Optional |
| **Ranking Functions** | `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `NTILE(n)` | Optional | **Mandatory** | Not allowed |
| **Offset / Analytic Functions** | `LAG()`, `LEAD()`, `FIRST_VALUE()`, `LAST_VALUE()` | Optional | **Mandatory** | Allowed for `FIRST_VALUE`/`LAST_VALUE`; not allowed for `LAG`/`LEAD` |

---

#### 4. The Column Alias `x` (or `rn`)

* **What it is:** Writing `x = ROW_NUMBER() OVER (...)` is T-SQL's alternative syntax for `ROW_NUMBER() OVER (...) AS x`. It gives the calculated row number a column name.
* **Why it exists in T-SQL:** A window function produces a dynamically computed value for each row. Naming it `x` (or `rn`) materializes that calculation as a named column in the output so an outer query can reference and filter on it.

##### Runnable Mini-Examples for Alias Syntax

* **Shared Setup & Data for 4A, 4B, 4C:**

```sql
CREATE TABLE dbo.Scores (
    Player VARCHAR(20),
    Points INT
);

INSERT INTO dbo.Scores VALUES ('Amal', 95), ('Bimal', 88);

```

* **Mini-Example 4A: Prefix Equals Syntax (Used in the DP-600 Exam Question)**

```sql
SELECT Player, Points, x = ROW_NUMBER() OVER (ORDER BY Points DESC)
FROM dbo.Scores;

```

* **Mini-Example 4B: Standard ANSI `AS` Syntax (Identical Execution Plan & Output)**

```sql
SELECT Player, Points, ROW_NUMBER() OVER (ORDER BY Points DESC) AS x
FROM dbo.Scores;

```

* **Mini-Example 4C: Descriptive Production Naming (`rn` / `RowNum`)**

```sql
SELECT Player, Points, ROW_NUMBER() OVER (ORDER BY Points DESC) AS RowNum
FROM dbo.Scores;

```

---

#### 5. Common Table Expression — `WITH <Name> AS (...)` (The Logical Execution Workaround)

* **What it is:** A temporary, named result set defined at the top of a query that exists only for the duration of that single statement.
* **Why it exists in T-SQL:** Remember T-SQL's strict logical query processing order:

$$\text{FROM} \rightarrow \text{WHERE} \rightarrow \text{GROUP BY} \rightarrow \text{HAVING} \rightarrow \mathbf{\text{SELECT}} \rightarrow \text{ORDER BY}$$

Window functions (`ROW_NUMBER()`) are evaluated during the **`SELECT`** phase—which happens **after** `WHERE` has already finished running. Because of this, writing `WHERE ROW_NUMBER() OVER (...) = 1` or `WHERE x = 1` in the same query block throws an error. Wrapping the `SELECT` inside a CTE forces T-SQL to finish calculating `x` first, exposing `x` as an ordinary column to the outer query's `WHERE` clause.

##### Runnable Mini-Examples for the CTE Wrapper

* **Shared Setup & Data for 5A, 5B, 5C:**

```sql
CREATE TABLE dbo.StageUsers (
    UserID INT,
    Email VARCHAR(50),
    ModifiedDate DATE
);

INSERT INTO dbo.StageUsers VALUES
(1, 'old@domain.com', '2026-01-01'),
(1, 'new@domain.com', '2026-05-01');

```

* **Mini-Example 5A: Direct Filter in `WHERE` (Fails with T-SQL Error)**

```sql
-- Running this throws: Msg 207, Invalid column name 'x'
SELECT UserID, Email, x = ROW_NUMBER() OVER (PARTITION BY UserID ORDER BY ModifiedDate DESC)
FROM dbo.StageUsers
WHERE x = 1;

```

* **Mini-Example 5B: Wrapping in a CTE (Succeeds Cleanly)**

```sql
WITH LatestUserCTE AS (
    SELECT 
        UserID, 
        Email, 
        x = ROW_NUMBER() OVER (PARTITION BY UserID ORDER BY ModifiedDate DESC)
    FROM dbo.StageUsers
)
SELECT UserID, Email
FROM LatestUserCTE
WHERE x = 1;

```

* **Mini-Example 5C: Derived Subquery Alternative (Same Logical Execution, Harder to Read)**

```sql
SELECT UserID, Email
FROM (
    SELECT 
        UserID, 
        Email, 
        x = ROW_NUMBER() OVER (PARTITION BY UserID ORDER BY ModifiedDate DESC)
    FROM dbo.StageUsers
) AS DerivedTable
WHERE x = 1;

```

---

### Part 2: 5 End-to-End Practical T-SQL Examples (Fabric Warehouse Ready)

#### Example 1: Deduplicating CRM Updates (Latest Record per Customer)

* **Question:** Return only the most recent address record for each customer.
* **Table & Data:**

```sql
CREATE TABLE dbo.CustomerUpdates (
    CustomerID INT,
    CustomerName VARCHAR(50),
    City VARCHAR(50),
    UpdatedAt DATETIME2(0)
);

INSERT INTO dbo.CustomerUpdates VALUES
(101, 'Alice', 'Colombo', '2026-01-10 09:00:00'),
(101, 'Alice', 'Kandy',   '2026-03-15 14:30:00'), -- Latest for 101
(102, 'Bob',   'Galle',   '2026-02-01 11:00:00'); -- Latest for 102

```

* **Answer Query:**

```sql
WITH RankedCustomers AS (
    SELECT 
        CustomerID,
        CustomerName,
        City,
        UpdatedAt,
        x = ROW_NUMBER() OVER (PARTITION BY CustomerID ORDER BY UpdatedAt DESC)
    FROM dbo.CustomerUpdates
)
SELECT CustomerID, CustomerName, City, UpdatedAt
FROM RankedCustomers
WHERE x = 1;

```

* **Why it works:** `PARTITION BY CustomerID` restarts numbering at `1` for Alice and `1` for Bob. `ORDER BY UpdatedAt DESC` puts Alice's March 15 row first (`x = 1`) and January 10 second (`x = 2`). The CTE materializes `x` so `WHERE x = 1` can keep only the newest row per customer.

---

#### Example 2: First Purchase Date per Customer (Earliest Record)

* **Question:** Find the very first order placed by each customer.
* **Table & Data:**

```sql
CREATE TABLE dbo.Orders (
    OrderID INT,
    CustomerID INT,
    OrderDate DATE,
    Amount DECIMAL(10,2)
);

INSERT INTO dbo.Orders VALUES
(5001, 10, '2026-01-05', 120.00), -- First for 10
(5002, 10, '2026-02-18', 340.00),
(5003, 20, '2026-01-12', 85.00),  -- First for 20
(5004, 20, '2026-04-01', 210.00);

```

* **Answer Query:**

```sql
WITH FirstOrders AS (
    SELECT 
        OrderID,
        CustomerID,
        OrderDate,
        Amount,
        ROW_NUMBER() OVER (PARTITION BY CustomerID ORDER BY OrderDate ASC) AS rn
    FROM dbo.Orders
)
SELECT OrderID, CustomerID, OrderDate, Amount
FROM FirstOrders
WHERE rn = 1;

```

* **Why it works:** Switching to `ORDER BY OrderDate ASC` puts the oldest date at `rn = 1` inside each customer's partition.

---

#### Example 3: Top 2 Highest-Paid Employees per Department (Top-N per Group)

* **Question:** Return the top 2 highest-earning employees in every department.
* **Table & Data:**

```sql
CREATE TABLE dbo.Employees (
    EmpName VARCHAR(50),
    Department VARCHAR(30),
    Salary INT
);

INSERT INTO dbo.Employees VALUES
('Nimal',  'Engineering', 180000),
('Kasun',  'Engineering', 210000),
('Dilani', 'Engineering', 150000),
('Amaya',  'Sales',       140000),
('Ruwan',  'Sales',       165000),
('Saman',  'Sales',       120000);

```

* **Answer Query:**

```sql
WITH DeptSalaryRank AS (
    SELECT 
        EmpName,
        Department,
        Salary,
        x = ROW_NUMBER() OVER (PARTITION BY Department ORDER BY Salary DESC)
    FROM dbo.Employees
)
SELECT Department, EmpName, Salary
FROM DeptSalaryRank
WHERE x <= 2;

```

* **Why it works:** `PARTITION BY Department` creates separate rankings for Engineering and Sales. Filtering `WHERE x <= 2` in the outer query grabs both `#1` and `#2` in each department.

---

#### Example 4: Removing Exact Duplicate Rows Loaded Twice

* **Question:** A staging table accidentally ingested duplicate sensor readings with the exact same `SensorID` and `ReadingTime`. Keep only one copy of each unique `(SensorID, ReadingTime)` pair.
* **Table & Data:**

```sql
CREATE TABLE dbo.SensorStaging (
    SensorID VARCHAR(10),
    ReadingTime DATETIME2(0),
    Temperature DECIMAL(5,2)
);

INSERT INTO dbo.SensorStaging VALUES
('S1', '2026-05-01 08:00:00', 28.5),
('S1', '2026-05-01 08:00:00', 28.5), -- Duplicate
('S1', '2026-05-01 09:00:00', 29.1),
('S2', '2026-05-01 08:00:00', 30.0);

```

* **Answer Query:**

```sql
WITH CleanReadings AS (
    SELECT 
        SensorID,
        ReadingTime,
        Temperature,
        x = ROW_NUMBER() OVER (PARTITION BY SensorID, ReadingTime ORDER BY ReadingTime)
    FROM dbo.SensorStaging
)
SELECT SensorID, ReadingTime, Temperature
FROM CleanReadings
WHERE x = 1;

```

* **Why it works:** You can partition by **multiple columns** (`PARTITION BY SensorID, ReadingTime`). Identical pairs land in the same bucket and get numbered `1` and `2`, so `WHERE x = 1` strips out the duplicate.

---

#### Example 5: Overall Table Ranking (Omitting `PARTITION BY`)

* **Question:** Return the 3 largest sales transactions across the entire company, regardless of region.
* **Table & Data:**

```sql
CREATE TABLE dbo.RegionalSales (
    SaleID INT,
    Region VARCHAR(20),
    Revenue DECIMAL(10,2)
);

INSERT INTO dbo.RegionalSales VALUES
(1, 'North', 4500.00),
(2, 'South', 9200.00),
(3, 'East',  7800.00),
(4, 'West',  8900.00);

```

* **Answer Query:**

```sql
WITH CompanyTopSales AS (
    SELECT 
        SaleID,
        Region,
        Revenue,
        x = ROW_NUMBER() OVER (ORDER BY Revenue DESC)
    FROM dbo.RegionalSales
)
SELECT SaleID, Region, Revenue
FROM CompanyTopSales
WHERE x <= 3;

```

* **Why it works:** Leaving out `PARTITION BY` tells `ROW_NUMBER()` not to reset for any group—it numbers the entire table from highest revenue (`1`) to lowest (`4`).