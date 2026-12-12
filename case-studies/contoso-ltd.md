# Case Study

This is a case study. Case studies are not timed separately. You can use as much exam time as you would like to complete each case. However, there may be additional case studies and sections on this exam. You must manage your time to ensure that you are able to complete all questions included on this exam in the time provided.

To answer the questions included in a case study, you will need to reference information that is provided in the case study. Case studies might contain exhibits and other resources that provide more information about the scenario that is described in the case study. Each question is independent of the other questions in this case study.

At the end of this case study, a review screen will appear. This screen allows you to review your answers and to make changes before you move to the next section of the exam. After you begin a new section, you cannot return to this section.

**To start the case study**

To display the first question in this case study, click the Next button. Use the buttons in the left pane to explore the content of the case study before you answer the questions. Clicking these buttons displays information such as business requirements, existing environment, and problem statements. If the case study has an All Information tab, note that the information displayed is identical to the information displayed on the subsequent tabs. When you are ready to answer a question, click the Question button to return to the question.

## Overview

Contoso, Ltd. is a US-based health supplements company. Contoso has two divisions named Sales and Research. The Sales division contains two departments named Online Sales and Retail Sales. The Research division assigns internally developed product lines to individual teams of researchers and analysts.

## Existing Environment

### Identity Environment

Contoso has a Microsoft Entra tenant named contoso.com. The tenant contains two groups named ResearchReviewersGroup1 and ResearchReviewersGroup2.

### Data Environment

Contoso has the following data environment:

- The Sales division uses a Microsoft Power BI Premium capacity.
- The semantic model of the Online Sales department includes a fact table named Orders that uses Import mode. In the system of origin, the OrderID value represents the sequence in which orders are created.
- The Research department uses an on-premises, third-party data warehousing product.
- Fabric is enabled for contoso.com.
- An Azure Data Lake Storage Gen2 storage account named storage1 contains Research division data for a product line named Productline1. The data is in the delta format.
- A Data Lake Storage Gen2 storage account named storage2 contains Research division data for a product line named Productline2. The data is in the CSV format.

## Requirements

### Planned Changes

Contoso plans to make the following changes:

- Enable support for Fabric in the Power BI Premium capacity used by the Sales division.
- Make all the data for the Sales division and the Research division available in Fabric.
- For the Research division, create two Fabric workspaces named Productline1ws and Productline2ws.
- In Productline1ws, create a lakehouse named Lakehouse1.
- In Lakehouse1, create a shortcut to storage1 named ResearchProduct.

### Data Analytics Requirements

Contoso identifies the following data analytics requirements:

- All the workspaces for the Sales division and the Research division must support all Fabric experiences.
- The Research division workspaces must use a dedicated, on-demand capacity that has per-minute billing.
- The Research division workspaces must be grouped together logically to support OneLake data hub filtering based on the department name.
- For the Research division workspaces, the members of ResearchReviewersGroup1 must be able to read lakehouse and warehouse data and shortcuts by using SQL endpoints.
- For the Research division workspaces, the members of ResearchReviewersGroup2 must be able to read lakehouse data by using Lakehouse explorer.
- All the semantic models and reports for the Research division must use version control that supports branching.

### Data Preparation Requirements

Contoso identifies the following data preparation requirements:

- The Research division data for Productline1 must be retrieved from Lakehouse1 by using Fabric notebooks.
- All the Research division data in the lakehouses must be presented as managed tables in Lakehouse explorer.

### Semantic Model Requirements

Contoso identifies the following requirements for implementing and managing semantic models:

- The number of rows added to the Orders table during refreshes must be minimized.
- The semantic models in the Research division workspaces must use Direct Lake mode.

### General Requirements

Contoso identifies the following high-level requirements that must be considered for all solutions:

- Follow the principle of least privilege when applicable.
- Minimize implementation and maintenance effort when possible.

---
## Question 1
![Q1](/question-images/q1-50/1.png)

You need to ensure that Contoso can use version control to meet the data analytics requirements and the general requirements.

**What should you do?**

- A. Store at the semantic models and reports in Data Lake Gen2 storage.
- B. Modify the settings of the Research workspaces to use a GitHub repository.
- C. Modify the settings of the Research division workspaces to use an Azure Repos repository.
- D. Store all the semantic models and reports in Microsoft OneDrive.

---

A note on the transcription: I kept option A's wording exactly as shown ("Store at the semantic models..."), though it looks like a typo in the source. I also corrected "Import made" to "Import mode" and "Productine2ws"/"Productline1ws" spellings only where they were clearly OCR-style slips ("Productline2ws" in the second workspace name).

### 1. Extracted Question Summary

* **Case Study Context (Contoso, Ltd.):**
* **Existing Identity & Environment:** Microsoft Entra tenant `contoso.com` with Power BI Premium capacity (`Sales` division) and Fabric enabled (`Research` division workspaces `Productline1ws` and `Productine2ws` [sic]).
* **Data Analytics Requirement (Key Clause):** *"All the semantic models and reports for the Research division must use version control that supports branching."*
* **General Requirements:** Follow the principle of least privilege when applicable, and **minimize implementation and maintenance effort when possible**.


* **Question:** You need to ensure that Contoso can use version control to meet the data analytics requirements and the general requirements. What should you do?
* **Options:**
* **A.** Store all [at] the semantic models and reports in Data Lake Gen2 storage.
* **B.** Modify the settings of the Research workspaces to use a GitHub repository.
* **C.** Modify the settings of the Research division workspaces to use an Azure Repos repository.
* **D.** Store all the semantic models and reports in Microsoft OneDrive.


* **Visible Answer Key / Highlight in Screenshot:** `Answer: C` is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Correct Answer:** **C: Modify the settings of the Research division workspaces to use an Azure Repos repository**.


* **Verification:** The displayed answer key (**C**) is **correct**—and understanding **why C beats B (`GitHub`)** is one of the classic DP-600 exam nuances:
1. **Original Exam Design (Azure Repos Exclusive Support):** When this Contoso case study was written for DP-600, Microsoft Fabric's native **Git integration** (`Workspace settings -> Git integration`) **only supported Azure Repos (Azure DevOps)**—GitHub support was added to Fabric later in 2024.
2. **General Requirement ("Minimize implementation and maintenance effort" + Entra ID):** Even with GitHub now supported in Fabric, **Azure Repos** integrates natively with Contoso's existing **Microsoft Entra ID (`contoso.com`)** tenant using seamless single sign-on (SSO) without managing separate external GitHub accounts or Personal Access Tokens (PATs), directly satisfying *"Minimize implementation and maintenance effort when possible"*.





---

### 3. Official Microsoft Justification

* **Fabric Git Integration for Semantic Models & Reports (Manage Analytics Development Lifecycle / CI/CD Domain):**
1. **Native Workspace Git Integration (`Workspace settings -> Git integration`):**
* Connecting the Research division workspaces (`Productline1ws` and `Productine2ws`) to a Git repository stores semantic model (`.bim` / TMDL) and report (`PBIR` / `PBIP`) metadata directly in source control, enabling full Git **branching**, pull requests, commit history, and workspace syncing.


2. **Why Azure Repos (`C`) Over GitHub (`B`):**
* **Historical DP-600 Syllabus Rule:** At the launch of Fabric Git integration (and in this official Microsoft case study), **Azure Repos** was the only supported Git provider in Fabric workspace settings.
* **Enterprise Entra Integration:** Because Contoso already runs on Microsoft Entra ID (`contoso.com`), Azure DevOps / Azure Repos authenticates natively against the same Entra tenant without extra PAT/credential lifecycle management.







---

### 4. Distractor Analysis (Why Others Are Wrong)

