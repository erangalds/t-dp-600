# SCD Type 1 and SCD Type 2 Example

## Part 1: Hands-On SQL Server Lab (SCD Type 1 & SCD Type 2)

This lab builds a complete, self-contained dimensional loading sandbox in SQL Server. You will create a staging table and two target dimensions (`DimCustomer_SCD1` and `DimCustomer_SCD2`), run an **Initial Load (Day 1)**, and then process an **Incremental Load (Day 2)** containing new customers, changed attributes, and unchanged rows.

### Step 1: Database & Schema Setup

Run this script first to create a clean lab database and schemas separating raw staging tables from dimensional warehouse tables.

```sql
-- 1. Create and switch to the lab database
IF DB_ID('SCD_Lab') IS NOT NULL
BEGIN
    ALTER DATABASE SCD_Lab SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
    DROP DATABASE SCD_Lab;
END;
GO

CREATE DATABASE SCD_Lab;
GO

USE SCD_Lab;
GO

-- 2. Create logical schemas
CREATE SCHEMA stg; -- Staging (source extracts)
GO
CREATE SCHEMA dim; -- Dimensional Warehouse tables
GO

```

---

### Step 2: Create Staging & Dimension Tables

* **`stg.CustomerExtract`**: Holds daily incoming records from your operational ERP/CRM system.
* **`dim.DimCustomer_SCD1`**: Overwrites changed attributes in place (no history preserved).
* **`dim.DimCustomer_SCD2`**: Preserves full historical versions using a surrogate primary key (`CustomerKey`), natural/business key (`CustomerCode`), validity window (`EffectiveStartDate`, `EffectiveEndDate`), and current-row flag (`IsCurrent`).

```sql
-- Staging table representing daily source file / extract
CREATE TABLE stg.CustomerExtract (
    CustomerCode   VARCHAR(20)  NOT NULL,
    CustomerName   VARCHAR(100) NOT NULL,
    City           VARCHAR(50)  NOT NULL,
    LoyaltyTier    VARCHAR(20)  NOT NULL,
    ExtractDate    DATE         NOT NULL
);
GO

-- Target 1: SCD Type 1 Dimension (Overwrite in place, no history)
CREATE TABLE dim.DimCustomer_SCD1 (
    CustomerKey    INT IDENTITY(1,1) PRIMARY KEY,
    CustomerCode   VARCHAR(20)  NOT NULL UNIQUE, -- Natural / Business Key
    CustomerName   VARCHAR(100) NOT NULL,
    City           VARCHAR(50)  NOT NULL,
    LoyaltyTier    VARCHAR(20)  NOT NULL,
    LastUpdated    DATE         NOT NULL
);
GO

-- Target 2: SCD Type 2 Dimension (Track full historical changes)
CREATE TABLE dim.DimCustomer_SCD2 (
    CustomerKey        INT IDENTITY(1,1) PRIMARY KEY, -- Surrogate Key
    CustomerCode       VARCHAR(20)  NOT NULL,         -- Natural Key (NOT unique in SCD2!)
    CustomerName       VARCHAR(100) NOT NULL,
    City               VARCHAR(50)  NOT NULL,
    LoyaltyTier        VARCHAR(20)  NOT NULL,
    EffectiveStartDate DATE         NOT NULL,
    EffectiveEndDate   DATE         NOT NULL,
    IsCurrent          BIT          NOT NULL
);
GO

```

---

### Step 3: Day 1 — Initial Load

Populate `stg.CustomerExtract` with three initial customers on `2026-12-01` and load both dimensions.

