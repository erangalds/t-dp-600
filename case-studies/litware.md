# Litware Inc

# Case Study

This is a case study. Case studies are not timed separately. You can use as much exam time as you would like to complete each case. However, there may be additional case studies and sections on this exam. You must manage your time to ensure that you are able to complete all questions included on this exam in the time provided.

To answer the questions included in a case study, you will need to reference information that is provided in the case study. Case studies might contain exhibits and other resources that provide more information about the scenario that is described in the case study. Each question is independent of the other questions in this case study.

At the end of this case study, a review screen will appear. This screen allows you to review your answers and to make changes before you move to the next section of the exam. After you begin a new section, you cannot return to this section.

**To start the case study**

To display the first question in this case study, click the Next button. Use the buttons in the left pane to explore the content of the case study before you answer the questions. Clicking these buttons displays information such as business requirements, existing environment, and problem statements. If the case study has an All Information tab, note that the information displayed is identical to the information displayed on the subsequent tabs. When you are ready to answer a question, click the Question button to return to the question.

## Overview

Litware, Inc. is a manufacturing company that has offices throughout North America. The analytics team at Litware contains data engineers, analytics engineers, data analysts, and data scientists.

## Existing Environment

### Fabric Environment

Litware has been using a Microsoft Power BI tenant for three years. Litware has NOT enabled any Fabric capacities and features.

### Available Data

Litware has data that must be analyzed as shown in the following table.

| Description | Original source | Total size |
|---|---|---|
| Customer data | Customer relationship management (CRM) system | 50 MB |
| Product data | Customer relationship management (CRM) system | 200 MB |
| Customer satisfaction surveys | SurveyMonkey | 500 GB |

The Product data contains a single table and the following columns.

| Name | Data type |
|---|---|
| ProductID | Integer |
| ProductName | String |
| ProductCategory | String |
| ListPrice | Decimal |

The customer satisfaction data contains the following tables:

- Survey
- Question
- Response

For each survey submitted, the following occurs:

- One row is added to the Survey table.
- One row is added to the Response table for each question in the survey.

The Question table contains the text of each survey question. The third question in each survey response is an overall satisfaction score. Customers can submit a survey after each purchase.

### User Problems

The analytics team has large volumes of data, some of which is semi-structured. The team wants to use Fabric to create a new data store.

Product data is often classified into three pricing groups: high, medium, and low. This logic is implemented in several databases and semantic models, but the logic does NOT always match across implementations.

## Requirements

### Planned Changes

Litware plans to enable Fabric features in the existing tenant. The analytics team will create a new data store as a proof of concept (PoC). The remaining Litware users will only get access to the Fabric features once the PoC is complete. The PoC will be completed by using a Fabric trial capacity.

The following three workspaces will be created:

- **AnalyticsPOC:** Will contain the data store, semantic models, reports, pipelines, dataflow, and notebooks used to populate the data store.
- **DataEngPOC:** Will contain all the pipelines, dataflows, and notebooks used to populate OneLake.
- **DataSciPOC:** Will contain all the notebooks and reports created by the data scientists.

The following will be created in the AnalyticsPOC workspace:

- A data store (type to be decided)
- A custom semantic model
- A default semantic model
- Interactive reports

The data engineers will create data pipelines to load data to OneLake either hourly or daily depending on the data source. The analytics engineers will create processes to ingest, transform, and load the data to the data store in the AnalyticsPOC workspace daily. Whenever possible, the data engineers will use low-code tools for data ingestion. The choice of which data cleansing and transformation tools to use will be at the data engineers' discretion.

All the semantic models and reports in the AnalyticsPOC workspace will use the data store as the sole data source.

### Technical Requirements

The data store must support the following:

- Read access by using T-SQL or Python
- Semi-structured and unstructured data
- Row-level security (RLS) for users executing T-SQL queries

Files loaded by the data engineers to OneLake will be stored in the Parquet format and will meet Delta Lake specifications.

Data will be loaded without transformation in one area of the AnalyticsPOC data store. The data will then be cleansed, merged, and transformed into a dimensional model.

The data load process must ensure that the raw and cleansed data is updated completely before populating the dimensional model.

The dimensional model must contain a date dimension. There is no existing data source for the date dimension. The Litware fiscal year matches the calendar year. The date dimension must always contain dates from 2010 through the end of the current year.

The product pricing group logic must be maintained by the analytics engineers in a single location. The pricing group data must be made available in the data store for T-SQL queries and in the default semantic model. The following logic must be used:

- List prices that are less than or equal to 50 are in the low pricing group.
- List prices that are greater than 50 and less than or equal to 1,000 are in the medium pricing group.
- List prices that are greater than 1,000 are in the high pricing group.

### Security Requirements

Only Fabric administrators and the analytics team must be able to see the Fabric items created as part of the PoC. Litware identifies the following security requirements for the Fabric items in the AnalyticsPOC workspace:

- Fabric administrators will be the workspace administrators.
- The data engineers must be able to read from and write to the data store. No access must be granted to datasets or reports.
- The analytics engineers must be able to read from, write to, and create schemas in the data store. They also must be able to create and share semantic models with the data analysts and view and modify all reports in the workspace.
- The data scientists must be able to read from the data store, but not write to it. They will access the data by using a Spark notebook.
- The data analysts must have read access to only the dimensional model objects in the data store. They also must have access to create Power BI reports by using the semantic models created by the analytics engineers.
- The date dimension must be available to all users of the data store.
- The principle of least privilege must be followed.

Both the default and custom semantic models must include only tables or views from the dimensional model in the data store. Litware already has the following Microsoft Entra security groups:

- **FabricAdmins:** Fabric administrators
- **AnalyticsTeam:** All the members of the analytics team
- **DataAnalysts:** The data analysts on the analytics team
- **DataScientists:** The data scientists on the analytics team
- **DataEngineers:** The data engineers on the analytics team
- **AnalyticsEngineers:** The analytics engineers on the analytics team

### Report Requirements

The data analysts must create a customer satisfaction report that meets the following requirements:

- Enables a user to select a product to filter customer survey responses to only those who have purchased that product.
- Displays the average overall satisfaction score of all the surveys submitted during the last 12 months up to a selected date.
- Shows data as soon as the data is updated in the data store.
- Ensures that the report and the semantic model only contain data from the current and previous year.
- Ensures that the report respects any table-level security specified in the source data store.
- Minimizes the execution time of report queries.

---
## Q5