* **A. Store all the semantic models and reports in Data Lake Gen2 storage:** ADLS Gen2 is object storage for data files (Delta/Parquet/CSV), not a version control system—it does not natively support Git **branching**, commits, or Fabric workspace source-control sync.
* **B. Modify the settings of the Research workspaces to use a GitHub repository:** Incorrect for this legacy DP-600 case study because Fabric Git integration originally supported **only Azure Repos**, and using GitHub in a Microsoft Entra tenant introduces additional external account/PAT management overhead compared to native Entra-backed Azure Repos.
* **D. Store all the semantic models and reports in Microsoft OneDrive:** OneDrive/SharePoint only offers basic file version history for `.pbix` files—it does **not** support Git **branching** or native Fabric workspace Git integration for semantic models and reports.

---

### 5. Exam Keyword / Trap Alert

* **Trigger Phrases:** Contoso case study + *"semantic models and reports for the Research division must use version control that supports branching"* + *"Minimize implementation and maintenance effort"*.


* **Contoso Case Study Rule on DP-600:**
* Whenever this Contoso case study asks how to configure **version control that supports branching** for the Research division workspaces, always choose **Azure Repos** (**Option C**) over GitHub (**Option B**).

## Q2

![Q2](/question-images/q1-50/2.png)

### 1. Extracted Question Summary

* **Case Study Context (Contoso, Ltd.):**
* **Data Analytics Requirement (Key Clause):** *"The Research division workspaces must be grouped together logically to support OneLake data hub filtering based on the department name."*


* **General Requirement:** Minimize implementation and maintenance effort when possible.




* **Question:** Recommend a solution to group the Research division workspaces (`Productline1ws` and `Productine2ws`). Select the appropriate options for **Grouping method** and **Tool**.


* **Dropdown Options:**
* **Grouping method:** `Capacity`, `Domain`, `Tenant`
* **Tool:** `OneLake data hub`, `The Fabric Admin portal`, `The Microsoft Entra admin center`


* **Visible Answer Key / Highlight in Screenshot:** None visible (both dropdown menus are open with no option selected yet).



---

### 2. Correct Answer

* **Grouping method:** **`Domain`**
* **Tool:** **`The Fabric Admin portal`**

---

### 3. Official Microsoft Justification

* **Fabric Domains for Logical Workspace Grouping & OneLake Data Hub Filtering (Manage Governance and Security Domain):**
1. **Grouping method $\rightarrow$ `Domain`:**
* In Microsoft Fabric, **Domains** allow organizations to logically group workspaces by business unit, division, or department (such as creating a *Research* domain and assigning `Productline1ws` and `Productine2ws` to it) without changing underlying capacities or tenant boundaries.


* Once workspaces are assigned to a domain, end users can filter items directly inside the **OneLake data hub** (OneLake catalog) using the domain selector—matching Contoso's exact requirement: *"grouped together logically to support OneLake data hub filtering based on the department name"*.




2. **Tool $\rightarrow$ `The Fabric Admin portal`:**
* Creating a new Fabric domain, configuring its description/image, assigning domain admins/contributors, and associating workspaces with that domain are administrative actions performed in **The Fabric Admin portal** (`Admin portal -> Domains`).







---

### 4. Distractor Analysis (Why Others Are Wrong)

* **Grouping method — `Capacity`:** A Fabric capacity is a physical/billing compute boundary (governed by F-SKUs or P-SKUs), not a logical department grouping mechanism, and capacities do not provide department-based filtering tabs in the OneLake data hub.


* **Grouping method — `Tenant`:** A tenant is the top-level Microsoft Entra / Fabric organization boundary (`contoso.com`) spanning all divisions (`Sales` and `Research` together), so it cannot separate or group just the Research division workspaces.


* **Tool — `OneLake data hub`:** This is where end users *consume and filter* items by domain after the domain is created—it is not the administrative tool used to create domains or assign workspaces to them.


* **Tool — `The Microsoft Entra admin center`:** Manages identity objects (users, security groups, enterprise apps), not Microsoft Fabric domains or workspace-to-domain assignments.



---

### 5. Exam Keyword / Trap Alert

* **Trigger Phrases:** *"grouped together logically to support OneLake data hub filtering based on the department name"*.


* **Domain Governance Rule on DP-600:**
* **Logical business/department grouping + OneLake data hub filtering** $\rightarrow$ **`Domain`**
* **Where Domains are created and configured** $\rightarrow$ **`The Fabric Admin portal`** (`Admin portal -> Domains`)


## Q3

![Q3](/question-images/q1-50/3.png)

### 1. Extracted Question Summary

* **Case Study Context (Contoso, Ltd.):**
* **Data Environment:** *"The semantic model of the Online Sales department includes a fact table named Orders that uses Import mode. In the system of origin, the OrderID value represents the sequence in which orders are created."*


* **Semantic Model Requirement:** *"The number of rows added to the Orders table during refreshes must be minimized."*


* **General Requirement:** *"Minimize implementation and maintenance effort when possible."*




* **Question:** You need to refresh the `Orders` table of the Online Sales department. The solution must meet the semantic model requirements. What should you include in the solution?
* **Options:**
* **A.** an Azure Data Factory pipeline that executes a Stored procedure activity to retrieve the maximum value of the OrderID column in the destination lakehouse
* **B.** an Azure Data Factory pipeline that executes a Stored procedure activity to retrieve the minimum value of the OrderID column in the destination lakehouse
* **C.** an Azure Data Factory pipeline that executes a dataflow to retrieve the minimum value of the OrderID column in the destination lakehouse
* **D.** an Azure Data Factory pipeline that executes a dataflow to retrieve the maximum value of the OrderID column in the destination lakehouse


* **Visible Answer Key / Highlight in Screenshot:** `Answer: D` is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Correct Answer:** **D: an Azure Data Factory pipeline that executes a dataflow to retrieve the maximum value of the OrderID column in the destination lakehouse**


* **Verification:** The displayed answer key (**D**) is **correct**—and it combines two separate technical checkpoints directly from the Contoso case study:
1. **Watermark Logic (`maximum` vs. `minimum` of `OrderID`):** Because `OrderID` is a monotonically increasing sequence number representing the order in which rows are created, the highest existing `OrderID` already loaded into the destination lakehouse (`MAX(OrderID)`) acts as the **high-watermark**. Filtering source rows where `OrderID > MAX(OrderID)` ensures only newly created orders are ingested—minimizing the number of rows added during refreshes.


2. **Compute Engine (`dataflow` vs. `Stored procedure activity`):** The target is a **destination lakehouse** (Delta tables queried via Spark / Power Query / read-only SQL analytics endpoint), not a Warehouse or SQL Server database—you **cannot** create or execute T-SQL stored procedures inside a Fabric Lakehouse, whereas a **Dataflow (Gen2)** natively reads from a Lakehouse, computes the maximum `OrderID`, and minimizes custom code/maintenance overhead.





---

### 3. Official Microsoft Justification

* **Incremental Watermark Pattern in Fabric Lakehouses (Prepare Data / Incremental Data Loading Domain):**
1. **High-Watermark (`MAX(OrderID)`) for Sequential Keys:**
* Standard Power BI incremental refresh partitions require a `DateTime` column (`RangeStart` and `RangeEnd`). When a source table instead uses a sequential integer key (`OrderID`) to track creation order, you implement a **watermark pattern**: read the current **maximum** `OrderID` from the destination Lakehouse table and extract only records with `OrderID > @MaxOrderID`.




2. **Why a Dataflow (`D`) Instead of a Stored Procedure (`A`):**
* A Fabric **Lakehouse** does not support stored procedures (its SQL analytics endpoint is read-only T-SQL and cannot define `CREATE PROCEDURE` objects). Using a **Dataflow** inside the pipeline natively connects to the destination Lakehouse, calculates `List.Max([OrderID])`, and avoids writing or maintaining custom SQL/Spark scripts—satisfying *"Minimize implementation and maintenance effort when possible"*.







