# GROUPING SETS, ROLLUP and CUBE Examples

This hands-on lab uses a clean, self-contained **Retail Sales** schema that runs identically in a **Microsoft Fabric Data Warehouse**, **Azure SQL / SQL Server**, or a local **PostgreSQL** container in DBeaver.

---

### Part 1: Lab Setup (Schema & Sample Data)

Notice that the sample dataset intentionally includes one **`NULL` value** in `SalesRep` (`OrderID = 108`). On the DP-600 exam and in real-world warehouses, distinguishing between a **`NULL` data value** and a **`NULL` subtotal placeholder** using `GROUPING()` and `GROUPING_ID()` is critical.

```sql
-- 1. Create the lab table
DROP TABLE IF EXISTS dbo.FactSalesLab;

CREATE TABLE dbo.FactSalesLab (
    OrderID         INT           NOT NULL,
    OrderYear       INT           NOT NULL,
    OrderQuarter    VARCHAR(2)    NOT NULL,
    Region          VARCHAR(20)   NOT NULL,
    ProductCategory VARCHAR(20)   NOT NULL,
    SalesRep        VARCHAR(30)   NULL,      -- Intentionally nullable to test GROUPING()
    OrderQty        INT           NOT NULL,
    Revenue         DECIMAL(10,2) NOT NULL
);

-- 2. Insert 12 deterministic rows across 2 Years, 2 Regions, and 2 Categories
INSERT INTO dbo.FactSalesLab
    (OrderID, OrderYear, OrderQuarter, Region, ProductCategory, SalesRep, OrderQty, Revenue)
VALUES
    -- 2025 Rows (Total Qty = 45, Total Revenue = 4500.00)
    (101, 2025, 'Q1', 'APAC', 'Laptops', 'Amara',  10, 1000.00),
    (102, 2025, 'Q1', 'APAC', 'Phones',  'Amara',   5,  500.00),
    (103, 2025, 'Q2', 'APAC', 'Laptops', 'Kasun',   8,  800.00),
    (104, 2025, 'Q1', 'EMEA', 'Laptops', 'Elena',  12, 1200.00),
    (105, 2025, 'Q2', 'EMEA', 'Phones',  'Elena',   6,  600.00),
    (106, 2025, 'Q2', 'EMEA', 'Phones',  'Marcus',  4,  400.00),

    -- 2026 Rows (Total Qty = 65, Total Revenue = 6500.00)
    (107, 2026, 'Q1', 'APAC', 'Laptops', 'Amara',  15, 1500.00),
    (108, 2026, 'Q1', 'APAC', 'Phones',  NULL,      7,  700.00), -- Online/Unassigned Rep (Actual NULL!)
    (109, 2026, 'Q2', 'APAC', 'Phones',  'Kasun',  10, 1000.00),
    (110, 2026, 'Q1', 'EMEA', 'Laptops', 'Elena',  14, 1400.00),
    (111, 2026, 'Q2', 'EMEA', 'Laptops', 'Marcus', 11, 1100.00),
    (112, 2026, 'Q2', 'EMEA', 'Phones',  'Marcus',  8,  800.00);

```

#### Quick Baseline Check (What the Numbers Add Up To)

* **Grand Total (`()`):** `OrderQty = 110`, `Revenue = 11,000.00`
* **2025 Total:** `45` units (`APAC = 23`, `EMEA = 22` | `Laptops = 30`, `Phones = 15`)
* **2026 Total:** `65` units (`APAC = 32`, `EMEA = 33` | `Laptops = 40`, `Phones = 25`)

---

### Part 2: `ROLLUP` — 5 Hands-On Examples (Hierarchical Subtotals)

**Core Mental Model:** `ROLLUP(A, B, C)` assumes a strict left-to-right hierarchy ($A \rightarrow B \rightarrow C$) and peels off columns from **right to left**, always ending with `()` (Grand Total). For $n$ elements, `ROLLUP` produces **$n + 1$** grouping levels.

#### Example 1: Two-Column `ROLLUP` (Year $\rightarrow$ Region)