![Q5](/question-images/q1-50/5.png)


You need to assign permissions for the data store in the AnalyticsPOC workspace. The solution must meet the security requirements.

**Which additional permissions should you assign when you share the data store?** To answer, select the appropriate options in the answer area.

**NOTE:** Each correct selection is worth one point.

## Answer Area

Each of the three groups has a dropdown with the same three options:

- Build Reports on the default dataset
- Read All Apache Spark
- Read All SQL analytics endpoint data

| Group | Selection |
|---|---|
| DataEngineers | *(dropdown)* |
| DataAnalysts | *(dropdown)* |
| DataScientists | *(dropdown)* |

## Q6

![Q6](/question-images/q1-50/6.png)

### 1. Extracted Question Summary

* **Case Study Context (Litware, Inc.):**
* **Available Data:** Customer satisfaction surveys contain `Survey`, `Question`, and `Response` tables. For each survey submitted, one row is added to `Survey`, and one row is added to `Response` for each question in the survey (the third question is an overall satisfaction score).


* **Report Requirements:** *"Displays the average overall satisfaction score of all the surveys submitted during the last 12 months up to a selected date."* and *"Minimizes the execution time of report queries."*




* **Question:** You need to create a DAX measure to calculate the average overall satisfaction score. How should you complete the DAX code?


```dax
Rolling 12 Overall Satisfaction =
VAR NumberOfMonths = 12
VAR LastCurrentDate = MAX ( 'Date' [Date] )
VAR Period = DATESINPERIOD ( 'Date' [Date], LastCurrentDate, - NumberOfMonths, MONTH )
VAR Result =
    CALCULATE (
        [Dropdown 1]
        [Dropdown 2]
        'Survey Question'[Question Title] = "Overall Satisfaction"
    )
RETURN
    Result

```


* **Dropdown Options:**
* **Dropdown 1 (Expression inside `CALCULATE`):**
* `AVERAGE('Survey'[Response Value]),`
* `AVERAGEA('Question'[Question Text]),`
* `AVERAGEX(VALUES('Survey'[Customer Key]),`


* **Dropdown 2 (Filter argument inside `CALCULATE`):**
* `LastCurrentDate,`
* `NumberOfMonths,`
* `Period,`




* **Visible Answer Key / Highlight in Screenshot:** None visible (both dropdown menus are open with no option selected yet).



---

### 2. Correct Answer

* **Dropdown 1:** **`AVERAGE('Survey'[Response Value]),`**
* **Dropdown 2:** **`Period,`**

Completed DAX measure:

```dax
Rolling 12 Overall Satisfaction =
VAR NumberOfMonths = 12
VAR LastCurrentDate = MAX ( 'Date' [Date] )
VAR Period = DATESINPERIOD ( 'Date' [Date], LastCurrentDate, - NumberOfMonths, MONTH )
VAR Result =
    CALCULATE (
        AVERAGE('Survey'[Response Value]),
        Period,
        'Survey Question'[Question Title] = "Overall Satisfaction"
    )
RETURN
    Result

```

---

### 3. Official Microsoft Justification

* **Rolling Time-Intelligence Pattern in DAX (`DATESINPERIOD` + `CALCULATE` — Design and Build Semantic Models Domain):**
1. **Aggregation Expression (`AVERAGE('Survey'[Response Value]),`):**
* The first argument of `CALCULATE(<expression>, <filter1>, <filter2>, ...)` must be a complete scalar expression returning a single value.


* `'Survey'[Response Value]` holds the numeric satisfaction score recorded for each survey response, and the third filter argument (`'Survey Question'[Question Title] = "Overall Satisfaction"`) narrows the evaluation context down to only the overall satisfaction question rows—meaning `AVERAGE('Survey'[Response Value])` directly calculates the arithmetic mean of all submitted overall satisfaction responses in the window.




2. **Rolling 12-Month Filter Table (`Period,`):**
* The `Period` variable is already defined above `CALCULATE` using `DATESINPERIOD('Date'[Date], LastCurrentDate, - NumberOfMonths, MONTH)`, which returns a single-column table of dates spanning the trailing 12 months ending on `LastCurrentDate`.


* Passing **`Period,`** as a filter argument inside `CALCULATE` overrides the visual's single selected date context with that 12-month rolling date table—directly fulfilling *"Displays the average overall satisfaction score of all the surveys submitted during the last 12 months up to a selected date"*.







---

### 4. Distractor Analysis (Why Others Are Wrong)

* **Dropdown 1 — `AVERAGEA('Question'[Question Text]),`:** Invalid because `[Question Text]` is a text column containing the wording of the survey question rather than the numeric satisfaction score, and `AVERAGEA` treats non-empty text strings as `0` rather than computing an average score.


* **Dropdown 1 — `AVERAGEX(VALUES('Survey'[Customer Key]),`:** Incomplete syntax—`AVERAGEX(<table>, <expression>)` requires a second expression argument before its closing parenthesis, whereas this option leaves the parenthesis open after the first argument. Furthermore, averaging across distinct customers (`VALUES('Survey'[Customer Key])`) would weight by customer rather than calculating *"the average overall satisfaction score of all the surveys submitted"* (a customer can submit multiple surveys after different purchases).


* **Dropdown 2 — `LastCurrentDate,`:** A scalar date value (`MAX('Date'[Date])`), not a filter table or boolean filter predicate—passing a bare scalar variable as a `CALCULATE` filter argument raises a DAX syntax/semantic error, and it would only represent a single day rather than a 12-month rolling window.


* **Dropdown 2 — `NumberOfMonths,`:** A scalar integer (`12`), not a valid `CALCULATE` filter table/predicate—passing `12` directly into `CALCULATE` causes a DAX error.



---

### 5. Exam Keyword / Trap Alert

* **Trigger Phrases:** *"average overall satisfaction score of all the surveys submitted during the last 12 months up to a selected date"* + `VAR Period = DATESINPERIOD(...)`.


* **DAX `CALCULATE` Pattern Rule on DP-600:**
* Always pass a **complete scalar aggregation** (`AVERAGE('Survey'[Response Value])`) as the first argument of `CALCULATE`, and pass the **table variable returned by `DATESINPERIOD` (`Period`)**—not scalar variables (`LastCurrentDate` or `NumberOfMonths`)—as the date filter argument.


## Q7

![Q7](/question-images/q1-50/7.png)

### 1. Extracted Question Summary