---

### 4. Distractor Analysis (Why Others Are Wrong)

* **A. ...executes a Stored procedure activity to retrieve the maximum value...:** Gets the `maximum` watermark right, but fails on the execution mechanism—Fabric **Lakehouses do not support stored procedures** (stored procedures are supported in Fabric Warehouses and Azure SQL Databases, not Lakehouses).


* **B. ...executes a Stored procedure activity to retrieve the minimum value...:** Wrong on both counts: Lakehouses do not support stored procedures, and retrieving the **minimum** `OrderID` would capture the oldest record rather than the newest high-watermark, reloading the entire table instead of minimizing rows.


* **C. ...executes a dataflow to retrieve the minimum value...:** Uses a valid Lakehouse-compatible tool (`dataflow`), but retrieving the **minimum** `OrderID` establishes the wrong boundary (`MIN(OrderID)` instead of `MAX(OrderID)`), failing to isolate only newly created rows.



---

### 5. Exam Keyword / Trap Alert

* **Trigger Phrases:** *"OrderID value represents the sequence in which orders are created"* + *"number of rows added to the Orders table during refreshes must be minimized"* + *"destination lakehouse"*.


* **Two-Part Elimination Rule on DP-600:**
1. **Sequential ID incremental load** $\rightarrow$ always pick **`maximum`** (`MAX(OrderID)` high-watermark), eliminating `minimum` (`B`, `C`).


2. **Destination is a `lakehouse` (not a `warehouse`)** $\rightarrow$ eliminate **`Stored procedure activity`** (`A`, `B`) because Lakehouses do not support stored procedures—leaving **Option D**.


## Q4

![Q4](/question-images/q1-50/4.png)

### 1. Extracted Question Summary

* **Case Study Context (Contoso, Ltd.):**
* **Existing Data Environment:** *"An Azure Data Lake Storage Gen2 storage account named storage1 contains Research division data for a product line named Productline1. The data is in the delta format."*


* **Planned Changes:** *"For the Research division, create two Fabric workspaces named Productline1ws and Productine2ws. In Productline1ws, create a lakehouse named Lakehouse1. In Lakehouse1, create a shortcut to storage1 named ResearchProduct."*


* **Data Preparation Requirements:** *"The Research division data for Productline1 must be retrieved from Lakehouse1 by using Fabric notebooks. All the Research division data in the lakehouses must be presented as managed tables in Lakehouse explorer."*




* **Question:** Which syntax should you use in a notebook to access the Research division data for `Productline1`?
* **Options:**
* **A.** `spark.read.format("delta").load("Tables/productline1/ResearchProduct")`
* **B.** `spark.sql("SELECT * FROM Lakehouse1.ResearchProduct ")`
* **C.** `external_table('Tables/ResearchProduct)`
* **D.** `external_table(ResearchProduct)`


* **Visible Answer Key / Highlight in Screenshot:** `Answer: B` is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Correct Answer:** **B: `spark.sql("SELECT * FROM Lakehouse1.ResearchProduct ")**`


* **Verification:** The displayed answer key (**B**) is **correct**. Look at how the Contoso case study requirements connect directly to that Spark SQL query:


1. Because `storage1` already holds data in **Delta format** and Contoso requires *"All the Research division data in the lakehouses must be presented as managed tables in Lakehouse explorer"*, the OneLake shortcut named **`ResearchProduct`** is created inside the **`Tables`** section of **`Lakehouse1`**.


2. In Fabric Lakehouses, any Delta shortcut placed under `Tables` is automatically registered as a managed Delta table in the Lakehouse metastore (`Lakehouse1.ResearchProduct`), allowing a Fabric PySpark notebook to query it directly using standard two-part `<lakehouse>.<table>` Spark SQL syntax (`spark.sql("SELECT * FROM Lakehouse1.ResearchProduct ")`).





---

### 3. Official Microsoft Justification

* **Querying OneLake Delta Table Shortcuts in Fabric Notebooks (Prepare Data / Data Exploration Domain):**
1. **Automatic Metastore Table Discovery for `Tables` Shortcuts:**
* When you create a OneLake shortcut pointing to an ADLS Gen2 folder containing **Delta** files (`storage1`) inside the **`Tables`** directory of `Lakehouse1` with the shortcut name **`ResearchProduct`**, Fabric automatically discovers the Delta transaction log (`_delta_log`) and exposes `ResearchProduct` as a table in **Lakehouse explorer**.


2. **Two-Part Namespace in `spark.sql()` (`B`):**
* In a Fabric notebook, tables registered in `Lakehouse1` are queried directly via Spark SQL using `<LakehouseName>.<TableName>` (`Lakehouse1.ResearchProduct`), which cleanly resolves the shortcut without hardcoding relative file paths.

---

### 4. Distractor Analysis (Why Others Are Wrong)

* **A. `spark.read.format("delta").load("Tables/productline1/ResearchProduct")`:** Uses an invalid relative path (`Tables/productline1/ResearchProduct`)—`Productline1ws` is the *workspace* name, not a subfolder inside `Tables`, and the shortcut inside `Lakehouse1` is located directly at `Tables/ResearchProduct`.


* **C. `external_table('Tables/ResearchProduct)`:** Invalid syntax on multiple levels: `external_table()` is an Azure Data Explorer / KQL function (not a PySpark/Spark SQL function), it passes a relative folder path instead of a table name, and it has a mismatched unclosed single quote.


* **D. `external_table(ResearchProduct)`:** Also uses the KQL `external_table()` function rather than PySpark/Spark SQL, and passes an unquoted identifier in Python.


---

### 5. Exam Keyword / Trap Alert

* **Trigger Phrases:** Contoso case study + *"shortcut to storage1 named ResearchProduct"* + *"presented as managed tables in Lakehouse explorer"* + *"syntax should you use in a notebook"*.


* **Notebook Shortcut Query Rule on DP-600:**
* A Delta shortcut created under `Tables` named `ResearchProduct` inside `Lakehouse1` becomes a queryable Spark table **`Lakehouse1.ResearchProduct`**—query it with **`spark.sql("SELECT * FROM Lakehouse1.ResearchProduct ")`** (**Option B**).



![Q64](/question-images/q51-100/64.png)

### 1. Extracted Question Summary

* **Case Study Context (Contoso, Ltd.):**
* **Data Analytics Requirements:**
* *"All the workspaces for the Sales division and the Research division must support all Fabric experiences."*
* *"The Research division workspaces must use a dedicated, on-demand capacity that has per-minute billing."*


* **General Requirement:** *"Minimize implementation and maintenance effort when possible."*


* **Question:** You need to recommend which type of Fabric capacity SKU meets the data analytics requirements for the Research division. What should you recommend?
* **Options:**
* **A.** `A`
* **B.** `EM`
* **C.** `P`
* **D.** `F`


* **Visible Answer Key / Highlight in Screenshot:** `Answer: D` is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Correct Answer:** **D: `F**`


* **Verification:** The displayed answer key (**D: `F**`) is **correct**. In Microsoft Fabric's licensing and capacity architecture, **`F` SKUs** (Microsoft Fabric capacities provisioned in Azure, ranging from `F2` to `F2048`) are the **only** SKU family that provides **dedicated, on-demand Azure pay-as-you-go capacity with per-minute billing** (plus the ability to pause and resume compute) while supporting **all Microsoft Fabric experiences** (Data Engineering, Data Factory, Data Warehouse, Real-Time Intelligence, Data Science, and Power BI).



---

### 3. Official Microsoft Justification

