# Table Valued Functions

A **Table-Valued Function (TVF)** in T-SQL is a user-defined function that **accepts input parameters and returns an entire table (rows and columns)** instead of a single value.

Because a TVF returns a table, you query it in the `FROM` or `APPLY` clause just like a regular table or view—which means **`Dimension.GetDirectReports(e.[Employee Key]) AS gdr` is itself an exact example of a TVF in action**, so walking through how `GetDirectReports` is defined and called covers both concepts at once.

---

### 1. Scalar Function vs. Table-Valued Function (TVF)

| Feature | Scalar Function | Table-Valued Function (TVF) |
| --- | --- | --- |
| **What it returns** | One single value (e.g., `INT`, `VARCHAR`, `DECIMAL`) | A virtual table (0, 1, or many rows with named columns) |
| **Where you call it** | Inside `SELECT` or `WHERE` (like `UPPER(Name)` or `DATETRUNC(...)`) | Inside `FROM` or `CROSS/OUTER APPLY` (like a table) |
| **Example** | `dbo.GetTaxAmount(100.00)` $\rightarrow$ `15.00` | `Dimension.GetDirectReports(10)` $\rightarrow$ returns a mini-table of employees |

---

### 2. Sample Data: `Dimension.Employee` Table

Imagine `Dimension.Employee` stores every employee along with their `Manager Key`:

| Employee Key | WWI Employee ID | Employee | Preferred Name | Manager Key |
| --- | --- | --- | --- | --- |
| 10 | 501 | Sarah Jenkins | Sarah | `NULL` *(VP)* |
| 20 | 502 | David Miller | Dave | 10 *(reports to Sarah)* |
| 30 | 503 | Priya Patel | Priya | 10 *(reports to Sarah)* |
| 40 | 504 | Liam Chen | Liam | 20 *(reports to Dave)* |

*(Notice: **Sarah** (`Key = 10`) manages **Dave** and **Priya**; **Dave** (`Key = 20`) manages **Liam**; **Priya** and **Liam** manage nobody.)*

---

### 3. How `Dimension.GetDirectReports()` Is Defined (Inside the TVF)

Under the hood, `Dimension.GetDirectReports` is created using `CREATE FUNCTION ... RETURNS TABLE`:

```sql
CREATE FUNCTION Dimension.GetDirectReports ( @ManagerKey INT )
RETURNS TABLE
AS
RETURN
(
    SELECT [Employee Key],
           [WWI Employee ID],
           Employee
    FROM Dimension.Employee
    WHERE [Manager Key] = @ManagerKey
);

```

Notice what happens if you query this TVF standalone for Sarah (`@ManagerKey = 10`):

```sql
SELECT * FROM Dimension.GetDirectReports(10);

```

It outputs a **table** with 2 rows and 3 columns:

| Employee Key | WWI Employee ID | Employee |
| --- | --- | --- |
| 20 | 502 | David Miller |
| 30 | 503 | Priya Patel |

If you pass `@ManagerKey = 30` (Priya):

```sql
SELECT * FROM Dimension.GetDirectReports(30);

```

It returns an **empty table (0 rows)** with the exact same column structure.

---

### 4. How `OUTER APPLY Dimension.GetDirectReports(e.[Employee Key]) AS gdr` Works Row-by-Row

Now look back at the Question 117 query:

```sql
SELECT e.[WWI Employee ID],
       e.Employee,
       e.[Preferred Name],
       gdr.[WWI Employee ID] AS [Direct Report ID],
       gdr.Employee AS [Direct Report]
FROM Dimension.Employee AS e
OUTER APPLY Dimension.GetDirectReports(e.[Employee Key]) AS gdr;

```

SQL Server steps through each row of `Dimension.Employee AS e`, passes `e.[Employee Key]` into the TVF, aliases the returned mini-table as **`gdr`**, and attaches `gdr`'s columns onto the output:

1. **Row 1 (`e.[Employee Key] = 10` — Sarah Jenkins):**
* Calls `GetDirectReports(10)` $\rightarrow$ returns 2 rows (`David Miller` and `Priya Patel`).
* Produces **2 output rows** for Sarah.


2. **Row 2 (`e.[Employee Key] = 20` — David Miller):**
* Calls `GetDirectReports(20)` $\rightarrow$ returns 1 row (`Liam Chen`).
* Produces **1 output row** for Dave.


3. **Row 3 (`e.[Employee Key] = 30` — Priya Patel):**
* Calls `GetDirectReports(30)` $\rightarrow$ returns **0 rows**.
* Because it uses **`OUTER APPLY`**, Priya is still kept in the output with `NULL` in the `gdr` columns.


4. **Row 4 (`e.[Employee Key] = 40` — Liam Chen):**
* Calls `GetDirectReports(40)` $\rightarrow$ returns **0 rows**.
* Kept in the output with `NULL` in the `gdr` columns.



**Final Query Result:**

| WWI Employee ID (`e`) | Employee (`e`) | Preferred Name (`e`) | Direct Report ID (`gdr`) | Direct Report (`gdr`) |
| --- | --- | --- | --- | --- |
| 501 | Sarah Jenkins | Sarah | 502 | David Miller |
| 501 | Sarah Jenkins | Sarah | 503 | Priya Patel |
| 502 | David Miller | Dave | 504 | Liam Chen |
| 503 | Priya Patel | Priya | `NULL` | `NULL` |
| 504 | Liam Chen | Liam | `NULL` | `NULL` |

*(Note: In Microsoft Fabric Data Warehouse specifically, T-SQL supports **inline** table-valued functions like the `RETURNS TABLE AS RETURN (...)` example above, whereas multi-statement TVFs that use `BEGIN ... END` blocks are generally not supported in Fabric Warehouse.)*