Generates 3 levels: `(OrderYear, Region)`, `(OrderYear)`, and `()`.

```sql
SELECT
    OrderYear,
    Region,
    SUM(OrderQty) AS TotalQty,
    SUM(Revenue)  AS TotalRevenue
FROM dbo.FactSalesLab
GROUP BY ROLLUP(OrderYear, Region)
ORDER BY OrderYear, Region;

```

* **What to observe:** You get `2025 APAC` (23), `2025 EMEA` (22), **`2025 NULL` (45 — 2025 subtotal)**, `2026 APAC` (32), `2026 EMEA` (33), **`2026 NULL` (65 — 2026 subtotal)**, and **`NULL NULL` (110 — Grand Total)**.

#### Example 2: Three-Column `ROLLUP` (Year $\rightarrow$ Quarter $\rightarrow$ Region)

Generates 4 levels: `(OrderYear, OrderQuarter, Region)`, `(OrderYear, OrderQuarter)`, `(OrderYear)`, and `()`.

```sql
SELECT
    OrderYear,
    OrderQuarter,
    Region,
    SUM(OrderQty) AS TotalQty
FROM dbo.FactSalesLab
GROUP BY ROLLUP(OrderYear, OrderQuarter, Region)
ORDER BY OrderYear, OrderQuarter, Region;

```

* **What to observe:** Subtotals roll up strictly from right to left: Region $\rightarrow$ Quarter $\rightarrow$ Year $\rightarrow$ Grand Total. You do **not** get a subtotal by `Region` across all years because `Region` is at the right end of the hierarchy.

#### Example 3: Partial `ROLLUP` (Fixed Dimension + Hierarchical Subtotals)

Putting a column *outside* `ROLLUP(...)` locks it into every grouping set, which eliminates the overall Grand Total row.

```sql
SELECT
    OrderYear,
    Region,
    ProductCategory,
    SUM(OrderQty) AS TotalQty
FROM dbo.FactSalesLab
GROUP BY OrderYear, ROLLUP(Region, ProductCategory)
ORDER BY OrderYear, Region, ProductCategory;

```

* **Generated Grouping Sets:** `(OrderYear, Region, ProductCategory)`, `(OrderYear, Region)`, and `(OrderYear)`.
* **What to observe:** Because `OrderYear` is outside `ROLLUP`, there is **no** `(NULL, NULL, NULL)` Grand Total row—every row belongs to either `2025` or `2026`.

#### Example 4: Composite Parentheses Inside `ROLLUP` (Suppressing Intermediate Levels)

Wrapping multiple columns inside extra parentheses `(A, B)` treats them as a single atomic unit inside `ROLLUP`.

```sql
SELECT
    OrderYear,
    OrderQuarter,
    Region,
    SUM(OrderQty) AS TotalQty
FROM dbo.FactSalesLab
GROUP BY ROLLUP((OrderYear, OrderQuarter), Region)
ORDER BY OrderYear, OrderQuarter, Region;

```

* **Generated Grouping Sets:** `(OrderYear, OrderQuarter, Region)`, `(OrderYear, OrderQuarter)`, and `()`.
* **What to observe:** Notice that `(OrderYear)` alone is **skipped** because `(OrderYear, OrderQuarter)` was grouped as a single composite level!

#### Example 5: Clean Reporting Labels with `GROUPING()` and `CASE`

Turns raw `NULL` subtotal placeholders into readable labels (`All Regions`, `Grand Total`).

```sql
SELECT
    CASE WHEN GROUPING(OrderYear) = 1 THEN 'Grand Total' ELSE CAST(OrderYear AS VARCHAR(15)) END AS YearLabel,
    CASE WHEN GROUPING(Region) = 1    THEN 'All Regions' ELSE Region END AS RegionLabel,
    SUM(OrderQty) AS TotalQty,
    SUM(Revenue)  AS TotalRevenue
FROM dbo.FactSalesLab
GROUP BY ROLLUP(OrderYear, Region)
ORDER BY GROUPING(OrderYear), OrderYear, GROUPING(Region), Region;

```