* **Microsoft Fabric Capacity SKU Families (`F` vs. `P`, `A`, `EM` — Administer and Govern Fabric Domain):**
1. **Pay-As-You-Go Per-Minute Billing (`F` SKU — `D`):**
* **`F` SKUs** are billed directly through an Azure subscription on a **per-minute** pay-as-you-go basis (with a 1-minute minimum) and can be paused or scaled dynamically—matching Contoso's exact requirement for *"a dedicated, on-demand capacity that has per-minute billing"*.




2. **Full Support for All Fabric Experiences:**
* `F` SKUs natively unlock all Fabric workloads (`Lakehouse`, `Warehouse`, `Data Pipelines`, `Notebooks`, `Eventhouse`/`KQL`, and `Power BI`), satisfying *"must support all Fabric experiences"*.







---

### 4. Distractor Analysis (Why Others Are Wrong)

* **A. `A` (Power BI Embedded A SKUs):** Billed hourly/per-minute in Azure for ISV/custom application embedding (`App owns data`), **not** general organizational Microsoft Fabric workspaces, and `A` SKUs do not support the full suite of Microsoft Fabric data engineering/warehousing experiences.
* **B. `EM` (Power BI Embedded EM SKUs — `EM1`–`EM3`):** Purchased through Microsoft 365 with monthly/annual commitment billing for embedding Power BI content in internal apps (Teams/SharePoint)—they do **not** offer Azure pay-as-you-go per-minute billing and do not support all Fabric experiences.
* **C. `P` (Power BI Premium P SKUs — `P1`–`P5`):** Legacy Microsoft 365 commitment-based capacities (billed monthly or annually via Microsoft 365 rather than on-demand per-minute Azure billing, and retired/transitioned in favor of `F` SKUs). Contoso's Sales division already has an existing `P` capacity, whereas the Research division explicitly requires **on-demand capacity with per-minute billing** (`F` SKU).



---

### 5. Capacity SKU Families Quick Reference (DP-600)

| SKU Family | Purchase & Billing Model | Supports All Fabric Experiences? | Primary Use Case |
| --- | --- | --- | --- |
| **`F` (`D`)** | **Azure pay-as-you-go (per-minute billing, pause/resume)** or Azure reservation | **Yes** | **All Microsoft Fabric workloads** (Data Engineering, Warehouse, Data Factory, Power BI)

 |
| **`P` (`C`)** | Microsoft 365 monthly / annual commitment (legacy, replaced by `F`) | Yes (when Fabric enabled) | Legacy enterprise Power BI Premium / Fabric capacity |
| **`A` (`A`)** | Azure pay-as-you-go (per-minute) | No | External ISV / customer-facing Power BI Embedded apps |
| **`EM` (`B`)** | Microsoft 365 monthly / annual commitment | No | Internal organizational Power BI embedding (SharePoint / Teams) |

---

### 6. Exam Keyword / Trap Alert

* **Trigger Phrases:** *"support all Fabric experiences"* + *"dedicated, on-demand capacity that has per-minute billing"*.


* **Capacity SKU Rule on DP-600:**
* **On-demand + per-minute billing + all Fabric experiences** $\rightarrow$ **`F` SKU** (**Option D**).


## Q65

![Q65](/question-images/q51-100/65.png)

### 1. Extracted Question Summary

* **Case Study Context (Contoso, Ltd.):**
* **Data Preparation Requirements:** *"All the Research division data in the lakehouses must be presented as managed tables in Lakehouse explorer."*
* **Semantic Model Requirements:** *"The semantic models in the Research division workspaces must use Direct Lake mode."*
* **General Requirements:** Follow the principle of least privilege when applicable, and minimize implementation and maintenance effort when possible.


* **Question:** You need to migrate the Research division data for `Productline1`. The solution must meet the data preparation requirements. How should you complete the code?
```python
df=spark.read.format('csv').options(header="true",inferSchema="true").load("fs1@storage1.dfs.core.windows.net/files/productline1")
df.write.mode("overwrite").format(" [Dropdown 1] ").save(" [Dropdown 2] ")

```


* **Dropdown Options:**
* **Dropdown 1 (`.format(...)`):** `csv`, `delta`, `parquet`
* **Dropdown 2 (`.save(...)`):** `productline1`, `Tables/productline1`, `Tables/research/productline1`


* **Visible Answer Key / Highlight in Screenshot:** None visible (both dropdown menus are open with no option selected yet).



---

### 2. Correct Answer

* **Dropdown 1 (`.format(...)`):** **`delta`**
* **Dropdown 2 (`.save(...)`):** **`Tables/productline1`**

Completed PySpark statement:

```python
df.write.mode("overwrite").format("delta").save("Tables/productline1")

```

---

### 3. Official Microsoft Justification

* **Writing Managed Delta Tables in a Fabric Lakehouse Notebook (Prepare Data / Data Engineering Domain):**
1. **Format $\rightarrow$ `delta`:**
* Microsoft Fabric Lakehouse **managed tables** use the **Delta Lake** format (`delta`), which is also a prerequisite for **Direct Lake** semantic models in the Research division workspaces. Writing in `csv` or raw `parquet` does not create a Delta table or register `_delta_log` metadata.

2. **Path $\rightarrow$ `Tables/productline1`:**
* In a Fabric notebook attached to a default Lakehouse, relative file paths resolve directly from the Lakehouse root (`Files/` and `Tables/`).
* Saving a Delta dataset to the relative path **`Tables/productline1`** writes the Delta files into the Lakehouse's managed **`Tables`** directory and automatically registers **`productline1`** as a managed Delta table in **Lakehouse explorer**—satisfying *"All the Research division data in the lakehouses must be presented as managed tables in Lakehouse explorer"*.

---

### 4. Distractor Analysis (Why Others Are Wrong)

* **Dropdown 1 — `csv` / `parquet`:** Writing in `csv` or `parquet` stores raw unstructured/semi-structured files rather than Delta Lake tables, failing both the managed-table requirement and Direct Lake compatibility.
* **Dropdown 2 — `productline1`:** When using `.save("productline1")` (unlike `.saveAsTable("productline1")`), Spark treats `"productline1"` as a relative folder path at the Lakehouse root rather than inside `Tables/`, so it will not register as a managed table in Lakehouse explorer.
* **Dropdown 2 — `Tables/research/productline1`:** Fabric Lakehouse managed tables under `Tables/` use a flat `<TableName>` directory structure (`Tables/<table_name>`) without nested schema/department subfolders—nesting `Tables/research/productline1` prevents automatic table discovery in Lakehouse explorer.

---

### 5. Exam Keyword / Trap Alert

* **Trigger Phrases:** *"presented as managed tables in Lakehouse explorer"* + `df.write.mode("overwrite").format("...").save("...")`.


* **PySpark `.save()` vs. `.saveAsTable()` Rule on DP-600:**
* With **`.save("<path>")`**, you must explicitly include the **`Tables/`** prefix: `.format("delta").save("Tables/<table_name>")` (**`delta`** + **`Tables/productline1`**).
* *(By contrast, if a question uses **`.saveAsTable("<table_name>")`**, you pass only the table name `"productline1"` without `"Tables/"`.)*


## Q66
![Q65](/question-images/q51-100/66.png)

### 1. Extracted Question Summary

* **Case Study Context (Contoso, Ltd.):**
* **Semantic Model Requirements:** *"The semantic models in the Research division workspaces must use Direct Lake mode."*
* **General Requirements:** Follow the principle of least privilege when applicable, and minimize implementation and maintenance effort when possible.




* **Question:** What should you use to implement **calculation groups** for the Research division semantic models?


* **Options:**
* **A.** Microsoft Power BI Desktop
* **B.** the Power BI service
* **C.** DAX Studio
* **D.** Tabular Editor




* **Visible Answer Key / Highlight in Screenshot:** `Answer: D` is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Correct Answer:** **D: Tabular Editor**


