# Setting up RLS on SQL Server and Fabric

T-SQL **Row-Level Security (RLS)** using an inline table-valued `FUNCTION` (`WITH SCHEMABINDING`) and a `SECURITY POLICY` works identically in your Docker SQL Server container and in Microsoft Fabric Data Warehouse.

The only minor practical difference between local SQL Server and Fabric Warehouse is how user identities are represented:

* In **Microsoft Fabric Data Warehouse**, users authenticate via Microsoft Entra ID, so `USER_NAME()` or `SUSER_SNAME()` resolves to their UPN email (for example, `amal@contoso.com`).
* In a **local Docker SQL Server container**, you typically test with contained database users (`CREATE USER ... WITHOUT LOGIN;`) and switch contexts using **`EXECUTE AS USER = '...'`** (followed by `REVERT;`) so you can verify RLS behavior immediately without needing Active Directory or Entra ID.

---

### Hands-On RLS Lab for Docker SQL Server

#### Step 1: Create the Lab Database, Table, and Sample Customer Data

Run this script first to create a clean `RLS_Lab` database and populate `dbo.CustomerOrders` with records belonging to three different sales reps (`amal@contoso.com`, `maya@contoso.com`, and `kasun@contoso.com`).

```sql
-- 1. Reset and create the lab database
IF DB_ID('RLS_Lab') IS NOT NULL
BEGIN
    ALTER DATABASE RLS_Lab SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
    DROP DATABASE RLS_Lab;
END;
GO

CREATE DATABASE RLS_Lab;
GO

USE RLS_Lab;
GO

-- 2. Create the customer orders table
CREATE TABLE dbo.CustomerOrders (
    OrderID        INT           PRIMARY KEY,
    CustomerName   VARCHAR(100)  NOT NULL,
    Region         VARCHAR(50)   NOT NULL,
    OrderAmount    DECIMAL(10,2) NOT NULL,
    SalesRepEmail  SYSNAME       NOT NULL -- Maps to the querying user's USER_NAME()
);
GO

-- 3. Insert sample records across three sales reps
INSERT INTO dbo.CustomerOrders (OrderID, CustomerName, Region, OrderAmount, SalesRepEmail)
VALUES
    (101, 'Ceylon Tea Exports',     'Western', 15000.00, 'amal@contoso.com'),
    (102, 'Colombo Logistics Ltd',  'Western',  8500.00, 'amal@contoso.com'),
    (103, 'Kandy Spice Traders',    'Central', 12000.00, 'maya@contoso.com'),
    (104, 'Hill Country Resorts',   'Central', 22400.00, 'maya@contoso.com'),
    (105, 'Southern Fisheries PLC', 'Southern', 9750.00, 'kasun@contoso.com');
GO

-- Verify all 5 rows are visible before RLS is applied
SELECT * FROM dbo.CustomerOrders;
GO

```

---

#### Step 2: Create Test Database Users and a Manager Role

Create test users without logins so you can impersonate them locally, plus a `SalesManager` database role that is allowed to see **all** rows regardless of `SalesRepEmail`.

```sql
-- 1. Create test database users matching the SalesRepEmail values
CREATE USER [amal@contoso.com]  WITHOUT LOGIN;
CREATE USER [maya@contoso.com]  WITHOUT LOGIN;
CREATE USER [kasun@contoso.com] WITHOUT LOGIN;
CREATE USER [director@contoso.com] WITHOUT LOGIN;
GO

-- 2. Create a manager role that bypasses row-level filtering
CREATE ROLE SalesManager;
ALTER ROLE SalesManager ADD MEMBER [director@contoso.com];
GO

-- 3. Grant standard table-level SELECT permissions to everyone
GRANT SELECT ON dbo.CustomerOrders TO [amal@contoso.com];
GRANT SELECT ON dbo.CustomerOrders TO [maya@contoso.com];
GRANT SELECT ON dbo.CustomerOrders TO [kasun@contoso.com];
GRANT SELECT ON dbo.CustomerOrders TO SalesManager;
GO

```

---

#### Step 3: Create the `Security` Schema and Inline Table-Valued Predicate `FUNCTION`