* **Case Study Context (Litware, Inc.):**
* **User Problem:** *"Product data is often classified into three pricing groups: high, medium, and low. This logic is implemented in several databases and semantic models, but the logic does NOT always match across implementations."*
* **Technical & Business Requirements:**
* *"The product pricing group logic must be maintained by the analytics engineers in a single location. The pricing group data must be made available in the data store for T-SQL queries and in the default semantic model. The following logic must be used:"*
* *List prices that are less than or equal to 50 are in the low pricing group.*
* *List prices that are greater than 50 and less than or equal to 1,000 are in the medium pricing group.*
* *List prices that are greater than 1,000 are in the high pricing group.*




* **Data Store Type:** Lakehouse (`AnalyticsPOC` data store, queried via its SQL analytics endpoint).


* **Question:** You need to resolve the issue with the pricing group classification. How should you complete the T-SQL statement?
```sql
CREATE [Dropdown 1] [dbo].[ProductsWithPricingGroup]
AS
SELECT ProductId,
    ProductName,
    ProductCategory,
    ListPrice,
    [Dropdown 2]
        WHEN ListPrice <= 50 THEN 'low'
        [Dropdown 3]
        WHEN ListPrice > 1000 THEN 'high'
    END AS PricingGroup
FROM dbo.Products

```


* **Dropdown Options:**
* **Dropdown 1:** `FUNCTION`, `PROCEDURE`, `TABLE`, `VIEW`
* **Dropdown 2:** `CASE`, `COALESCE`, `IIF`, `SET`
* **Dropdown 3:**
* `WHEN(ListPrice > 50 AND ListPrice < 1000) THEN 'medium'`
* `WHEN(ListPrice >= 50 AND ListPrice < 1000) THEN 'medium'`
* `WHEN ListPrice BETWEEN 50 AND 1000) THEN 'medium'`







---

### 2. Correct Answer