* **Verification:** The displayed answer key (**D: Tabular Editor**) is **correct**—and understanding **why D beats A (`Power BI Desktop`) and B (`the Power BI service`)** hinges directly on the Contoso case study constraint that the Research division semantic models **must use Direct Lake mode**:
1. **Direct Lake + Calculation Groups Constraint:** In Power BI Desktop (`A`), authoring calculation groups in the native Model view works on standard local `.pbix` models (`Import` / `DirectQuery`), whereas **Direct Lake** semantic models live in the Fabric service (created from a Lakehouse/Warehouse) and—when this DP-600 question was authored—could not be edited in Power BI Desktop or the web modeling UI to add calculation groups.


2. **XMLA Read/Write Endpoint + Tabular Editor (`D`):** External modeling tools that connect via the workspace **XMLA endpoint** (specifically **Tabular Editor**) are the standard Microsoft-documented tool to create and manage **calculation groups** on Direct Lake semantic models in Microsoft Fabric.





---

### 3. Official Microsoft Justification

* **Authoring Calculation Groups on Direct Lake Semantic Models (Design and Build Semantic Models Domain):**
1. **How Direct Lake Semantic Models Are Modified (`Tabular Editor` — `D`):**
* Direct Lake semantic models in Microsoft Fabric are cloud-hosted Tabular Object Model (TOM) metadata items backed by OneLake Delta tables.
* Connecting **Tabular Editor** (v2 or v3) to the Research division workspace's **XMLA endpoint** (`powerbi://[api.powerbi.com/v1.0/myorg/](https://api.powerbi.com/v1.0/myorg/)<WorkspaceName>`) lets you create `CalculationGroup` and `CalculationItem` objects (`SELECTEDMEASURE()`, format string expressions, precedence) directly on the Direct Lake semantic model.




2. **Why `Power BI Desktop` (`A`) and `the Power BI service` (`B`) Are Not Selected:**
* **Power BI Desktop (`A`):** Historically could not connect in live-edit mode to Direct Lake semantic models (live-connecting from Power BI Desktop to a Direct Lake model creates a thin report or converts it into a composite DirectQuery model rather than editing the Direct Lake model itself).


* **The Power BI service (`B`):** The browser-based web data model editor (`Open data model`) supports measures, relationships, and row-level security, but historically lacked native UI authoring for **calculation groups** on Direct Lake models.







---

### 4. Distractor Analysis (Why Others Are Wrong)

* **A. Microsoft Power BI Desktop:** Cannot natively edit a cloud-resident **Direct Lake** semantic model's Tabular Object Model (TOM) to add calculation groups without converting it into a composite DirectQuery model.


* **B. the Power BI service:** While you can edit basic properties, relationships, and DAX measures of a Direct Lake model in the web modeling view, calculation group creation in this exam scenario requires XMLA tooling (**Tabular Editor**).


* **C. DAX Studio:** A diagnostic, query-profiling, and benchmarking tool (for running ad-hoc DAX queries, inspecting `Server Timings`, `Query Plan`, and `VertiPaq Analyzer` metrics)—it is **not** a semantic model authoring tool and cannot create or save calculation groups into a semantic model.



---

### 5. External Tooling Quick Reference (DP-600)

| Tool | Connects via XMLA Endpoint? | Primary Purpose on DP-600 | Can Author Calculation Groups on Direct Lake Models? |
| --- | --- | --- | --- |
| **Tabular Editor (`D`)** | **Yes (Read/Write)** | Offline/online TOM metadata editing: **calculation groups**, perspectives, translations, batch measure scripting | **Yes** |
| **DAX Studio (`C`)** | Yes (Read/Query) | DAX query tuning, **Server Timings** (FE vs. SE), **Query Plan**, **VertiPaq Analyzer** | No |
| **Power BI Desktop (`A`)** | No (local `.pbix` / `.pbip`) | Report design and local Import/DirectQuery modeling (cannot directly edit cloud Direct Lake TOM) | Not for Direct Lake models in this scenario |
| **Power BI service (`B`)** | N/A (Web UI) | Web modeling for basic relationships, measures, and RLS on Direct Lake models | No |

---

### 6. Exam Keyword / Trap Alert

* **Trigger Phrases:** Contoso case study + *"semantic models in the Research division workspaces must use Direct Lake mode"* + *"implement calculation groups"*.
* **Tool Selection Rule on DP-600:**
* **Implement calculation groups** (especially on **Direct Lake** semantic models) $\rightarrow$ **Tabular Editor** (**Option D**).
* **Analyze slow DAX queries / Server Timings / VertiPaq memory** $\rightarrow$ **DAX Studio** (**Option C**).

## Q67

![Q67](/question-images/q51-100/67.png)

### 1. Extracted Question Summary

* **Case Study Context (Contoso, Ltd.):**
* **Existing Identity Environment:** Microsoft Entra tenant `contoso.com` containing two groups: `ResearchReviewersGroup1` and `ResearchReviewersGroup2`.


* **Data Analytics Requirements:**
* *"For the Research division workspaces, the members of ResearchReviewersGroup1 must be able to read lakehouse and warehouse data and shortcuts by using SQL endpoints."*


* *"For the Research division workspaces, the members of ResearchReviewersGroup2 must be able to read lakehouse data by using Lakehouse explorer."*




* **General Requirements:** *"Follow the principle of least privilege when applicable."* and *"Minimize implementation and maintenance effort when possible."*




* **Question:** Which workspace role assignments should you recommend for `ResearchReviewersGroup1` and `ResearchReviewersGroup2`?


* **Dropdown Options (for each group):** `Contributor`, `Member`, `Viewer`


* **Visible Answer Key / Highlight in Screenshot:** None visible (both dropdown menus are open with no option selected yet).



---

### 2. Correct Answer

* **`ResearchReviewersGroup1`:** **`Viewer`**
* **`ResearchReviewersGroup2`:** **`Contributor`**

---

### 3. Official Microsoft Justification

* **Workspace Roles & Lakehouse / SQL Analytics Endpoint Access Control (Administer and Govern Fabric Domain):**
1. **`ResearchReviewersGroup1` $\rightarrow$ `Viewer` (Least Privilege for SQL Endpoints):**
* In Microsoft Fabric, the **`Viewer`** workspace role grants **read-only (`SELECT`) access** to the **SQL analytics endpoint** of Lakehouses and Warehouses—including querying data exposed through OneLake shortcuts via T-SQL—while preventing users from modifying workspace items, writing data to OneLake, or browsing raw Lakehouse files/tables in Lakehouse explorer.


* Assigning **`Viewer`** satisfies *"read lakehouse and warehouse data and shortcuts by using SQL endpoints"* while strictly enforcing *"Follow the principle of least privilege when applicable"*.




2. **`ResearchReviewersGroup2` $\rightarrow$ `Contributor` (Minimum Role to Browse Lakehouse Explorer):**
* Opening and browsing a Lakehouse in **Lakehouse explorer** (viewing the `Tables` and `Files` tree in the Lakehouse UI and reading data directly via Spark / OneLake) requires the **`Contributor`** workspace role (or higher: `Member` / `Admin`)—a **`Viewer`** cannot open Lakehouse explorer or read OneLake files directly unless explicitly granted separate OneLake data access permissions.


* Assigning **`Contributor`** (rather than `Member` or `Admin`) satisfies *"read lakehouse data by using Lakehouse explorer"* with the **least privilege** and lowest administrative maintenance overhead (no manual item-level or OneLake RBAC permission management required).







---

### 4. Distractor Analysis (Why Other Combinations Are Wrong)

* **Assigning `Contributor` or `Member` to `ResearchReviewersGroup1`:** Violates the **principle of least privilege** because `Viewer` already provides full read access to Lakehouse and Warehouse data and shortcuts through their SQL analytics endpoints without granting unnecessary write/create/delete permissions.