* **What to observe:** `ORDER BY GROUPING(OrderYear), OrderYear` forces subtotal rows to appear cleanly at the **bottom** of each year block rather than floating to the top (since SQL sorts `NULL` before non-null values by default).

---

### Part 3: `CUBE` — 5 Hands-On Examples (All-Combinations Cross-Tabulation)

**Core Mental Model:** `CUBE(A, B, C)` treats every column independently (no hierarchy) and generates the full power set ($2^n$ combinations). For 2 columns it produces $2^2 = 4$ grouping sets; for 3 columns it produces $2^3 = 8$ grouping sets.

#### Example 1: Two-Column `CUBE` (Region $\times$ ProductCategory)

Generates all $2^2 = 4$ combinations: `(Region, ProductCategory)`, `(Region)`, `(ProductCategory)`, and `()`.

```sql
SELECT
    Region,
    ProductCategory,
    SUM(OrderQty) AS TotalQty,
    SUM(Revenue)  AS TotalRevenue
FROM dbo.FactSalesLab
GROUP BY CUBE(Region, ProductCategory)
ORDER BY GROUPING(Region), Region, GROUPING(ProductCategory), ProductCategory;

```

* **What to observe:** Unlike `ROLLUP(Region, ProductCategory)`, `CUBE` also calculates totals for **`Laptops` across all regions (`70`)** and **`Phones` across all regions (`40`)**.

#### Example 2: Three-Column `CUBE` (OrderYear $\times$ Region $\times$ ProductCategory)

Generates all $2^3 = 8$ combinations across three analytical dimensions.

```sql
SELECT
    OrderYear,
    Region,
    ProductCategory,
    SUM(OrderQty) AS TotalQty
FROM dbo.FactSalesLab
GROUP BY CUBE(OrderYear, Region, ProductCategory)
ORDER BY GROUPING(OrderYear), OrderYear, GROUPING(Region), Region, GROUPING(ProductCategory), ProductCategory;

```

* **Generated Grouping Sets (8 total):**
1. `(OrderYear, Region, ProductCategory)`
2. `(OrderYear, Region)`
3. `(OrderYear, ProductCategory)`
4. `(Region, ProductCategory)`
5. `(OrderYear)`
6. `(Region)`
7. `(ProductCategory)`
8. `()`



#### Example 3: Partial `CUBE` (Fixed Year + All Combinations of Region & Category)

Locks `OrderYear` while cubing `Region` and `ProductCategory` within each year.

```sql
SELECT
    OrderYear,
    Region,
    ProductCategory,
    SUM(OrderQty) AS TotalQty
FROM dbo.FactSalesLab
GROUP BY OrderYear, CUBE(Region, ProductCategory)
ORDER BY OrderYear, GROUPING(Region), Region, GROUPING(ProductCategory), ProductCategory;

```

* **Generated Grouping Sets (4 per year = 8 rows total):** `(OrderYear, Region, ProductCategory)`, `(OrderYear, Region)`, `(OrderYear, ProductCategory)`, and `(OrderYear)`.

#### Example 4: Using `GROUPING_ID()` to Tag Every Aggregation Level

`GROUPING_ID(col1, col2, col3)` computes a bitmask (`1` = aggregated/rolled up, `0` = grouped) so you can filter or label every `CUBE` slice deterministically.

```sql
SELECT
    GROUPING_ID(OrderYear, Region, ProductCategory) AS GroupingBitmask,
    OrderYear,
    Region,
    ProductCategory,
    SUM(OrderQty) AS TotalQty
FROM dbo.FactSalesLab
GROUP BY CUBE(OrderYear, Region, ProductCategory)
ORDER BY GroupingBitmask, OrderYear, Region, ProductCategory;

```

* **Bitmask Decoding:**
* `0` (`000` in binary) = Detail row `(OrderYear, Region, ProductCategory)`
* `1` (`001`) = `(OrderYear, Region)` subtotal
* `2` (`010`) = `(OrderYear, ProductCategory)` subtotal
* `4` (`100`) = `(Region, ProductCategory)` subtotal
* `7` (`111`) = Grand Total `()`