* **Dropdown 1:** **`VIEW`**
* **Dropdown 2:** **`CASE`**
* **Dropdown 3:** **`WHEN(ListPrice > 50 AND ListPrice < 1000) THEN 'medium'`** *(Note on the exam item's `<= 1000` vs. `< 1000` typo explained below)*

Completed T-SQL statement:

```sql
CREATE VIEW [dbo].[ProductsWithPricingGroup]
AS
SELECT ProductId,
    ProductName,
    ProductCategory,
    ListPrice,
    CASE
        WHEN ListPrice <= 50 THEN 'low'
        WHEN(ListPrice > 50 AND ListPrice < 1000) THEN 'medium'
        WHEN ListPrice > 1000 THEN 'high'
    END AS PricingGroup
FROM dbo.Products

```

---

### 3. Official Microsoft Justification

* **Centralizing Business Logic in a Lakehouse SQL Analytics Endpoint View (Prepare Data / Data Modeling Domain):**
1. **Dropdown 1 $\rightarrow$ `VIEW`:**
* In a Fabric Lakehouse's **SQL analytics endpoint**, **`VIEW`** is the only supported `CREATE ... AS SELECT` object type (T-SQL `CREATE TABLE` / `CREATE TABLE AS SELECT` is not supported in a Lakehouse SQL analytics endpoint, and `FUNCTION` / `PROCEDURE` do not use `CREATE <type> [dbo].[Name] AS SELECT ...` syntax without parameters or `BEGIN...END`).
* Exposing `dbo.ProductsWithPricingGroup` as a **view** centralizes the pricing classification logic in a single location (`AnalyticsPOC` Lakehouse) and makes it immediately queryable via **T-SQL** as well as selectable into semantic models—fulfilling *"maintained by the analytics engineers in a single location"* and *"made available in the data store for T-SQL queries and in the default semantic model"*.




2. **Dropdown 2 $\rightarrow$ `CASE`:**
* The subsequent lines (`WHEN ListPrice <= 50 THEN 'low' ... END AS PricingGroup`) form a searched T-SQL **`CASE`** expression—neither `COALESCE`, `IIF`, nor `SET` uses `WHEN ... THEN ... END` branches.




3. **Dropdown 3 $\rightarrow$ `WHEN(ListPrice > 50 AND ListPrice < 1000) THEN 'medium'`:**
* Look closely at the three choices in Dropdown 3:


* Because `WHEN ListPrice <= 50 THEN 'low'` already handles `50` and below, the lower bound of `'medium'` must strictly be **`ListPrice > 50`** (eliminating `>= 50` and `BETWEEN 50 AND 1000`, both of which overlap at `50` and `BETWEEN` also carries an unmatched closing parenthesis `)` in the dropdown text).


* *Exam Typo Note:* The case study text states *"greater than 50 and less than or equal to 1,000"*, whereas the Microsoft exam item's answer option was written with `< 1000` instead of `<= 1000`. Even with that slight upper-boundary typo in the exam's dropdown string, **`WHEN(ListPrice > 50 AND ListPrice < 1000) THEN 'medium'`** is the only syntactically valid choice with the correct lower bound (`> 50`).









---

### 4. Distractor Analysis (Why Others Are Wrong)

* **Dropdown 1 — `FUNCTION` / `PROCEDURE` / `TABLE`:**
* `TABLE`: A Lakehouse SQL analytics endpoint is read-only for physical tables (tables are created via Spark/Pipelines/Dataflows in OneLake, not `CREATE TABLE ... AS SELECT` in T-SQL).
* `FUNCTION`: Inline table-valued functions require parentheses `()` after the function name and a `RETURNS TABLE AS RETURN (...)` clause.
* `PROCEDURE`: Stored procedures are not supported in a Fabric Lakehouse SQL analytics endpoint (and do not use `CREATE PROCEDURE [name] AS SELECT ...`).


* **Dropdown 2 — `COALESCE` / `IIF` / `SET`:** None of these T-SQL keywords open a multi-branch `WHEN ... THEN ... END` conditional block.


* **Dropdown 3 — `WHEN(ListPrice >= 50 AND ListPrice < 1000) THEN 'medium'`:** Uses `>= 50` instead of `> 50` (contradicting *"greater than 50"* in the specification).


* **Dropdown 3 — `WHEN ListPrice BETWEEN 50 AND 1000) THEN 'medium'`:** `BETWEEN 50 AND 1000` is inclusive of `50` (violating *"greater than 50"*) and has a stray closing parenthesis `)` with no opening parenthesis.



---

### 5. Exam Keyword / Trap Alert

* **Trigger Phrases:** *"maintained by the analytics engineers in a single location"* + *"made available in the data store for T-SQL queries and in the default semantic model"* + `CREATE [___] [dbo].[ProductsWithPricingGroup] AS SELECT ...`.


* **T-SQL Logic Centralization Rule on DP-600:**
* Centralizing reusable T-SQL column logic in a Lakehouse SQL analytics endpoint $\rightarrow$ **`CREATE VIEW`** + **`CASE`** + **`WHEN(ListPrice > 50 AND ListPrice < 1000) THEN 'medium'`**.


## Q8

![Q8](/question-images/q1-50/8.png)

### 1. Extracted Question Summary

* **Case Study Context (Litware, Inc.):**
* **Available Data:** Customer data originates from a Customer relationship management (CRM) system and has a total size of **50 MB**.


* **Planned Changes & Ingestion Requirements:**
* *"Whenever possible, the data engineers will use low-code tools for data ingestion."*


* *"Data will be loaded without transformation in one area of the AnalyticsPOC data store. The data will then be cleansed, merged, and transformed into a dimensional model"*.






* **Question:** What should you recommend using to ingest the customer data into the data store in the `AnalyticsPOC` workspace?


* **Options:**
* **A.** a stored procedure
* **B.** a pipeline that contains a KQL activity
* **C.** a Spark notebook
* **D.** a dataflow




* **Visible Answer Key / Highlight in Screenshot:** `Answer: D` is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Correct Answer:** **D: a dataflow**


* **Verification:** The displayed answer key (**D: a dataflow**) is **correct**. Three specific constraints from the Litware case study converge directly on **Dataflow (Gen2)**:


1. **Low-Code Tool Mandate:** Litware explicitly states *"Whenever possible, the data engineers will use low-code tools for data ingestion"*—eliminating code-first tools like a Spark notebook (`C`) or T-SQL stored procedure (`A`).


2. **Small Data Volume (50 MB) & CRM Connectivity:** At **50 MB**, customer data from the CRM system sits well within Dataflow Gen2's sweet spot for Power Query connectors and low-code ingestion into a Fabric Lakehouse.


3. **Lakehouse Destination Compatibility:** The `AnalyticsPOC` data store is a Lakehouse, which does not support stored procedures (`A`) and does not use KQL Eventhouse activities (`B`).





---

### 3. Official Microsoft Justification

* **Choosing Ingestion Tools in Microsoft Fabric (Prepare Data / Data Ingestion Domain):**
1. **Dataflow Gen2 (`D`) for Low-Code Ingestion:**
* **Dataflow Gen2** provides a visual, low-code Power Query interface with native connectors for CRM platforms (such as Dynamics 365 / Dataverse / Salesforce) and native output destinations to a **Fabric Lakehouse** (`AnalyticsPOC`).


* For small-to-medium datasets (~50 MB) where the engineering team requires a **low-code ingestion** experience without writing PySpark or T-SQL scripts, Dataflow Gen2 directly satisfies the architectural requirement.







---

### 4. Distractor Analysis (Why Others Are Wrong)

* **A. a stored procedure:** Two disqualifiers: (1) a Fabric **Lakehouse** does not support stored procedures (stored procedures apply to Warehouses or SQL databases), and (2) writing T-SQL stored procedures violates the requirement to use **low-code tools** for data ingestion.


* **B. a pipeline that contains a KQL activity:** KQL activities target **Eventhouses / KQL databases** for real-time streaming telemetry—Litware's `AnalyticsPOC` data store is a **Lakehouse** ingesting batch CRM data (50 MB), not a KQL database.


* **C. a Spark notebook:** While a Spark notebook can technically ingest data into a Lakehouse, writing PySpark/Scala code is a **pro-code** approach that directly contradicts Litware's explicit rule: *"Whenever possible, the data engineers will use low-code tools for data ingestion"*.



---

### 5. Fabric Ingestion Tool Selection Matrix (DP-600 Quick Reference)

| Ingestion Tool | Coding Paradigm | Best Workload / Volume Profile | Fits Litware Customer Data (50 MB CRM)? |
| --- | --- | --- | --- |
| **Dataflow Gen2 (`D`)** | **Low-code** (Power Query UI) | Small-to-medium batch volumes (e.g., 50 MB–a few GB), SaaS/CRM connectors, visual staging | **Yes (Exact match)**

 |
| **Data Pipeline (`Copy data`)** | Low-code / No-code | High-volume raw binary/tabular copy (e.g., 500 GB SurveyMonkey files) at scale | Not offered as a `Copy data` option here |
| **Spark Notebook (`C`)** | Pro-code (PySpark / Scala / SQL) | Complex custom transformations, semi-structured parsing, massive big-data scale | No (violates low-code rule)

 |
| **Stored Procedure (`A`)** | Pro-code (T-SQL) | In-warehouse T-SQL transformations inside a **Fabric Warehouse** (unsupported in Lakehouse) | No (unsupported in Lakehouse & not low-code)

 |

---

### 6. Exam Keyword / Trap Alert

* **Trigger Phrases:** Litware case study + *"Customer data ... 50 MB"* + *"Whenever possible, the data engineers will use low-code tools for data ingestion"* + *"ingest the customer data into the data store in the AnalyticsPOC workspace"*.


* **Ingestion Tool Rule on DP-600:**
* **Low-code data ingestion + small/medium CRM source (50 MB) into a Lakehouse** $\rightarrow$ **a dataflow** (**Option D**).


## Q9

![Q9](/question-images/q1-50/9.png)

### 1. Extracted Question Summary

* **Case Study Context (Litware, Inc.):**
* **User Problems:** *"The analytics team has large volumes of data, some of which is semi-structured. The team wants to use Fabric to create a new data store."*
* **Planned Changes:** *"The following will be created in the AnalyticsPOC workspace: A data store (type to be decided), A custom semantic model, A default semantic model, Interactive reports."*
* **Technical Requirements:**
* Read access by using **T-SQL or Python**
* **Semi-structured and unstructured data**
* **Row-level security (RLS)** for users executing T-SQL queries
* Files loaded by the data engineers to OneLake will be stored in the **Parquet** format and will meet **Delta Lake** specifications
* Data will be loaded without transformation in one area of the `AnalyticsPOC` data store, and then cleansed, merged, and transformed into a dimensional model






* **Question:** Which type of data store should you recommend in the `AnalyticsPOC` workspace?
* **Options:**
* **A.** a data lake
* **B.** a warehouse
* **C.** a lakehouse
* **D.** an external Hive metastore


* **Visible Answer Key / Highlight in Screenshot:** `Answer: C` is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Correct Answer:** **C: a lakehouse**


* **Verification:** The displayed answer key (**C: a lakehouse**) is **correct**. Every technical constraint in the Litware case study maps directly to the architecture of a **Microsoft Fabric Lakehouse**:


1. **Semi-structured and unstructured data + raw landing zone:** A Fabric Lakehouse separates storage into a **`Files/`** area (for landing raw, semi-structured, and unstructured files without transformation) and a **`Tables/`** area (for managed Delta Lake tables).


2. **Dual-engine read access (Python/Spark + T-SQL):** A Lakehouse supports native Apache Spark (**Python**) read/write operations alongside an automatically generated **SQL analytics endpoint** that supports **T-SQL** queries, views, and **Row-Level Security (RLS)**.


3. **Automatic Default Semantic Model:** Creating a Lakehouse in Fabric automatically provisions an accompanying **default semantic model** (plus allows custom Direct Lake semantic models), matching Litware's `AnalyticsPOC` workspace plan.





---

### 3. Official Microsoft Justification

* **Choosing a Fabric Data Store (`Lakehouse` vs. `Warehouse` — Prepare Data / Analytics Architecture Domain):**
1. **Support for Semi-Structured & Unstructured Data (`Files/` + `Tables/`):**
* Unlike a Fabric Data Warehouse—which stores only structured relational tables—a **Fabric Lakehouse** provides a managed `Files/` directory for raw/unstructured/semi-structured files and a `Tables/` directory for ACID-compliant **Delta Lake** tables.




2. **Multi-Language & Security Requirements:**
* Data scientists and data engineers can read and transform data using **Python** (Apache Spark notebooks).


* Data analysts and reporting tools can query the curated Delta tables via **T-SQL** through the Lakehouse's **SQL analytics endpoint**, where granular object permissions and **Row-Level Security (RLS)** can be enforced.







---

### 4. Distractor Analysis (Why Others Are Wrong)

* **A. a data lake:** Raw cloud object storage (such as Azure Data Lake Storage Gen2) is not a native Microsoft Fabric workspace item and does not natively provide a built-in T-SQL query endpoint, T-SQL Row-Level Security (RLS), or an integrated default Power BI semantic model.


* **B. a warehouse:** A Fabric Data Warehouse is designed strictly for **structured** relational tables manipulated via T-SQL—it does **not** support storing unstructured/semi-structured files (`Files/` folder) or writing directly via Python/Spark.


* **D. an external Hive metastore:** An external Hive metastore (such as Azure HDInsight or Azure Databricks Hive metastore) is an external Spark catalog configuration, not a native Microsoft Fabric data store with built-in OneLake storage, T-SQL endpoint RLS, and a default semantic model.



---

### 5. Fabric Lakehouse vs. Warehouse Decision Matrix (DP-600 Quick Reference)

| Architectural Requirement | Fabric Lakehouse (`C`) | Fabric Warehouse (`B`) |
| --- | --- | --- |
| **Supported Data Types** | Structured (Delta tables), **semi-structured, and unstructured** (`Files/`) | Structured relational tables only |
| **Primary Compute Engines** | **Apache Spark (Python, Scala, Spark SQL, R)** + read-only T-SQL endpoint | **Full T-SQL** (DML & DDL) |
| **T-SQL Row-Level Security (RLS)** | **Yes** (on the SQL analytics endpoint) | Yes |
| **Raw Landing + Curated Zone in One Item** | **Yes** (`Files/` raw zone $\rightarrow$ `Tables/` dimensional model) | No (tables/schemas only) |
| **Default Semantic Model Provisioned** | **Yes** | Yes |

---

### 6. Exam Keyword / Trap Alert

* **Trigger Phrases:** *"Semi-structured and unstructured data"* + *"Read access by using T-SQL or Python"* + *"Row-level security (RLS) for users executing T-SQL queries"* + *"loaded without transformation in one area ... then cleansed, merged, and transformed into a dimensional model"*.


* **Data Store Selection Rule on DP-600:**
* Whenever a scenario requires **both Python/Spark and T-SQL** OR involves **semi-structured/unstructured data** alongside Delta tables, select **a lakehouse** (**Option C**).


## Q60

![Q60](/question-images/q51-100/60.png)

### 1. Extracted Question Summary

* **Case Study Context (Litware, Inc.):**
* **Existing Fabric Environment:** *"Litware has been using a Microsoft Power BI tenant for three years. Litware has NOT enabled any Fabric capacities and features."*


* **Planned Changes:** *"Litware plans to enable Fabric features in the existing tenant. The analytics team will create a new data store as a proof of concept (PoC). The remaining Liware [sic] users will only get access to the Fabric features once the PoC is complete. The PoC will be completed by using a Fabric trial capacity"*.


* **Security Requirements:**
* *"Only Fabric administrators and the analytics team must be able to see the Fabric items created as part of the PoC."*


* Existing Microsoft Entra security groups include `FabricAdmins` and `AnalyticsTeam` (all members of the analytics team).






* **Question:** You need to recommend a solution to prepare the tenant for the PoC. Which **two** actions should you recommend performing from the **Fabric Admin portal**?


* **Options:**
* **A.** Enable the Users can try Microsoft Fabric paid features option for the entire organization.
* **B.** Enable the Users can try Microsoft Fabric paid features option for specific security groups.
* **C.** Enable the Allow Azure Active Directory guest users to access Microsoft Fabric option for specific security groups.
* **D.** Enable the Users can create Fabric items option and exclude specific security groups.
* **E.** Enable the Users can create Fabric items option for specific security groups.




* **Visible Answer Key / Highlight in Screenshot:** `Answer: BE` is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Correct Answers:** **B** and **E**


* **B:** Enable the **Users can try Microsoft Fabric paid features** option for **specific security groups**.
* **E:** Enable the **Users can create Fabric items** option for **specific security groups**.


* **Verification:** The displayed answer key (**BE**) is **correct**. Two specific requirements from the Litware case study map one-to-one onto those two tenant settings in `Admin portal -> Tenant settings`:


1. **Fabric Trial Capacity Requirement $\rightarrow$ Option B:** Litware states *"The PoC will be completed by using a Fabric trial capacity"* and *"The remaining Litware users will only get access to the Fabric features once the PoC is complete."* In the Fabric Admin portal, starting a self-service Microsoft Fabric trial capacity is controlled by the tenant setting **Users can try Microsoft Fabric paid features**, which must be scoped to **specific security groups** (`AnalyticsTeam` / `FabricAdmins`) rather than the entire organization.


2. **Scoped Fabric Item Creation Requirement $\rightarrow$ Option E:** Litware has not enabled any Fabric features yet and requires that *only* the analytics team and Fabric administrators participate in the PoC while the rest of the organization remains blocked until the PoC finishes. Enabling **Users can create Fabric items** for **specific security groups** (`AnalyticsTeam` and `FabricAdmins`) unlocks Fabric item creation (`Lakehouse`, `Notebooks`, `Pipelines`, `Dataflows Gen2`) strictly for the PoC team.





---

### 3. Official Microsoft Justification

* **Enabling Microsoft Fabric & Trial Capacities in Tenant Settings (Administer and Govern Fabric Domain):**
1. **`Users can create Fabric items` (Scoped to Specific Security Groups — `E`):**
* In a legacy Power BI tenant where Fabric has not yet been turned on, Fabric administrators enable Fabric capabilities under **Admin portal $\rightarrow$ Tenant settings $\rightarrow$ Microsoft Fabric $\rightarrow$ Users can create Fabric items**.


* Selecting **Specific security groups** (assigning `AnalyticsTeam` and `FabricAdmins`) ensures general Litware business users cannot create or see Fabric workloads during the PoC.




2. **`Users can try Microsoft Fabric paid features` (Scoped to Specific Security Groups — `B`):**
* Because Litware has purchased zero F-SKU capacities and explicitly plans to run the PoC on a **Fabric trial capacity**, users on the analytics team must be permitted to start a Fabric trial.


* Enabling **Users can try Microsoft Fabric paid features** for **Specific security groups** grants trial-activation rights exclusively to the PoC groups while preventing unauthorized trial spin-ups across the rest of the organization.







---

### 4. Distractor Analysis (Why Others Are Wrong)

* **A. Enable the Users can try Microsoft Fabric paid features option for the entire organization:** Violates Litware's governance requirement that *"The remaining Litware users will only get access to the Fabric features once the PoC is complete"*—opening trial creation to the entire organization lets any employee spin up unmanaged Fabric trial capacities.


* **C. Enable the Allow Azure Active Directory guest users to access Microsoft Fabric option for specific security groups:** Irrelevant to the scenario—all PoC participants (`FabricAdmins` and `AnalyticsTeam`) are internal Litware employees in Microsoft Entra ID; no external B2B guest users are mentioned anywhere in the case study.


* **D. Enable the Users can create Fabric items option and exclude specific security groups:** Backwards access logic—enabling for the whole organization except excluded groups would grant Fabric access to general Litware employees (whom Litware explicitly wants blocked until the PoC finishes) and require maintaining an exclusion list of every non-analytics group in the company.



---

### 5. Fabric Tenant Settings Quick Reference (DP-600)

| Tenant Setting (`Admin portal -> Tenant settings`) | Purpose | Scope for Litware PoC |
| --- | --- | --- |
| **`Users can create Fabric items` (`E`)** | Turns on Microsoft Fabric experiences (`Lakehouse`, `Warehouse`, `Notebooks`, `Pipelines`) in the tenant | **Specific security groups** (`AnalyticsTeam`, `FabricAdmins`)

 |
| **`Users can try Microsoft Fabric paid features` (`B`)** | Allows eligible users to start a 60-day **Fabric trial capacity** without an existing F-SKU | **Specific security groups** (`AnalyticsTeam`, `FabricAdmins`)

 |
| **`Allow Microsoft Entra guest users to access Microsoft Fabric` (`C`)** | Controls external B2B guest user access to Fabric items | Not needed (internal PoC only)

 |

---

### 6. Exam Keyword / Trap Alert

* **Trigger Phrases:** Litware case study + *"NOT enabled any Fabric capacities and features"* + *"remaining Litware users will only get access ... once the PoC is complete"* + *"completed by using a Fabric trial capacity"*.
* **Tenant Onboarding Rule on DP-600:**
* **Scoped Fabric rollout** $\rightarrow$ **`Users can create Fabric items`** for **specific security groups** (**Option E**).
* **Scoped Fabric trial capacity** $\rightarrow$ **`Users can try Microsoft Fabric paid features`** for **specific security groups** (**Option B**).



## Q61

![Q61](/question-images/q51-100/61.png)

### 1. Extracted Question Summary

* **Case Study Context (Litware, Inc.):**
* **Available Data & Scale:** Customer satisfaction surveys total **500 GB** (stored as Delta tables in the `AnalyticsPOC` Lakehouse).
* **Report Requirements (Key Clauses):**
* *"Shows data as soon as the data is updated in the data store."*
* *"Ensures that the report and the semantic model only contain data from the current and previous year."*
* *"Ensures that the report respects any table-level security specified in the source data store."* (Alongside *"Row-level security (RLS) for users executing T-SQL queries"* on the SQL analytics endpoint.)
* *"Minimizes the execution time of report queries."*




* **Question:** You need to design a semantic model for the customer satisfaction report. Which **data source authentication method** and **mode** should you use?
* **Dropdown Options:**
* **Authentication method:** `Basic authentication`, `Service principal authentication`, `Single sign-on (SSO) authentication`
* **Mode:** `Direct Lake`, `DirectQuery`, `Import`


* **Visible Answer Key / Highlight in Screenshot:** None visible (both dropdown menus are open with no option selected yet).



---

### 2. Correct Answer

* **Authentication method:** **`Single sign-on (SSO) authentication`**
* **Mode:** **`Direct Lake`**

---

### 3. Official Microsoft Justification

* **Designing High-Performance Semantic Models with Source Security Enforcement (Design and Build Semantic Models Domain):**
1. **Mode $\rightarrow$ `Direct Lake`:**
* **Immediate Data Freshness:** Direct Lake loads Delta Lake Parquet columns directly from OneLake into the VertiPaq memory engine without requiring a scheduled semantic model refresh—satisfying *"Shows data as soon as the data is updated in the data store"*.


* **Query Performance at Scale (500 GB):** Unlike `DirectQuery` (which translates every visual interaction into T-SQL queries against the SQL endpoint and incurs high query latency on a 500 GB dataset), `Direct Lake` delivers near-`Import` in-memory VertiPaq query speed—satisfying *"Minimizes the execution time of report queries"*.




2. **Authentication method $\rightarrow$ `Single sign-on (SSO) authentication`:**
* When a Direct Lake semantic model uses **Single sign-on (SSO)** (defaulting to the viewing user's Microsoft Entra identity), queries execute under the report consumer's own credentials against the Lakehouse / SQL analytics endpoint.


* By contrast, a fixed identity (such as a Service Principal or Basic credentials) bypasses end-user identity propagation in Direct Lake. Enabling **SSO** ensures that **table-level/object-level permissions and Row-Level Security (RLS)** defined in the source `AnalyticsPOC` data store are dynamically enforced for each report user—directly fulfilling *"Ensures that the report respects any table-level security specified in the source data store"*.







---

### 4. Distractor Analysis (Why Others Are Wrong)

* **Authentication method — `Service principal authentication`:** Runs all Direct Lake queries under a single non-human application identity rather than passing through the viewing user's identity, which prevents per-user source table-level security and RLS enforcement on the Lakehouse SQL analytics endpoint.


* **Authentication method — `Basic authentication`:** Username/password authentication is unsupported for Microsoft Fabric OneLake / Lakehouse endpoints (which require Microsoft Entra ID authentication) and cannot propagate individual user identities for source security.


* **Mode — `Import`:** Requires scheduled or triggered dataset refreshes rather than showing data immediately as soon as OneLake Delta tables update, and importing 500 GB of survey data duplicates storage and consumes heavy refresh memory/capacity.


* **Mode — `DirectQuery`:** Although DirectQuery shows real-time updates and honors SSO source security, every visual query must translate into live T-SQL queries against the SQL analytics endpoint—resulting in significantly slower report query execution times than `Direct Lake` and failing *"Minimizes the execution time of report queries"*.



---

### 5. Storage Mode & Authentication Trade-Offs (DP-600 Quick Reference)

| Requirement from Litware Case Study | `Direct Lake` + `SSO` | `Import` | `DirectQuery` + `SSO` |
| --- | --- | --- | --- |
| **Shows data as soon as updated in OneLake** | **Yes** (automatic framing on Delta commit) | No (requires model refresh) | Yes |
| **Minimizes report query execution time (500 GB)** | **Yes** (in-memory VertiPaq transcoding) | Yes | No (live T-SQL overhead per visual) |
| **Respects source table-level / row-level security** | **Yes** (via **SSO** user identity propagation; falls back to DirectQuery when SQL endpoint RLS/OLS applies) | No (model owner identity reads all data at refresh) | Yes |

---

### 6. Exam Keyword / Trap Alert

* **Trigger Phrases:** *"Shows data as soon as the data is updated in the data store"* + *"respects any table-level security specified in the source data store"* + *"Minimizes the execution time of report queries"*.


* **Direct Lake Security & Performance Rule on DP-600:**
* **Real-time OneLake updates + fast VertiPaq query speed** $\rightarrow$ **`Direct Lake`**.


* **Enforcing source Lakehouse table-level security / RLS per viewer** $\rightarrow$ **`Single sign-on (SSO) authentication`**.


## Q62

![Q62](/question-images/q51-100/62.png)

### 1. Extracted Question Summary

* **Case Study Context (Litware, Inc.):**
* **Technical Requirements:**
* *"The dimensional model must contain a date dimension. There is no existing data source for the date dimension. The Litware fiscal year matches the calendar year. The date dimension must always contain dates from 2010 through the end of the current year."*


* *"The data load process must ensure that the raw and cleansed data is updated completely before populating the dimensional model"*




* **Data Store Context:** `AnalyticsPOC` data store (Note the critical exam bank discrepancy analyzed below regarding `Warehouse` vs. `Lakehouse` for Option D).


* **Question:** You need to implement the date dimension in the data store. The solution must meet the technical requirements. What are **two** ways to achieve the goal? (Each correct answer presents a complete solution.)
* **Options:**
* **A.** Populate the date dimension table by using a dataflow.
* **B.** Populate the date dimension table by using a Copy activity in a pipeline.
* **C.** Populate the date dimension view by using T-SQL.
* **D.** Populate the date dimension table by using a Stored procedure activity in a pipeline.


* **Visible Answer Key / Highlight in Screenshot:** `Answer: AD` is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Exam Answer Key:** **A** and **D** (`AD`)


* **Verification & Critical Technical Nuance:**
1. **Why `A` (`Populate the date dimension table by using a dataflow`) is unequivocally correct:** Because *"There is no existing data source for the date dimension"*, you must **generate** the calendar rows dynamically (`2010-01-01` through `December 31` of `DateTime.LocalNow()`). A **Dataflow (Gen2)** using Power Query's `List.Dates` function easily generates a synthetic calendar table from scratch and writes it directly to a physical Delta table in the data store—and also fits Litware's low-code preference.


2. **Why the Exam Bank Keys `D` (`Populate the date dimension table by using a Stored procedure activity in a pipeline`)—and the Architectural Caveat to Watch Out For:**
* **How Microsoft's Question Author Designed It:** Between `B` (`Copy activity`, which requires an external source dataset to copy *from*, contradicting *"There is no existing data source"*), `C` (`date dimension view`, which does not store a physical table and has no underlying date table to query), and `D` (`Stored procedure activity`), **D** is the only remaining option that generates and populates a physical **table** without an external source (using a T-SQL recursive CTE or `GENERATE_SERIES` loop inside a stored procedure).


* **Important Real-World / Fabric Caveat:** As noted in our earlier Litware questions, a Fabric **Lakehouse** does not natively execute T-SQL `CREATE PROCEDURE` objects (whereas a Fabric **Warehouse** does). In this specific DP-600 question item, the exam author either assumed a Warehouse-capable T-SQL stored procedure or treated `D` as the intended T-SQL table-population mechanism by process of elimination against `B` and `C`. On the actual exam, select **A** and **D**.







---

### 3. Official Microsoft Justification

* **Generating a Synthetic Date Dimension in Microsoft Fabric (Prepare Data / Data Modeling Domain):**
1. **Synthetic Calendar Generation via Dataflow Gen2 (`A`):**
* When no upstream source table exists for a date dimension, Power Query (`List.Dates(#date(2010,1,1), Duration.Days(Date.EndOfYear(DateTime.Date(DateTime.LocalNow())) - #date(2010,1,1)) + 1, #duration(1,0,0,0))`) generates every date dynamically through the end of the current year and loads the resulting columns (`Year`, `Quarter`, `Month`, `Day`, fiscal year = calendar year) into a physical table.




2. **Programmatic Table Population via Pipeline Stored Procedure Activity (`D`):**
* Orchestrating a **Stored procedure activity** inside a Data Pipeline allows the date dimension table to be dynamically truncated/rebuilt or extended through the end of the current year as part of the dimensional load sequence (*"ensure that the raw and cleansed data is updated completely before populating the dimensional model"*) without needing an external source file or database.







---

### 4. Distractor Analysis (Why Others Are Wrong)

* **B. Populate the date dimension table by using a Copy activity in a pipeline:** A `Copy data` activity moves data from an existing source dataset to a destination sink—it cannot synthesize a calendar table from thin air when *"There is no existing data source for the date dimension"*.


* **C. Populate the date dimension view by using T-SQL:** Two flaws: (1) a SQL **view** is a virtual query definition, not a physical table you "populate" with rows, and (2) without an existing source table containing dates from 2010 through the end of the current year, a view has no underlying storage and performs worse in Direct Lake / dimensional models than a materialized physical date dimension table.



---

### 5. Exam Keyword / Trap Alert

* **Trigger Phrases:** Litware case study + *"There is no existing data source for the date dimension"* + *"dates from 2010 through the end of the current year"* + *"two ways to achieve the goal"*.


* **Date Dimension Rule on DP-600:**
* Eliminate **Copy activity** (`B` — requires an existing source) and **view** (`C` — virtual object, not a populated table), leaving **A (Dataflow)** and **D (Stored procedure activity in a pipeline)**.


## Q63

![Q63](/question-images/q51-100/63.png)

### 1. Extracted Question Summary

* **Case Study Context (Litware, Inc.):**
* **Technical Requirements:**
* *"The dimensional model must contain a date dimension. There is no existing data source for the date dimension. The Litware fiscal year matches the calendar year. The date dimension must always contain dates from 2010 through the end of the current year."*


* *"The data load process must ensure that the raw and cleansed data is updated completely before populating the dimensional model"*




* **Data Store Context:** `AnalyticsPOC` data store (Note the critical exam bank discrepancy analyzed below regarding `Warehouse` vs. `Lakehouse` for Option D).


* **Question:** You need to implement the date dimension in the data store. The solution must meet the technical requirements. What are **two** ways to achieve the goal? (Each correct answer presents a complete solution.)
* **Options:**
* **A.** Populate the date dimension table by using a dataflow.
* **B.** Populate the date dimension table by using a Copy activity in a pipeline.
* **C.** Populate the date dimension view by using T-SQL.
* **D.** Populate the date dimension table by using a Stored procedure activity in a pipeline.


* **Visible Answer Key / Highlight in Screenshot:** `Answer: AD` is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Exam Answer Key:** **A** and **D** (`AD`)


* **Verification & Critical Technical Nuance:**
1. **Why `A` (`Populate the date dimension table by using a dataflow`) is unequivocally correct:** Because *"There is no existing data source for the date dimension"*, you must **generate** the calendar rows dynamically (`2010-01-01` through `December 31` of `DateTime.LocalNow()`). A **Dataflow (Gen2)** using Power Query's `List.Dates` function easily generates a synthetic calendar table from scratch and writes it directly to a physical Delta table in the data store—and also fits Litware's low-code preference.


2. **Why the Exam Bank Keys `D` (`Populate the date dimension table by using a Stored procedure activity in a pipeline`)—and the Architectural Caveat to Watch Out For:**
* **How Microsoft's Question Author Designed It:** Between `B` (`Copy activity`, which requires an external source dataset to copy *from*, contradicting *"There is no existing data source"*), `C` (`date dimension view`, which does not store a physical table and has no underlying date table to query), and `D` (`Stored procedure activity`), **D** is the only remaining option that generates and populates a physical **table** without an external source (using a T-SQL recursive CTE or `GENERATE_SERIES` loop inside a stored procedure).


* **Important Real-World / Fabric Caveat:** As noted in our earlier Litware questions, a Fabric **Lakehouse** does not natively execute T-SQL `CREATE PROCEDURE` objects (whereas a Fabric **Warehouse** does). In this specific DP-600 question item, the exam author either assumed a Warehouse-capable T-SQL stored procedure or treated `D` as the intended T-SQL table-population mechanism by process of elimination against `B` and `C`. On the actual exam, select **A** and **D**.







---

### 3. Official Microsoft Justification

* **Generating a Synthetic Date Dimension in Microsoft Fabric (Prepare Data / Data Modeling Domain):**
1. **Synthetic Calendar Generation via Dataflow Gen2 (`A`):**
* When no upstream source table exists for a date dimension, Power Query (`List.Dates(#date(2010,1,1), Duration.Days(Date.EndOfYear(DateTime.Date(DateTime.LocalNow())) - #date(2010,1,1)) + 1, #duration(1,0,0,0))`) generates every date dynamically through the end of the current year and loads the resulting columns (`Year`, `Quarter`, `Month`, `Day`, fiscal year = calendar year) into a physical table.




2. **Programmatic Table Population via Pipeline Stored Procedure Activity (`D`):**
* Orchestrating a **Stored procedure activity** inside a Data Pipeline allows the date dimension table to be dynamically truncated/rebuilt or extended through the end of the current year as part of the dimensional load sequence (*"ensure that the raw and cleansed data is updated completely before populating the dimensional model"*) without needing an external source file or database.







---

### 4. Distractor Analysis (Why Others Are Wrong)

* **B. Populate the date dimension table by using a Copy activity in a pipeline:** A `Copy data` activity moves data from an existing source dataset to a destination sink—it cannot synthesize a calendar table from thin air when *"There is no existing data source for the date dimension"*.


* **C. Populate the date dimension view by using T-SQL:** Two flaws: (1) a SQL **view** is a virtual query definition, not a physical table you "populate" with rows, and (2) without an existing source table containing dates from 2010 through the end of the current year, a view has no underlying storage and performs worse in Direct Lake / dimensional models than a materialized physical date dimension table.



---

### 5. Exam Keyword / Trap Alert

* **Trigger Phrases:** Litware case study + *"There is no existing data source for the date dimension"* + *"dates from 2010 through the end of the current year"* + *"two ways to achieve the goal"*.


* **Date Dimension Rule on DP-600:**
* Eliminate **Copy activity** (`B` — requires an existing source) and **view** (`C` — virtual object, not a populated table), leaving **A (Dataflow)** and **D (Stored procedure activity in a pipeline)**.