* **Assigning `Viewer` to `ResearchReviewersGroup2`:** Fails the functional requirement because the `Viewer` workspace role does **not** grant access to open **Lakehouse explorer** (Lakehouse UI) or read OneLake files directly—`Viewer` access to a Lakehouse is scoped to the SQL analytics endpoint and Power BI reports/semantic models.


* **Assigning `Member` to `ResearchReviewersGroup2`:** Grants excessive administrative/sharing permissions (such as adding other workspace users, publishing/updating apps, and allowing item resharing) beyond what is needed to read Lakehouse data in Lakehouse explorer, violating least privilege.



---

### 5. Fabric Workspace Roles vs. Lakehouse Access Quick Reference (DP-600)

| Workspace Role | Can Query SQL Analytics Endpoint (Tables & Shortcuts)? | Can Open Lakehouse Explorer (`Files` & `Tables` UI)? | Can Create / Edit / Delete Lakehouse Items? | Can Manage Workspace Permissions / Publish Apps? |
| --- | --- | --- | --- | --- |
| **`Viewer`** (`Group1`) | **Yes (Read-only `SELECT`)** | No | No | No |
| **`Contributor`** (`Group2`) | Yes | **Yes** | Yes | No |
| **`Member`** | Yes | Yes | Yes | Yes |
| **`Admin`** | Yes | Yes | Yes | Yes (Full control) |

---

### 6. Exam Keyword / Trap Alert

* **Trigger Phrases:**
* *"read lakehouse and warehouse data and shortcuts by using SQL endpoints"* $\rightarrow$ **`Viewer`**
* *"read lakehouse data by using Lakehouse explorer"* $\rightarrow$ **`Contributor`**
* **Workspace Role Distinction Rule on DP-600:**
* **SQL analytics endpoint read-only (`SELECT`)** = **`Viewer`** (least privilege).
* **Lakehouse explorer (`Files` / `Tables` browser)** = **`Contributor`** minimum.


## Q110

![Q110](/question-images/q101-150/110.png)


## Q111

![Q11](/question-images/q101-150/111.png)

### 1. Extracted Question Summary

* **Case Study Context (Contoso, Ltd.):**
* **Existing Data Environment:** An Azure Data Lake Storage Gen2 account named `storage1` contains Research division data for `Productline1` in **Delta** format.


* **Planned Changes:** In `Productline1ws`, create a lakehouse named `Lakehouse1`, and create a shortcut to `storage1` named `ResearchProduct`.


* **Data Preparation Requirements:** The Research division data for `Productline1` must be retrieved from `Lakehouse1` using Fabric notebooks, and all Research division data in the lakehouses must be presented as **managed tables in Lakehouse explorer**.


* **General Requirement:** Minimize implementation and maintenance effort when possible.




* **Question:** Which syntax should you use in a notebook to access the Research division data for `Productline1`?
* **Options:**
* **A.** `spark.read.format("delta").load("Files/ResearchProduct")`
* **B.** `spark.sql("SELECT * FROM Lakehouse1.ResearchProduct ")`
* **C.** `spark.sql("SELECT * FROM Lakehouse1.Tables.ResearchProduct ")`
* **D.** `external_table(ResearchProduct)`




* **Visible Answer Key / Highlight in Screenshot:** `Answer: B` is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Correct Answer:** **B: `spark.sql("SELECT * FROM Lakehouse1.ResearchProduct ")**`


* **Verification:** The displayed answer key (**B**) is **correct**. Notice that this is a variant of the earlier Contoso notebook question with sharper distractors (`Files/ResearchProduct` and three-part `Lakehouse1.Tables.ResearchProduct`), and **B** remains the exact valid Spark SQL syntax because:


1. Because `storage1` holds **Delta** data and Contoso requires all Research division lakehouse data to appear as **managed tables in Lakehouse explorer**, the `ResearchProduct` shortcut is created under the **`Tables`** section of `Lakehouse1` (not `Files`).


2. Spark SQL references managed/shortcut tables in a Lakehouse using a **two-part namespace** (`<LakehouseName>.<TableName>` $\rightarrow$ `Lakehouse1.ResearchProduct`), without including `Tables` in the SQL identifier.





---

### 3. Official Microsoft Justification

* **Querying Lakehouse Tables & Shortcuts via Spark SQL (Prepare Data / Data Exploration Domain):**
1. **Automatic Metastore Registration in `Tables`:**
* Creating a OneLake shortcut to a Delta folder (`storage1`) inside the **`Tables`** section of `Lakehouse1` with the name `ResearchProduct` registers `ResearchProduct` directly in the Lakehouse metastore so it appears as a table in **Lakehouse explorer**.




2. **Two-Part Spark SQL Table Reference (`B`):**
* In a Fabric notebook, Spark SQL queries Lakehouse tables using `<lakehouse_name>.<table_name>` (`SELECT * FROM Lakehouse1.ResearchProduct`), whereas `Tables/` is only used in **file-path** APIs (`spark.read.format("delta").load("Tables/ResearchProduct")`), not inside SQL `FROM` clauses.







---

### 4. Distractor Analysis (Why Others Are Wrong)

* **A. `spark.read.format("delta").load("Files/ResearchProduct")`:** Points to the **`Files/`** (unmanaged) directory rather than **`Tables/`**—putting the shortcut in `Files` violates Contoso's requirement that all Research division data in the lakehouses must be presented as **managed tables in Lakehouse explorer**.


* **C. `spark.sql("SELECT * FROM Lakehouse1.Tables.ResearchProduct ")`:** Classic Spark SQL syntax trap—`Tables` is a OneLake folder path segment, **not** a SQL schema name. In non-schema-enabled Fabric Lakehouses, tables sit directly under the `<LakehouseName>.<TableName>` namespace (`Lakehouse1.ResearchProduct`), so adding `.Tables.` throws an `AnalysisException` (table or view not found).


* **D. `external_table(ResearchProduct)`:** Uses KQL (Azure Data Explorer / Eventhouse) `external_table()` syntax rather than PySpark / Spark SQL, and omits quotes around the identifier.



---

### 5. File Path vs. Spark SQL Namespace Quick Reference (DP-600)

| Access Method in Fabric Notebook | Correct Syntax for `ResearchProduct` in `Lakehouse1` | Valid? |
| --- | --- | --- |
| **Spark SQL (`B`)** | `spark.sql("SELECT * FROM Lakehouse1.ResearchProduct")` | **Yes**|
| **Spark SQL with `.Tables.` (`C`)** | `spark.sql("SELECT * FROM Lakehouse1.Tables.ResearchProduct")` | No (`Tables` is a folder, not a SQL schema)|
| **PySpark DataFrame Path API** | `spark.read.format("delta").load("Tables/ResearchProduct")` | Yes (relative path requires `Tables/`) |
| **PySpark `Files/` Path (`A`)** | `spark.read.format("delta").load("Files/ResearchProduct")` | No (violates managed table requirement)|


<br>
<br>

---

### 6. Exam Keyword / Trap Alert

* **Trigger Phrases:** *"presented as managed tables in Lakehouse explorer"* + *"syntax should you use in a notebook"* + `Lakehouse1.ResearchProduct` vs. `Lakehouse1.Tables.ResearchProduct`.


* **Spark SQL Namespace Rule on DP-600:**
* Use **`Tables/`** in **file paths** (`.load("Tables/ResearchProduct")`), **never** inside **`spark.sql(...)`**—in Spark SQL, always query **`Lakehouse1.ResearchProduct`** (**Option B**).


## Q119

![Q119](/question-images/q101-150/119.png)

### 1. Extracted Question Summary