#### Example 5: Solving the Real `NULL` Data Trap (`SalesRep` with `ORDER 108`)

When grouping on a nullable column (`SalesRep`), a raw `NULL` in the output can mean **either** *"Order 108 had no SalesRep"* **or** *"This row is a `CUBE` subtotal across all SalesReps"*. `GROUPING(SalesRep)` separates the two!

```sql
SELECT
    Region,
    CASE
        WHEN GROUPING(SalesRep) = 1 THEN '*** ALL REPS (SUBTOTAL) ***'
        WHEN SalesRep IS NULL       THEN 'Unassigned / Online Order'
        ELSE SalesRep
    END AS RepDisplay,
    SUM(OrderQty) AS TotalQty
FROM dbo.FactSalesLab
GROUP BY CUBE(Region, SalesRep)
ORDER BY GROUPING(Region), Region, GROUPING(SalesRep), SalesRep;

```

* **What to observe:** For `APAC`, `GROUPING(SalesRep)` returns `0` for `Unassigned / Online Order` (`7` units from Order 108) and `1` for `*** ALL REPS (SUBTOTAL) ***` (`55` units total in APAC). Without `GROUPING(SalesRep)`, both rows would display `NULL` in `SalesRep`!

---

### Part 4: `GROUPING SETS` — 5 Hands-On Examples (Surgical Subtotal Control)

**Core Mental Model:** `GROUPING SETS (...)` is the underlying primitive that `ROLLUP` and `CUBE` compile into. Instead of accepting all $n+1$ or $2^n$ combinations, you explicitly list **only** the exact tuples you want computed in a single table scan.

#### Example 1: Reproducing Question 179 Exactly (`(Year, Product)` + `(Year)` Only, No Grand Total)

Mirrors the exact pattern from DP-600 Question 179.

```sql
SELECT
    OrderYear,
    ProductCategory,
    SUM(OrderQty) AS TotalQty
FROM dbo.FactSalesLab
GROUP BY GROUPING SETS (
    (OrderYear, ProductCategory),
    (OrderYear)
)
ORDER BY OrderYear, GROUPING(ProductCategory), ProductCategory;

```

* **What to observe:** You get `(2025, Laptops)`, `(2025, Phones)`, `(2025, NULL)` (`45`), `(2026, Laptops)`, `(2026, Phones)`, `(2026, NULL)` (`65`), and **no Grand Total row**.

#### Example 2: Side-by-Side Unrelated Summaries in One Pass (Separate `UNION ALL` Replacement)

Suppose an executive dashboard needs total sales **by Region** and total sales **by ProductCategory**, with **no cross-breakdown** `(Region, ProductCategory)` and **no Grand Total** `()`. Neither `ROLLUP` nor `CUBE` can do this directly without post-filtering, whereas `GROUPING SETS` does it natively:

```sql
SELECT
    Region,
    ProductCategory,
    SUM(OrderQty) AS TotalQty,
    SUM(Revenue)  AS TotalRevenue
FROM dbo.FactSalesLab
GROUP BY GROUPING SETS (
    (Region),
    (ProductCategory)
)
ORDER BY GROUPING(Region), Region, GROUPING(ProductCategory), ProductCategory;

```

* **What to observe:** Returns exactly 4 rows: `APAC` (55), `EMEA` (55), `Laptops` (70), and `Phones` (40).

#### Example 3: Combining `ROLLUP` Inside `GROUPING SETS`

You can nest `ROLLUP` or `CUBE` inside `GROUPING SETS` to build custom hybrid hierarchies. Here we add a `(ProductCategory)` breakdown alongside a full `ROLLUP(OrderYear, Region)`:

```sql
SELECT
    OrderYear,
    Region,
    ProductCategory,
    SUM(OrderQty) AS TotalQty
FROM dbo.FactSalesLab
GROUP BY GROUPING SETS (
    ROLLUP(OrderYear, Region),
    (ProductCategory)
)
ORDER BY GROUPING(ProductCategory), GROUPING(OrderYear), OrderYear, GROUPING(Region), Region;

```