Best practice is to isolate RLS objects inside a dedicated `Security` schema so regular users cannot modify or tamper with the predicate logic. Notice `WITH SCHEMABINDING`, which is mandatory for RLS predicate functions.

```sql
CREATE SCHEMA Security;
GO

CREATE FUNCTION Security.tvf_SalesRepFilter(@SalesRepEmail AS SYSNAME)
    RETURNS TABLE
WITH SCHEMABINDING
AS
    RETURN SELECT 1 AS fn_securitypredicate_result
           WHERE @SalesRepEmail = USER_NAME()
              OR IS_MEMBER('SalesManager') = 1;
GO

```

*(How this works: For every row in `dbo.CustomerOrders`, the engine passes that row's `SalesRepEmail` into `@SalesRepEmail`. If it matches `USER_NAME()`, or if the querying user belongs to `SalesManager`, the function returns `1` and the row is included; otherwise it returns an empty set and the row is silently filtered out.)*

---

#### Step 4: Create and Enable the `SECURITY POLICY`

Bind `Security.tvf_SalesRepFilter` as a `FILTER PREDICATE` on `dbo.CustomerOrders` and turn it on (`STATE = ON`).

```sql
CREATE SECURITY POLICY Security.CustomerOrdersPolicy
    ADD FILTER PREDICATE Security.tvf_SalesRepFilter(SalesRepEmail)
    ON dbo.CustomerOrders
WITH (STATE = ON);
GO

```

---

#### Step 5: Test RLS by Impersonating Each User (`EXECUTE AS USER`)

Run each block below to verify that every user sees **only** their authorized rows:

```sql
-- Test 1: Impersonate Amal (Should return ONLY OrderID 101 and 102)
EXECUTE AS USER = 'amal@contoso.com';
SELECT USER_NAME() AS CurrentUser, * FROM dbo.CustomerOrders;
REVERT;
GO

-- Test 2: Impersonate Maya (Should return ONLY OrderID 103 and 104)
EXECUTE AS USER = 'maya@contoso.com';
SELECT USER_NAME() AS CurrentUser, * FROM dbo.CustomerOrders;
REVERT;
GO

-- Test 3: Impersonate Kasun (Should return ONLY OrderID 105)
EXECUTE AS USER = 'kasun@contoso.com';
SELECT USER_NAME() AS CurrentUser, * FROM dbo.CustomerOrders;
REVERT;
GO

-- Test 4: Impersonate Director (Member of SalesManager -> Should return ALL 5 rows)
EXECUTE AS USER = 'director@contoso.com';
SELECT USER_NAME() AS CurrentUser, * FROM dbo.CustomerOrders;
REVERT;
GO

```

---

#### Step 6: Optional — Add a `BLOCK PREDICATE` to Prevent Unauthorized Writes

A `FILTER PREDICATE` controls `SELECT`, `UPDATE`, and `DELETE` visibility, whereas a **`BLOCK PREDICATE`** prevents users from inserting or updating rows that belong to someone else.

```sql
-- Grant INSERT permission to Amal to test write blocking
GRANT INSERT ON dbo.CustomerOrders TO [amal@contoso.com];
GO

-- Add a BLOCK PREDICATE to the existing security policy
ALTER SECURITY POLICY Security.CustomerOrdersPolicy
    ADD BLOCK PREDICATE Security.tvf_SalesRepFilter(SalesRepEmail)
    ON dbo.CustomerOrders AFTER INSERT;
GO

-- Test: Amal tries to insert an order assigned to Maya -> Fails with RLS block error!
EXECUTE AS USER = 'amal@contoso.com';
INSERT INTO dbo.CustomerOrders VALUES (106, 'Rogue Entry', 'Central', 5000.00, 'maya@contoso.com');
REVERT;
GO

```

*(Note: When moving this exact script to **Microsoft Fabric Data Warehouse**, Steps 3 and 4 run cleanly without syntax changes, except Fabric Warehouse only supports `FILTER PREDICATE`—`BLOCK PREDICATE` is not supported in Fabric Warehouse—and you do not use `WITHOUT LOGIN` or `EXECUTE AS USER`, since Fabric authenticates workspace users directly via Microsoft Entra ID.)*