* **Case Study Context (Contoso, Ltd.):**
* **Existing Data Environment:** An Azure Data Lake Storage Gen2 account named `storage1` contains Research division data for `Productline1` in **Delta** format.
* **Planned Changes:** In `Productline1ws`, create a lakehouse named `Lakehouse1`, and create a shortcut to `storage1` named `ResearchProduct`.
* **Data Preparation Requirements:** The Research division data for `Productline1` must be retrieved from `Lakehouse1` using Fabric notebooks, and all Research division data in the lakehouses must be presented as **managed tables in Lakehouse explorer**.
* **General Requirement:** Minimize implementation and maintenance effort when possible.




* **Question:** Which syntax should you use in a notebook to access the Research division data for `Productline1`?


* **Options:**
* **A.** `spark.read.format("delta").load("Tables/ResearchProduct")`
* **B.** `spark.read.format("delta").load("Files/ResearchProduct")`
* **C.** `external_table('Tables/ResearchProduct)`
* **D.** `external_table(ResearchProduct)`


* **Visible Answer Key / Highlight in Screenshot:** `Answer: A` is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Correct Answer:** **A: `spark.read.format("delta").load("Tables/ResearchProduct")**`


* **Verification:** The displayed answer key (**A**) is **correct**. This is the third variant of the exact same Contoso notebook question, and comparing all three variants makes the underlying rule unmistakable:


1. Because `storage1` holds **Delta** data and Contoso requires all Research division data in the lakehouses to appear as **managed tables in Lakehouse explorer**, the `ResearchProduct` shortcut is placed under **`Tables/`** in `Lakehouse1` (making its relative OneLake path `Tables/ResearchProduct`).


2. When reading via the **PySpark DataFrame file-path API** (`spark.read.format("delta").load(...)`) instead of `spark.sql(...)`, you pass the exact relative path **`"Tables/ResearchProduct"`**.





---

### 3. Official Microsoft Justification

* **Reading Lakehouse Managed Table Shortcuts via PySpark DataFrame API (Prepare Data / Data Exploration Domain):**
1. **Relative OneLake Path (`Tables/ResearchProduct` — `A`):**
* In a Fabric notebook attached to `Lakehouse1`, relative paths resolve directly against the attached Lakehouse root (`Files/` and `Tables/`).
* Because `ResearchProduct` is a shortcut created inside the **`Tables`** section of `Lakehouse1` pointing to Delta-formatted files in `storage1`, `spark.read.format("delta").load("Tables/ResearchProduct")` reads the Delta table directly into a Spark DataFrame.







---

### 4. Distractor Analysis (Why Others Are Wrong)

* **B. `spark.read.format("delta").load("Files/ResearchProduct")`:** Points to the **`Files/`** (unmanaged) directory rather than **`Tables/`**—putting the shortcut in `Files` violates Contoso's requirement that all Research division data in the lakehouses must be presented as **managed tables in Lakehouse explorer**.


* **C. `external_table('Tables/ResearchProduct)`:** Uses the KQL (Eventhouse / Azure Data Explorer) `external_table()` function rather than PySpark, passes a path instead of a table identifier, and contains a syntax error (an unclosed single quote).


* **D. `external_table(ResearchProduct)`:** Also uses KQL `external_table()` syntax rather than PySpark and passes an unquoted identifier in Python.



---

### 5. All Three Contoso Notebook Variants Side-by-Side (DP-600 Quick Reference)

| Question Variant | Options Offered | Correct Answer | Why It Wins |
| --- | --- | --- | --- |
| **Variant 1** | `Tables/productline1/ResearchProduct` vs. `spark.sql("SELECT * FROM Lakehouse1.ResearchProduct")` | **`spark.sql("SELECT * FROM Lakehouse1.ResearchProduct")`** | `productline1` is not a subfolder under `Tables/`; two-part SQL namespace is valid |
| **Variant 2** | `Files/ResearchProduct` vs. `Lakehouse1.ResearchProduct` vs. `Lakehouse1.Tables.ResearchProduct` | **`spark.sql("SELECT * FROM Lakehouse1.ResearchProduct")`** | `Files/` breaks the managed-table requirement; `Tables` is a folder, not a SQL schema |
| **Variant 3 (Current)** | `Tables/ResearchProduct` vs. `Files/ResearchProduct` | **`spark.read.format("delta").load("Tables/ResearchProduct")`**| Uses the exact relative path `Tables/ResearchProduct` for the DataFrame `.load()` API |

<br>
<br>

---

### 6. Exam Keyword / Trap Alert

* **Trigger Phrases:** *"presented as managed tables in Lakehouse explorer"* + *"shortcut to storage1 named ResearchProduct"* + *"syntax should you use in a notebook"*.


* **Summary Rule Across All Three Variants:**
* Both **`spark.sql("SELECT * FROM Lakehouse1.ResearchProduct")`** and **`spark.read.format("delta").load("Tables/ResearchProduct")`** are valid ways to read the `ResearchProduct` shortcut in `Lakehouse1`—pick whichever one appears without extra subfolders (`productline1/`), without `.Tables.` in SQL, and without `Files/` (**Option A** here).



## Q126

![Q126](/question-images/q101-150/126.png)

### 1. Extracted Question Summary

* **Case Study Context (Contoso, Ltd.):**
* **Existing Data Environment:** An Azure Data Lake Storage Gen2 account named `storage1` contains Research division data for `Productline1` in **Delta** format.
* **Planned Changes:** In `Productline1ws`, create a lakehouse named `Lakehouse1`, and create a shortcut to `storage1` named `ResearchProduct`.
* **Data Preparation Requirements:** The Research division data for `Productline1` must be retrieved from `Lakehouse1` using Fabric notebooks, and all Research division data in the lakehouses must be presented as **managed tables in Lakehouse explorer**.
* **General Requirement:** Minimize implementation and maintenance effort when possible.




* **Question:** Which syntax should you use in a notebook to access the Research division data for `Productline1`?


* **Options:**
* **A.** `spark.sql("SELECT * FROM Lakehouse1.Tables.ResearchProduct")`
* **B.** `spark.read.format("delta").load("Tables/productline1/ResearchProduct")`
* **C.** `external_table(ResearchProduct)`
* **D.** `spark.read.format("delta").load("Tables/ResearchProduct")`




* **Visible Answer Key / Highlight in Screenshot:** `Answer: D` is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Correct Answer:** **D: `spark.read.format("delta").load("Tables/ResearchProduct")**`


* **Verification:** The displayed answer key (**D**) is **correct**. This is the fourth permutation of the Contoso notebook shortcut question, combining the invalid distractors from the previous variants into a single multiple-choice item while keeping **`spark.read.format("delta").load("Tables/ResearchProduct")`** as the sole valid option:


1. Because `storage1` holds **Delta** data and Contoso requires all Research division lakehouse data to appear as **managed tables in Lakehouse explorer**, the `ResearchProduct` shortcut is placed directly under the **`Tables/`** section of `Lakehouse1`.


2. When reading via the PySpark DataFrame file-path API (`spark.read.format("delta").load(...)`) in a notebook attached to `Lakehouse1`, the relative path resolves from the Lakehouse root as **`"Tables/ResearchProduct"`**.





---

### 3. Official Microsoft Justification

* **Reading Lakehouse Managed Table Shortcuts via PySpark DataFrame API (Prepare Data / Data Exploration Domain):**
1. **Flat `Tables/<ShortcutName>` Structure (`D`):**
* In a Microsoft Fabric Lakehouse, managed tables and table shortcuts sit directly inside the `Tables/` root folder (`Tables/ResearchProduct`) without intermediate workspace or product-line subfolders.


* Calling `spark.read.format("delta").load("Tables/ResearchProduct")` reads the Delta transaction log (`_delta_log`) and underlying Parquet files through the OneLake shortcut into a Spark DataFrame without copying or duplicating data.







---

### 4. Distractor Analysis (Why Others Are Wrong)