```sql
-- Load Day 1 extract into Staging
INSERT INTO stg.CustomerExtract (CustomerCode, CustomerName, City, LoyaltyTier, ExtractDate)
VALUES
    ('CUST-001', 'Amal Perera',   'Colombo', 'Silver',   '2026-12-01'),
    ('CUST-002', 'Maya Silva',    'Kandy',   'Gold',     '2026-12-01'),
    ('CUST-003', 'Kasun Bandara', 'Galle',   'Bronze',   '2026-12-01');
GO

-- Initial Load into SCD Type 1
INSERT INTO dim.DimCustomer_SCD1 (CustomerCode, CustomerName, City, LoyaltyTier, LastUpdated)
SELECT CustomerCode, CustomerName, City, LoyaltyTier, ExtractDate
FROM stg.CustomerExtract;
GO

-- Initial Load into SCD Type 2 (All rows start as Current with open-ended 9999-12-31)
INSERT INTO dim.DimCustomer_SCD2 (
    CustomerCode, CustomerName, City, LoyaltyTier,
    EffectiveStartDate, EffectiveEndDate, IsCurrent
)
SELECT
    CustomerCode,
    CustomerName,
    City,
    LoyaltyTier,
    ExtractDate   AS EffectiveStartDate,
    '9999-12-31'  AS EffectiveEndDate,
    1             AS IsCurrent
FROM stg.CustomerExtract;
GO

-- Verify Day 1 State
SELECT 'SCD1_Day1' AS TableStage, * FROM dim.DimCustomer_SCD1;
SELECT 'SCD2_Day1' AS TableStage, * FROM dim.DimCustomer_SCD2;
GO

```

---

### Step 4: Day 2 — Simulate Incremental Source Changes

On `2026-12-02`, the daily extract arrives with three distinct scenarios:

1. **`CUST-001` (Amal Perera):** Moved from `Colombo` to `Negombo` and upgraded from `Silver` to `Gold` (**Changed record**).
2. **`CUST-002` (Maya Silva):** No attributes changed (**Unchanged record** — must be ignored so we don't create false history or unnecessary I/O).
3. **`CUST-003` (Kasun Bandara):** Omitted from today's delta file (unchanged).
4. **`CUST-004` (Nimali Fernando):** Brand-new customer in `Matara` (**New record**).

```sql
TRUNCATE TABLE stg.CustomerExtract;

INSERT INTO stg.CustomerExtract (CustomerCode, CustomerName, City, LoyaltyTier, ExtractDate)
VALUES
    ('CUST-001', 'Amal Perera',     'Negombo', 'Gold',   '2026-12-02'), -- Changed!
    ('CUST-002', 'Maya Silva',      'Kandy',   'Gold',   '2026-12-02'), -- Unchanged!
    ('CUST-004', 'Nimali Fernando', 'Matara',  'Silver', '2026-12-02'); -- Brand New!
GO

```

---

### Step 5: Execute SCD Type 1 Incremental Load (`MERGE`)

In **SCD Type 1**, matched records with changed attributes are updated in place, unchanged records are skipped, and new records are inserted.

```sql
MERGE INTO dim.DimCustomer_SCD1 AS tgt
USING stg.CustomerExtract AS src
    ON tgt.CustomerCode = src.CustomerCode

-- 1. If Natural Key matches AND at least one tracked attribute changed -> Overwrite
WHEN MATCHED AND (
       tgt.CustomerName <> src.CustomerName
    OR tgt.City         <> src.City
    OR tgt.LoyaltyTier  <> src.LoyaltyTier
)
THEN UPDATE SET
    tgt.CustomerName = src.CustomerName,
    tgt.City         = src.City,
    tgt.LoyaltyTier  = src.LoyaltyTier,
    tgt.LastUpdated  = src.ExtractDate

-- 2. If Natural Key does not exist in target -> Insert new customer
WHEN NOT MATCHED BY TARGET
THEN INSERT (CustomerCode, CustomerName, City, LoyaltyTier, LastUpdated)
VALUES (src.CustomerCode, src.CustomerName, src.City, src.LoyaltyTier, src.ExtractDate);
GO

-- Inspect SCD Type 1 after Day 2
SELECT 'SCD1_Day2' AS TableStage, * FROM dim.DimCustomer_SCD1 ORDER BY CustomerKey;
GO

```

**Expected Result (`dim.DimCustomer_SCD1`):**

* `CUST-001` still has `CustomerKey = 1`, now showing `Negombo` and `Gold`. Historical `Colombo` / `Silver` values are permanently overwritten.
* `CUST-002` retains `LastUpdated = 2026-12-01` because the `WHEN MATCHED AND (...)` predicate skipped the identical row.
* `CUST-004` is inserted with `CustomerKey = 4`.

---

### Step 6: Execute SCD Type 2 Incremental Load (Atomic `MERGE ... OUTPUT`)

In T-SQL, a single `MERGE` statement cannot directly `INSERT` a second row into the same target table when a row matches (`WHEN MATCHED` only allows `UPDATE` or `DELETE`). The standard single-pass SQL Server pattern uses **`MERGE ... OUTPUT`** wrapped inside an outer `INSERT INTO`:

1. The inner `MERGE` expires the old current row (`IsCurrent = 0`, `EffectiveEndDate = DATEADD(DAY, -1, src.ExtractDate)`) and inserts brand-new customers (`WHEN NOT MATCHED`).
2. The `OUTPUT` clause captures the expired rows (`$action = 'UPDATE'`) and passes their new attribute values straight into the outer `INSERT` as the new `IsCurrent = 1` version.

```sql
INSERT INTO dim.DimCustomer_SCD2 (
    CustomerCode, CustomerName, City, LoyaltyTier,
    EffectiveStartDate, EffectiveEndDate, IsCurrent
)
SELECT
    CustomerCode,
    CustomerName,
    City,
    LoyaltyTier,
    EffectiveStartDate,
    '9999-12-31' AS EffectiveEndDate,
    1            AS IsCurrent
FROM (
    MERGE INTO dim.DimCustomer_SCD2 AS tgt
    USING stg.CustomerExtract AS src
        ON  tgt.CustomerCode = src.CustomerCode
        AND tgt.IsCurrent    = 1   -- Only compare against the active version!

    -- 1. Expire the active version if any tracked attribute changed
    WHEN MATCHED AND (
           tgt.CustomerName <> src.CustomerName
        OR tgt.City         <> src.City
        OR tgt.LoyaltyTier  <> src.LoyaltyTier
    )
    THEN UPDATE SET
        tgt.IsCurrent        = 0,
        tgt.EffectiveEndDate = DATEADD(DAY, -1, src.ExtractDate)

    -- 2. Insert brand-new customers directly
    WHEN NOT MATCHED BY TARGET
    THEN INSERT (
        CustomerCode, CustomerName, City, LoyaltyTier,
        EffectiveStartDate, EffectiveEndDate, IsCurrent
    )
    VALUES (
        src.CustomerCode, src.CustomerName, src.City, src.LoyaltyTier,
        src.ExtractDate, '9999-12-31', 1
    )

    -- 3. Emit updated rows out to the outer INSERT to create their new current version
    OUTPUT
        $action          AS MergeAction,
        src.CustomerCode,
        src.CustomerName,
        src.City,
        src.LoyaltyTier,
        src.ExtractDate  AS EffectiveStartDate
) AS Changes
WHERE Changes.MergeAction = 'UPDATE';
GO

-- Inspect SCD Type 2 after Day 2
SELECT 'SCD2_Day2' AS TableStage, *
FROM dim.DimCustomer_SCD2
ORDER BY CustomerCode, EffectiveStartDate;
GO

```

**Expected Result (`dim.DimCustomer_SCD2`):**

| CustomerKey | CustomerCode | CustomerName | City | LoyaltyTier | EffectiveStartDate | EffectiveEndDate | IsCurrent |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **1** | CUST-001 | Amal Perera | Colombo | Silver | 2026-12-01 | **2026-12-01** | **0** |
| **5** *(or 4)* | CUST-001 | Amal Perera | Negombo | Gold | **2026-12-02** | **9999-12-31** | **1** |
| **2** | CUST-002 | Maya Silva | Kandy | Gold | 2026-12-01 | 9999-12-31 | 1 |
| **3** | CUST-003 | Kasun Bandara | Galle | Bronze | 2026-12-01 | 9999-12-31 | 1 |
| **4** *(or 5)* | CUST-004 | Nimali Fernando | Matara | Silver | 2026-12-02 | 9999-12-31 | 1 |

---

### Step 7: Practice Fact-Join Verification (How SCD2 Connects to Facts)

Run this quick query to see why fact tables join on the **surrogate key** (`CustomerKey`) rather than `CustomerCode`:

```sql
-- Simulate two sales for Amal Perera: one on Dec 1 (Colombo), one on Dec 2 (Negombo)
SELECT
    f.SaleDate,
    f.SalesAmount,
    d.CustomerKey,
    d.CustomerCode,
    d.CustomerName,
    d.City        AS HistoricalCityAtTimeOfSale,
    d.LoyaltyTier AS HistoricalTierAtTimeOfSale
FROM (
    VALUES
        ('CUST-001', CAST('2026-12-01' AS DATE), 250.00),
        ('CUST-001', CAST('2026-12-02' AS DATE), 400.00)
) AS f(CustomerCode, SaleDate, SalesAmount)
INNER JOIN dim.DimCustomer_SCD2 AS d
    ON  f.CustomerCode = d.CustomerCode
    AND f.SaleDate BETWEEN d.EffectiveStartDate AND d.EffectiveEndDate;

```

---

## Part 2: What Changes Are Needed to Run This in Microsoft Fabric Data Warehouse?

Microsoft Fabric Data Warehouse uses a distributed T-SQL engine backed by Delta Lake Parquet files in OneLake. While standard `SELECT`, `INSERT`, `UPDATE`, and `MERGE` syntax looks familiar, several engine-level differences require adjusting the script above.

### Summary of Required Changes

| Feature | On-Prem / Docker SQL Server | Microsoft Fabric Data Warehouse |
| --- | --- | --- |
| **Database / `USE` statements** | `CREATE DATABASE`, `USE SCD_Lab;`, `ALTER DATABASE ... SET SINGLE_USER` | **Remove.** Warehouses are provisioned via the Fabric portal/API; `USE <db>` and `ALTER DATABASE` are not supported. |
| **Surrogate Keys (`IDENTITY`)** | `INT IDENTITY(1,1)` generates auto-incrementing keys automatically. | **No `IDENTITY` column property.** Generate surrogate keys manually via `ROW_NUMBER() OVER (...) + MAX(CustomerKey)` or `HASHBYTES(...)`. |
| **Constraints (`PRIMARY KEY`, `UNIQUE`)** | Enforced automatically on write. | Supported **only** with **`NONCLUSTERED ... NOT ENFORCED`** syntax (informational metadata for query optimization). |
| **String Data Types** | `VARCHAR(20)` (bytes) | `VARCHAR(20)` (UTF-8 characters; `NVARCHAR` is not supported—use `VARCHAR`). |
| **`MERGE ... OUTPUT` Pattern** | Supported (`INSERT INTO ... SELECT ... FROM (MERGE ... OUTPUT ...)`). | **`INSERT INTO ... SELECT ... FROM (MERGE ... OUTPUT ...)` is not supported** as a nested DML source. Use a **two-step `UPDATE` + `INSERT**` pattern inside an explicit transaction (or `MERGE` without nested `OUTPUT` into `INSERT`). |

---

### Fabric-Compatible DDL & SCD Type 2 Script

Below is how you rewrite Steps 2 and 6 specifically for **Microsoft Fabric Data Warehouse**:

#### 1. Fabric Warehouse DDL (No `IDENTITY`, `NOT ENFORCED` Constraints)

```sql
CREATE SCHEMA stg;
GO
CREATE SCHEMA dim;
GO

CREATE TABLE stg.CustomerExtract (
    CustomerCode   VARCHAR(20)  NOT NULL,
    CustomerName   VARCHAR(100) NOT NULL,
    City           VARCHAR(50)  NOT NULL,
    LoyaltyTier    VARCHAR(20)  NOT NULL,
    ExtractDate    DATE         NOT NULL
);
GO

CREATE TABLE dim.DimCustomer_SCD2 (
    CustomerKey        BIGINT       NOT NULL, -- Generated via ROW_NUMBER()
    CustomerCode       VARCHAR(20)  NOT NULL,
    CustomerName       VARCHAR(100) NOT NULL,
    City               VARCHAR(50)  NOT NULL,
    LoyaltyTier        VARCHAR(20)  NOT NULL,
    EffectiveStartDate DATE         NOT NULL,
    EffectiveEndDate   DATE         NOT NULL,
    IsCurrent          BIT          NOT NULL
);
GO

-- Optional informational PK for query optimizer & star-schema documentation
ALTER TABLE dim.DimCustomer_SCD2
ADD CONSTRAINT PK_DimCustomer_SCD2 PRIMARY KEY NONCLUSTERED (CustomerKey) NOT ENFORCED;
GO

```

#### 2. Fabric Warehouse SCD Type 2 Load Pattern (Explicit Transaction + `ROW_NUMBER()` Surrogate Keys)

Because Fabric Warehouse does not auto-generate `IDENTITY` keys and restricts nested `MERGE ... OUTPUT` inside `INSERT`, Microsoft's official Fabric Warehouse SCD Type 2 pattern wraps an `UPDATE` (expire changed rows) and an `INSERT` (insert new customers + new versions of changed rows with `ROW_NUMBER()` surrogate keys) inside a `BEGIN TRANSACTION ... COMMIT` block:

```sql
BEGIN TRANSACTION;

-- Step A: Expire current rows whose tracked attributes have changed
UPDATE tgt
SET
    tgt.IsCurrent        = 0,
    tgt.EffectiveEndDate = DATEADD(DAY, -1, src.ExtractDate)
FROM dim.DimCustomer_SCD2 AS tgt
INNER JOIN stg.CustomerExtract AS src
    ON  tgt.CustomerCode = src.CustomerCode
    AND tgt.IsCurrent    = 1
WHERE
       tgt.CustomerName <> src.CustomerName
    OR tgt.City         <> src.City
    OR tgt.LoyaltyTier  <> src.LoyaltyTier;

-- Step B: Insert both brand-new customers AND new versions of expired customers
--         while generating sequential surrogate keys manually
INSERT INTO dim.DimCustomer_SCD2 (
    CustomerKey,
    CustomerCode,
    CustomerName,
    City,
    LoyaltyTier,
    EffectiveStartDate,
    EffectiveEndDate,
    IsCurrent
)
SELECT
    ISNULL((SELECT MAX(CustomerKey) FROM dim.DimCustomer_SCD2), 0)
        + ROW_NUMBER() OVER (ORDER BY src.CustomerCode) AS CustomerKey,
    src.CustomerCode,
    src.CustomerName,
    src.City,
    src.LoyaltyTier,
    src.ExtractDate AS EffectiveStartDate,
    '9999-12-31'    AS EffectiveEndDate,
    1               AS IsCurrent
FROM stg.CustomerExtract AS src
LEFT JOIN dim.DimCustomer_SCD2 AS tgt
    ON  src.CustomerCode = tgt.CustomerCode
    AND tgt.IsCurrent    = 1
WHERE tgt.CustomerCode IS NULL; -- Captures both brand-new records and just-expired records!

COMMIT TRANSACTION;

```

*(Note on `NULL` comparisons in production: If any tracked column like `City` or `LoyaltyTier` can contain `NULL`, replace `tgt.City <> src.City` with `ISNULL(tgt.City, '') <> ISNULL(src.City, '')` or `EXISTS (SELECT tgt.City EXCEPT SELECT src.City)` so `NULL`-to-value changes are never missed.)*