* **Generated Grouping Sets:** `(OrderYear, Region)`, `(OrderYear)`, `()` (from `ROLLUP`), plus `(ProductCategory)`.

#### Example 4: Filtering Specific Subtotal Levels with `HAVING` + `GROUPING_ID()`

Because `GROUPING_ID()` evaluates after `GROUP BY`, you can filter out detail rows or retain only subtotals exceeding a threshold.

```sql
SELECT
    GROUPING_ID(OrderYear, Region, ProductCategory) AS LevelID,
    OrderYear,
    Region,
    ProductCategory,
    SUM(Revenue) AS TotalRevenue
FROM dbo.FactSalesLab
GROUP BY GROUPING SETS (
    (OrderYear, Region, ProductCategory),
    (OrderYear, Region),
    (Region, ProductCategory),
    ()
)
HAVING SUM(Revenue) >= 2500.00
ORDER BY LevelID, TotalRevenue DESC;

```

* **What to observe:** Every grouping level is evaluated in one pass, and `HAVING` cleanly filters the aggregated results across all four grouping sets simultaneously.

#### Example 5: Equivalence Proof (`ROLLUP` and `CUBE` Written as `GROUPING SETS`)

Run these two queries back-to-back to verify they return the **exact same result set**:

```sql
-- Query A: Using ROLLUP(OrderYear, Region)
SELECT OrderYear, Region, SUM(OrderQty) AS TotalQty
FROM dbo.FactSalesLab
GROUP BY ROLLUP(OrderYear, Region)

EXCEPT

-- Query B: Exact GROUPING SETS equivalent
SELECT OrderYear, Region, SUM(OrderQty) AS TotalQty
FROM dbo.FactSalesLab
GROUP BY GROUPING SETS (
    (OrderYear, Region),
    (OrderYear),
    ()
);

```

* **Expected Output:** `0 rows` (proving `ROLLUP(A, B)` is literally syntactic shorthand for `GROUPING SETS ((A, B), (A), ())`).

---

### Part 5: Challenge Exercises (Test Your Mastery)

Try writing these three queries against `dbo.FactSalesLab` before checking the solutions below:

1. **Challenge 1:** Produce total `Revenue` broken down by `(OrderYear, OrderQuarter, ProductCategory)`, plus subtotals for `(OrderYear, OrderQuarter)` and `(OrderYear)`—**without** a Grand Total row.
2. **Challenge 2:** Produce all possible combinations of `OrderYear` and `SalesRep`, displaying `'Grand Total'` when `OrderYear` is rolled up, `'All Reps'` when `SalesRep` is rolled up, and `'Direct/Online'` when `SalesRep` is genuinely `NULL` in the source data.
3. **Challenge 3:** Produce **only** three summary levels in one query: `(OrderYear, Region)`, `(ProductCategory)`, and the Grand Total `()`.

```sql
-- Challenge 1 Solution (Partial ROLLUP)
SELECT OrderYear, OrderQuarter, ProductCategory, SUM(Revenue) AS TotalRevenue
FROM dbo.FactSalesLab
GROUP BY OrderYear, ROLLUP(OrderQuarter, ProductCategory);

-- Challenge 2 Solution (CUBE + GROUPING() NULL disambiguation)
SELECT
    CASE WHEN GROUPING(OrderYear) = 1 THEN 'Grand Total' ELSE CAST(OrderYear AS VARCHAR(15)) END AS YearLabel,
    CASE
        WHEN GROUPING(SalesRep) = 1 THEN 'All Reps'
        WHEN SalesRep IS NULL       THEN 'Direct/Online'
        ELSE SalesRep
    END AS RepLabel,
    SUM(Revenue) AS TotalRevenue
FROM dbo.FactSalesLab
GROUP BY CUBE(OrderYear, SalesRep);

-- Challenge 3 Solution (Custom GROUPING SETS)
SELECT OrderYear, Region, ProductCategory, SUM(Revenue) AS TotalRevenue
FROM dbo.FactSalesLab
GROUP BY GROUPING SETS (
    (OrderYear, Region),
    (ProductCategory),
    ()
);

```