* **A. `spark.sql("SELECT * FROM Lakehouse1.Tables.ResearchProduct")`:** Invalid three-part SQL identifier—`Tables` is a OneLake folder directory, not a SQL schema name. In Spark SQL, the valid two-part table reference would be `Lakehouse1.ResearchProduct` (without `.Tables.`), so including `.Tables.` throws a table/view not found error.


* **B. `spark.read.format("delta").load("Tables/productline1/ResearchProduct")`:** Invalid relative path—`Productline1ws` is the Fabric workspace name (and `Productline1` is the business product line), not a subfolder inside `Tables/`. The shortcut `ResearchProduct` is created directly under `Tables/`.


* **C. `external_table(ResearchProduct)`:** Uses KQL (Eventhouse / Azure Data Explorer) syntax rather than PySpark/Spark SQL, and passes an unquoted identifier in Python.



---

### 5. Complete Master Matrix of All Four Contoso Notebook Variants (DP-600)

| Variant | Invalid Distractors Mixed In | Valid Option Present | Correct Answer |
| --- | --- | --- | --- |
| **Variant 1** | `Tables/productline1/ResearchProduct`, `external_table(...)` | Two-part Spark SQL | `spark.sql("SELECT * FROM Lakehouse1.ResearchProduct")`|
| **Variant 2** | `Files/ResearchProduct`, `Lakehouse1.Tables.ResearchProduct`, `external_table(...)` | Two-part Spark SQL | `spark.sql("SELECT * FROM Lakehouse1.ResearchProduct")`|
| **Variant 3** | `Files/ResearchProduct`, `external_table(...)` | Relative DataFrame path | `spark.read.format("delta").load("Tables/ResearchProduct")`|
| **Variant 4 (Current)** | `Lakehouse1.Tables.ResearchProduct`, `Tables/productline1/ResearchProduct`, `external_table(...)` | Relative DataFrame path | **`spark.read.format("delta").load("Tables/ResearchProduct")`**|

<br>
<br>

---

### 6. Exam Keyword / Trap Alert

* **Trigger Phrases:** *"presented as managed tables in Lakehouse explorer"* + *"shortcut to storage1 named ResearchProduct"* + *"syntax should you use in a notebook"*.


* **Four-Step Elimination Checklist for This Contoso Question:**
1. Reject any **`external_table(...)`** option (KQL syntax, not Spark).


2. Reject **`Files/...`** (unmanaged files, not managed tables).


3. Reject **`Tables/productline1/...`** (non-existent subfolder).


4. Reject **`Lakehouse1.Tables.ResearchProduct`** (invalid `.Tables.` in SQL)—leaving whichever valid form remains (**Option D** here).


## Q148

![Q149](/question-images/q101-150/148.png)

 ### 1. Extracted Question Summary

* **Case Study Context (Contoso, Ltd.):**
* **Existing Data Environment:** An Azure Data Lake Storage Gen2 account named `storage1` contains Research division data for `Productline1` in **Delta** format.
* **Planned Changes:** In `Productline1ws`, create a lakehouse named `Lakehouse1`, and create a shortcut to `storage1` named `ResearchProduct`.
* **Data Preparation Requirements:** The Research division data for `Productline1` must be retrieved from `Lakehouse1` using Fabric notebooks, and all Research division data in the lakehouses must be presented as **managed tables in Lakehouse explorer**.
* **General Requirement:** Minimize implementation and maintenance effort when possible.


* **Question:** Which syntax should you use in a notebook to access the Research division data for `Productline1`?
* **Options:**
* **A.** `spark.read.format("delta").load("Tables/ResearchProduct")`
* **B.** `spark.read.format("delta").load("Files/ResearchProduct")`
* **C.** `spark.sql("SELECT * FROM Lakehouse1.productline1.ResearchProduct")`
* **D.** `spark.read.format("delta").load("Tables/productline1/ResearchProduct")`


* **Visible Answer Key / Highlight in Screenshot:** Option **A** (`spark.read.format("delta").load("Tables/ResearchProduct")`) is boxed in red, and `Answer: A` is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Correct Answer:** **A: `spark.read.format("delta").load("Tables/ResearchProduct")**`


* **Verification:** Both the red selection box and the displayed answer key (**A**) are **correct**. This is yet another permutation of the exact same Contoso notebook shortcut item—this time swapping in a fake three-part SQL namespace (`Lakehouse1.productline1.ResearchProduct`) as Option C while keeping **`spark.read.format("delta").load("Tables/ResearchProduct")`** as the valid relative path:


1. Because `storage1` stores data in **Delta** format and Contoso mandates that all Research division lakehouse data appear as **managed tables in Lakehouse explorer**, the `ResearchProduct` shortcut is placed directly under **`Tables/`** inside `Lakehouse1`.


2. In a Fabric notebook attached to `Lakehouse1`, reading via the PySpark DataFrame file-path API (`spark.read.format("delta").load(...)`) uses the relative path **`"Tables/ResearchProduct"`**.





---

### 3. Official Microsoft Justification

* **Reading Lakehouse Managed Table Shortcuts via PySpark DataFrame API (Prepare Data / Data Exploration Domain):**
1. **Flat Relative Path (`Tables/ResearchProduct` — `A`):**
* In a Microsoft Fabric Lakehouse, managed tables and table shortcuts live directly under the `Tables/` root folder (`Tables/ResearchProduct`) without intermediate workspace or product-line folders.


* Calling `spark.read.format("delta").load("Tables/ResearchProduct")` reads the Delta transaction log (`_delta_log`) and underlying Parquet data through the OneLake shortcut into a Spark DataFrame.







---

### 4. Distractor Analysis (Why Others Are Wrong)

* **B. `spark.read.format("delta").load("Files/ResearchProduct")`:** Points to the **`Files/`** (unmanaged) directory rather than **`Tables/`**—creating the shortcut in `Files` violates Contoso's requirement that all Research division data in the lakehouses must be presented as **managed tables in Lakehouse explorer**.


* **C. `spark.sql("SELECT * FROM Lakehouse1.productline1.ResearchProduct")`:** Invalid three-part SQL namespace—`Productline1` is the business product line (and `Productline1ws` is the workspace name), not a schema inside `Lakehouse1`. In non-schema-enabled Fabric Lakehouses, Spark SQL uses the two-part `<LakehouseName>.<TableName>` identifier (`Lakehouse1.ResearchProduct`), so inserting `.productline1.` fails with a table/view not found error.


* **D. `spark.read.format("delta").load("Tables/productline1/ResearchProduct")`:** Invalid relative path—there is no `productline1` subfolder inside `Tables/`; the shortcut `ResearchProduct` sits directly at `Tables/ResearchProduct`.



---

### 5. Complete Elimination Checklist Across All Contoso Notebook Permutations (DP-600)

| Pattern in Option | Example from Question Bank | Why It Is Invalid |
| --- | --- | --- |
| **KQL function** | `external_table(ResearchProduct)` | KQL syntax (Eventhouse), not PySpark / Spark SQL |
| **`Files/` directory** | `.load("Files/ResearchProduct")` | Unmanaged file area; violates the managed-table requirement |
| **Extra folder under `Tables/**` | `.load("Tables/productline1/ResearchProduct")` | Lakehouse `Tables/` directory is flat (`Tables/<ShortcutName>`) |
| **Extra middle segment in SQL** | `Lakehouse1.Tables.ResearchProduct` or `Lakehouse1.productline1.ResearchProduct` | Spark SQL uses a two-part `<LakehouseName>.<TableName>` namespace (`Lakehouse1.ResearchProduct`) |
| **Valid forms (Pick whichever appears)** | **`spark.read.format("delta").load("Tables/ResearchProduct")`** or **`spark.sql("SELECT * FROM Lakehouse1.ResearchProduct")`** | Exact relative Delta table path or exact two-part Spark SQL table reference|


