# Renewal Questions

## Q1

![Q1](/question-images/renewal-questions/1.png)

### 1. Extracted Question Summary

* **Scenario:** You have a Microsoft Fabric tenant where all users are currently permitted to create Fabric items.
* **Requirement:** Block **specific users** from creating Fabric items.
* **Question:** What should you do **first**? (Select only one answer.)
* **Options:**
* **A.** From the Fabric admin portal, configure Capacity settings.
* **B.** From the Fabric admin portal, configure delegation.
* **C.** From the Microsoft 365 admin center, create a security group.
* **D.** From the Microsoft 365 admin center, modify the role assignment of each user.


* **Visible Answer Key / Highlight in Screenshot:** `Answer: C` is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Correct Answer:** **C: From the Microsoft 365 admin center, create a security group.**


* **Verification:** The displayed answer key (**C**) is **correct**. In Microsoft Fabric, tenant settings (such as **Users can create Fabric items** under *Fabric admin portal $\rightarrow$ Tenant settings $\rightarrow$ Microsoft Fabric*) can only target **security groups** (or Microsoft 365 groups / mail-enabled security groups)—not individual user accounts. Therefore, before you can configure the `"Except specific security groups"` exclusion list in the Fabric admin portal, you must **first** create a security group (in the Microsoft 365 admin center or Microsoft Entra admin center) containing the specific users you want to block.



---

### 3. Official Microsoft Justification

* **Fabric Tenant Settings & Security Group Scoping (Manage Governance and Security Domain):**
1. **Step 1 — Create a Security Group (`C`):**
* Fabric tenant-level governance switches under **Admin portal $\rightarrow$ Tenant settings** apply either to **The entire organization** or to **Specific security groups**, with an optional **Except specific security groups** exclusion box.
* Because Microsoft Fabric tenant settings cannot accept individual user UPNs directly, you must **first** create a security group (via the **Microsoft 365 admin center** or **Microsoft Entra ID**) and add the specific users to that group.


2. **Step 2 — Configure Tenant Settings in the Fabric Admin Portal:**
* Once the security group exists, a Fabric Administrator navigates to **Fabric admin portal $\rightarrow$ Tenant settings $\rightarrow$ Microsoft Fabric $\rightarrow$ Users can create Fabric items**, leaves the setting enabled for **The entire organization**, and adds the newly created security group under **Except specific security groups**.





---

### 4. Distractor Analysis (Why Others Are Wrong)

* **A. From the Fabric admin portal, configure Capacity settings:** Incorrect because **Capacity settings** govern compute SKUs, capacity admins, workspace assignments, and workload memory/smoothing—they do not control tenant-level permissions for which users can create Fabric items.
* **B. From the Fabric admin portal, configure delegation:** Incorrect because **Tenant settings delegation** allows a Fabric Administrator to delegate *management of tenant settings* down to capacity or workspace administrators—it does not block specific users from creating Fabric items.
* **D. From the Microsoft 365 admin center, modify the role assignment of each user:** Incorrect because Microsoft 365 directory/admin roles (such as Global Admin, Fabric Admin, or User) do not provide granular per-user toggles to block Fabric item creation—that restriction is enforced via **Fabric Tenant settings** scoped to a **security group**.

---

### 5. Exam Keyword / Trap Alert

* **Trigger Phrases:** *"All users are currently permitted to create Fabric items"* + *"block specific users from creating Fabric items"* + *"What should you do first?"*.


* **Tenant Governance Rule on DP-600:**
* Fabric **Tenant settings** target **security groups**, never individual user accounts.
* Whenever a question asks what to do **first** before restricting or enabling a Fabric tenant setting for specific users, the first step is to **create a security group** (`C`).



## Q2

![Q2](/question-images/renewal-questions/2.png)

### 1. Extracted Question Summary

* **Scenario:** You have a Microsoft Fabric tenant containing a workspace named `Workspace1`.
* **Requirements:**
1. Allow **many users** to **view multiple reports and dashboards** developed in `Workspace1`.
2. Follow the **principle of least privilege**.
3. **Minimize administrative effort**.


* **Question:** What should you use? (Select only one answer.)
* **Options:**
* **A.** a Microsoft Power BI app
* **B.** item-level permissions
* **C.** the Member workspace role
* **D.** the Viewer workspace role


* **Visible Answer Key / Highlight in Screenshot:** `The correct answer is: A` (`"a Microsoft Power BI app"`) is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Correct Answer:** **A: a Microsoft Power BI app**


* **Verification:** The displayed answer key (**A**) is **correct**. When distributing **multiple curated reports and dashboards** from a workspace to **many end users**, publishing a **Power BI app** (with audiences configured for security groups) satisfies both constraints simultaneously: it enforces **least privilege** by exposing only the selected reports and dashboards (hiding underlying workspace artifacts such as lakehouses, warehouses, pipelines, and semantic models), and it **minimizes administrative effort** by managing access for multiple items in a single packaged release rather than sharing items one by one.



---

### 3. Official Microsoft Justification

* **Distributing Content via Power BI Apps vs. Workspace Roles & Item Sharing (Manage Governance and Security Domain):**
1. **Why `a Microsoft Power BI app` (`A`) Satisfies Least Privilege:**
* Workspace roles (`Viewer`, `Contributor`, `Member`, `Admin`) expose **every item** inside `Workspace1`—including development/in-progress reports and underlying data engineering items (Lakehouses, Warehouses, Dataflows, Semantic Models).
* A **Power BI app** acts as a read-only presentation layer where authors explicitly select only the finished reports and dashboards to publish, and can even segment visibility by **App Audiences** without exposing the underlying workspace.


2. **Why `a Microsoft Power BI app` (`A`) Minimizes Administrative Effort:**
* Rather than granting **item-level permissions** (`B`) separately across dozens of individual reports and dashboards for many users—and manually sharing every newly added report later—an app bundles all selected reports and dashboards into one navigation experience governed by a single set of audience permissions (paired with Microsoft Entra security groups).





---

### 4. Distractor Analysis (Why Others Are Wrong)

* **B. item-level permissions:** Satisfies least privilege for a single item, but violates **"minimize administrative effort"** when granting many users access to **multiple** reports and dashboards, because permissions must be configured and maintained item by item.
* **C. the Member workspace role:** Severely violates the **principle of least privilege** because `Member` grants full read, edit, delete, and sharing permissions across every item in `Workspace1`.
* **D. the Viewer workspace role:** Violates **least privilege** in a multi-item Fabric workspace because `Viewer` exposes **all** items in `Workspace1` (including unfinished reports and underlying semantic models/SQL endpoints) rather than curating only the intended reports and dashboards.

---

### 5. Content Distribution Decision Matrix (DP-600 Quick Reference)

| Distribution Mechanism | Best-Fit Exam Scenario | Least Privilege? | Admin Effort for Many Items & Users |
| --- | --- | --- | --- |
| **Power BI App (`A`)** | **Many users** need read-only access to **multiple reports and dashboards** | **Yes** (hides workspace & other artifacts) | **Low** (single packaged audience) |
| **Item-Level Permissions (`B`)** | **One or a few users** need access to a **single specific item** (e.g., one Lakehouse or report) | **Yes** | High if scaled across many items |
| **Workspace `Viewer` Role (`D`)** | Internal team members need read access to **everything** inside a workspace | No (exposes all workspace items) | Low |
| **Workspace `Member` Role (`C`)** | Co-authors/leads who need to edit, publish, and share workspace items | No | Low |

---

### 6. Exam Keyword / Trap Alert

* **Trigger Phrases:** *"allow many users to view multiple reports and dashboards"* + *"principle of least privilege"* + *"minimize administrative effort"*.


* **Distribution Rule on DP-600:**
* **1 item** + least privilege $\rightarrow$ **Item-level permissions**
* **Multiple reports/dashboards** + **many users** + least privilege + low admin effort $\rightarrow$ **Microsoft Power BI app** (`A`)

Power BI **dashboards are included** in Power BI apps—alongside reports, scorecards, and links—so you can package both reports and dashboards together inside a single app.

Here is how Power BI apps handle different workspace items:

* **Included in a Power BI App:**
* **Reports** (both standard interactive Power BI reports and paginated reports)
* **Dashboards** (created in the Power BI service within that workspace)
* **Scorecards** (Metrics)
* **External / internal links** (such as a link to a form or documentation)


* **Not Included Directly in the App Navigation (Remain Underlying Workspace Dependencies):**
* **Semantic models** (and dataflows, lakehouses, warehouses, notebooks, or pipelines) are not published as standalone browsable items in the app menu; instead, the app automatically inherits and manages the underlying semantic model permissions needed for the included reports and dashboards to render.



### Why That Matters for the Exam Question

In **Question 2**, the prompt specifically says: *"allow many users to view multiple reports and dashboards developed in Workspace1"*. Because a Power BI app natively bundles **both** reports and dashboards from `Workspace1` into one curated navigation experience (and can segment visibility across different **App Audiences**), **Option A (`a Microsoft Power BI app`)** directly covers both item types without exposing the rest of the workspace or requiring item-by-item sharing.

*(Note: A common point of confusion comes from **Org Apps** in Fabric—a newer Fabric feature that packages multiple Fabric items like notebooks, reports, and Real-Time Dashboards across workspaces—versus classic **Workspace Power BI Apps**, which have always supported Power BI **reports and dashboards** from a single workspace.)*


## Q3
![Q3](/question-images/renewal-questions/3.png)


## Q4
![Q4](/question-images/renewal-questions/4.png)

### 1. Extracted Question Summary

* **Scenario:** You have a Microsoft Fabric tenant containing `Workspace1` (assigned to a Fabric capacity) with four items: `Report1`, `SemanticModel1`, `Lakehouse1`, and `Dashboard1`.
* **Question:** Which items can you endorse? (Select only one answer.)
* **Options:**
* **A.** Dashboard1 only
* **B.** SemanticModel1 only
* **C.** Lakehouse1 only
* **D.** Report 1, SemanticModel1, and Lakehouse1
* **E.** Report1 and SemanticModel1 only
* **F.** Report1 only


* **Visible Answer Key / Highlight in Screenshot:** Option **E** (`Report1 and SemanticModel1 only`) is boxed in red, and `The correct answer is: E` (`"Report1 and SemanticModel1 only"`) is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Correct Answer:** **E: Report1 and SemanticModel1 only** (per the classic DP-600 exam question bank, though note a nuance below regarding Fabric product updates).


* **Verification:**
* **By the DP-600 exam question bank's scoring key (`E`):** This question is written around the original Power BI / Fabric endorsement scope, where **dashboards (`Dashboard1`) cannot be endorsed**, and the question tests the distinction between **Reports + Semantic Models (`Report1` and `SemanticModel1`)** versus **Dashboards (`Dashboard1`)**.
* **Important Technical Caveat (Lakehouses in Microsoft Fabric):** In current Microsoft Fabric documentation (*Endorsement overview — Endorsable Fabric items*), Microsoft actually supports endorsing **all Fabric items**—including **Lakehouses (`Lakehouse1`)**, Warehouses, Dataflows, Data Pipelines, Reports, and Semantic Models—while **Power BI Dashboards (`Dashboard1`)** and **Workspaces** remain **not endorsable**. However, because **every option containing `Dashboard1` (`A`) is invalid** and the exam question bank explicitly keys **E (`Report1 and SemanticModel1 only`)** as the intended answer (based on the earlier Power BI endorsement syllabus where only semantic models, reports, dataflows, and apps were endorsable), **E** is the answer you must select to get the point on this exact test question.





---

### 3. Official Microsoft Justification

* **Endorsement (Promoted & Certified Badges) in Microsoft Fabric (Manage Governance and Security Domain):**
1. **What Endorsement Does:**
* Endorsement lets organizations identify authoritative, trustworthy items in OneLake Data Hub and search results using two badges: **Promoted** (any user with write/member/admin permissions on the item can apply it) and **Certified** (restricted to authorized reviewers designated in the Fabric Admin Portal).


2. **Why `Dashboard1` Is Excluded:**
* Microsoft explicitly **does not support endorsing Power BI dashboards** (or workspaces)—only underlying data/reporting artifacts (`SemanticModel1`, `Report1`, etc.) can carry `Promoted` or `Certified` badges.




3. **Why the Exam Keys `E` Over `D`:**
* When this DP-600 item was authored (ported from the PL-300/DP-600 transition pool), endorsement applied only to Power BI items (**Semantic models**, **Reports**, **Dataflows**, and **Apps**)—before Fabric later expanded endorsement support to Lakehouses (`Lakehouse1`). Selecting **E (`Report1 and SemanticModel1 only`)** matches the official exam answer key.

---

### 4. Distractor Analysis (Why Others Are Wrong)

* **A. Dashboard1 only:** Incorrect because **dashboards cannot be endorsed** in Power BI or Microsoft Fabric.


* **B. SemanticModel1 only:** Incomplete—both **reports (`Report1`)** and **semantic models (`SemanticModel1`)** can be endorsed.


* **C. Lakehouse1 only:** Incomplete (even under updated Fabric rules, `Report1` and `SemanticModel1` are also endorsable).


* **D. Report 1, SemanticModel1, and Lakehouse1:** Technically true in live Microsoft Fabric environments today (since Fabric added endorsement for Lakehouses and other Fabric items), **but marked wrong by this exam question's key** because the question predates Lakehouse endorsement support.


* **F. Report1 only:** Incomplete—`SemanticModel1` is also endorsable.


---

### 5. Exam Keyword / Trap Alert

* **Trigger Phrases:** `Workspace1` contains `Report1`, `SemanticModel1`, `Lakehouse1`, `Dashboard1` + *"Which items can you endorse?"*.


* **Key Takeaways for Exam Day:**
1. **Dashboards (`Dashboard1`)** can **never** be endorsed—eliminate any option mentioning dashboards immediately.


2. For this specific legacy DP-600 question stem (`Report1`, `SemanticModel1`, `Lakehouse1`, `Dashboard1`), select **E (`Report1 and SemanticModel1 only`)** to match the exam scoring key.



## Q5

![Q5](/question-images/renewal-questions/5.png)

### 1. Extracted Question Summary

* **Scenario:** You have a Microsoft Fabric tenant where a user creates and shares a Power BI report using **default permissions** to all users in the organization.
* **Question:** Which actions can all the users perform with the shared report? (Select only one answer.)
* **Options:**
* **A.** view and modify only
* **B.** view and share only
* **C.** view, modify, and share
* **D.** view only


* **Visible Answer Key / Highlight in Screenshot:** Option **B** (`view and share only`) is boxed in red, and `The correct answer is: B` (`"view and share only"`) is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Correct Answer:** **B: view and share only**


* **Verification:** Both the red selection box and the displayed answer key (**B**) are **correct**. When you share a Power BI report directly in Microsoft Fabric / the Power BI service using the standard **Share** dialog without changing the default checkboxes, the **"Allow recipients to share this report"** (`Reshare`) option is **checked by default**, whereas **"Allow recipients to build content with the data associated with this report"** (`Build`) is unchecked—and direct item sharing **does not** grant edit/modify rights on the report itself.



---

### 3. Official Microsoft Justification

* **Power BI Report Direct Sharing Default Permissions (Manage Governance and Security Domain):**
1. **Read (`view`):** Sharing a report grants recipients `Read` permission to open and interact with (view/filter) the report.
2. **Reshare (`share` — Checked by Default):** In the standard Power BI / Fabric **Share report** dialog, the checkbox **"Allow recipients to share this report"** is **enabled by default** (unless explicitly unchecked by the sharer or disabled tenant-wide by a Fabric Administrator). This grants recipients `Read, Reshare` item permissions so they can forward/reshare the report link with others.
3. **No Modify Rights (`modify` Not Granted):** Direct report sharing is strictly a consumer permission mechanism—recipients cannot edit, overwrite, or delete the original report definition in the workspace (modifying a report requires **Contributor**, **Member**, or **Admin** workspace membership).



---

### 4. Distractor Analysis (Why Others Are Wrong)

* **A. view and modify only:** Incorrect because direct item sharing **does not** grant `modify` permissions on the report, and it omits `share` (`Reshare`), which is enabled by default.
* **C. view, modify, and share:** Incorrect because sharing a report never grants `modify` (edit) rights to the underlying report; editing requires at least the **Contributor** workspace role.
* **D. view only:** This is the classic exam trap—recipients only get `view only` (`Read`) if you explicitly **uncheck** *"Allow recipients to share this report"* in the Share dialog; with **default permissions**, resharing is enabled (`view and share only`).

---

### 5. Direct Report Sharing Checkboxes Quick Reference (DP-600)

| Share Dialog Option | Default State When Sharing a Report | Resulting Capability |
| --- | --- | --- |
| **Base Share Access (`Read`)** | Enabled | **View** and interact with the report |
| **Allow recipients to share this report (`Reshare`)** | **Checked (Default)** | **Share** (reshare) the report with other users |
| **Allow recipients to build content with the data (`Build`)** | Unchecked | Create new reports/Excel PivotTables on the underlying semantic model |
| **Edit / Modify Report** | Not available via Share | Requires **Contributor**, **Member**, or **Admin** workspace role |

---

### 6. Exam Keyword / Trap Alert

* **Trigger Phrases:** *"shares a report that has default permissions to all the users in an organization"* + *"Which actions can all the users perform"*.


* **Default Share Rule on DP-600:**
* Sharing a Power BI report with **default settings** grants **`Read` + `Reshare**` (**view and share only**, Option **B**), **never** `modify`.


## Q6

![Q6](/question-images/renewal-questions/6.png)


## Q7

![Q7](/question-images/renewal-questions/7.png)

### 1. Extracted Question Summary

* **Scenario:** You have a Microsoft Fabric tenant containing a lakehouse named `Lakehouse1`.
* **Requirement:** Use the **Delete data activity** to remove existing data in `Lakehouse1`.
* **Question:** What should you create **first**? (Select only one answer.)
* **Options:**
* **A.** a dataflow
* **B.** a lookup
* **C.** a pipeline
* **D.** a shortcut


* **Visible Answer Key / Highlight in Screenshot:** Option **C** (`a pipeline`) is boxed in red, and `The correct answer is: C` (`"a pipeline"`) is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Correct Answer:** **C: a pipeline**


* **Verification:** Both the red selection box and the displayed answer key (**C**) are **correct**. In Microsoft Fabric Data Factory, the **Delete data activity** is an orchestration control-flow activity that exists exclusively inside a **Data pipeline**—you cannot create or execute a Delete data activity standalone or inside a Dataflow Gen2, so creating **a pipeline** is the mandatory first step.



---

### 3. Official Microsoft Justification

* **Fabric Data Factory — Delete Data Activity Architecture (Prepare Data / Data Ingestion & Orchestration Domain):**
1. **Where the Delete Data Activity Lives (`a pipeline` — `C`):**
* In Microsoft Fabric, the **Delete data activity** is a native pipeline activity used to clean up or purge files/folders from OneLake (`Lakehouse1` `Files` section) or supported external storage stores before or after data movement.
* Because activities only exist within a pipeline canvas, you must **first create a Data pipeline** (`New item` $\rightarrow$ `Data pipeline`), add the **Delete data** activity onto the pipeline canvas, and then point its **Source** dataset/connection to `Lakehouse1`.





---

### 4. Distractor Analysis (Why Others Are Wrong)

* **A. a dataflow:** Incorrect because **Dataflow Gen2** is a Power Query transformation tool for ingesting and transforming tables—it does not contain a **Delete data activity** for deleting files or folders from a lakehouse.
* **B. a lookup:** Incorrect because **Lookup** is itself another activity *inside* a Data pipeline (used to read metadata, configuration records, or file lists); you still have to create **a pipeline** (`C`) first before adding either a Lookup or Delete data activity.
* **D. a shortcut:** Incorrect because a **OneLake shortcut** creates a virtual pointer to external or internal storage data without copying it; it is neither a prerequisite for nor a container of the **Delete data activity**.

---

### 5. Exam Keyword / Trap Alert

* **Trigger Phrases:** *"use the Delete data activity"* + *"remove the existing data in Lakehouse1"* + *"What should you create first?"*.


* **Fabric Data Factory Activity Rule on DP-600:**
* Whenever a question names a Data Factory orchestration activity (**Delete data**, **Copy data**, **Lookup**, **Get Metadata**, **ForEach**, **Stored procedure**), it lives inside a **Data pipeline** (`C`)—never inside a Dataflow Gen2 (`A`).


## Q8

![Q8](/question-images/renewal-questions/8.png)

### 1. Extracted Question Summary

* **Scenario:** You have a Microsoft Fabric tenant and plan to create a Data pipeline that downloads a comma-separated (CSV) dataset from a public GitHub repository.
* **Requirement:** Specify which HTTP request method to use when defining the connection to the data source.
* **Options:**
* **A.** CONNECT
* **B.** GET
* **C.** OPTIONS
* **D.** PUT


* **Visible Answer Key / Highlight in Screenshot:** **`GET`** (Option B) is boxed in red, and `The correct answer is: B` (`"GET"`) is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Correct Answer:** **B: GET**


* **Verification:** Both the red selection box and the displayed answer key (**B**) are **correct**. Downloading a raw CSV file over HTTPS from a public GitHub repository uses the HTTP connector (or REST connector) in a Fabric Data pipeline Copy activity, where reading/downloading a resource from a URL requires the HTTP **`GET`** method.



---

### 3. Official Microsoft Justification

* **Fabric Data Factory HTTP / REST Connector Configuration (Prepare Data / Data Ingestion Domain):**
1. **Why `GET` (`B`) Is Used to Download a CSV Dataset:**
* In a Fabric Data pipeline **Copy data** activity, connecting to a public raw file URL (such as `[https://raw.githubusercontent.com/](https://raw.githubusercontent.com/)<user>/<repo>/<branch>/file.csv`) uses the **HTTP** (or **REST**) connector with **Anonymous** authentication.
* In the Source settings of the Copy activity, the **Request method** property specifies the HTTP verb sent to the endpoint: **`GET`** is the standard HTTP read/retrieval method used to download file payloads without modifying server state.





---

### 4. Distractor Analysis (Why Others Are Wrong)

* **A. CONNECT:** Used to establish a two-way tunnel (such as through an HTTP proxy), not to retrieve a CSV file payload—and it is not a supported Copy activity source request method in Fabric Data Factory.
* **C. OPTIONS:** Queries the communication options/CORS capabilities supported by the target server without downloading the dataset itself.
* **D. PUT:** Uploads or replaces a resource on the target server rather than downloading an existing file.

---

### 5. HTTP Connector Request Methods Quick Reference (DP-600)

| HTTP Method | Fabric Copy Activity Support | Purpose |
| --- | --- | --- |
| **`GET` (`B`)** | **Supported** | **Retrieve / download** data or files (e.g., public CSV on GitHub) |
| **`POST`** | Supported | Submit a query payload or filter body to an API endpoint to retrieve results |
| **`PUT` (`D`)** | Not used as Copy Source | Create or overwrite a resource on a remote server |
| **`OPTIONS` (`C`)** / **`CONNECT` (`A`)** | Not used as Copy Source | Inspect allowed HTTP methods or establish proxy tunnels |

---

### 6. Exam Keyword / Trap Alert

* **Trigger Phrases:** *"create a pipeline that will download a comma-separated dataset from a public GitHub repository"* + *"request method to use when defining the connection"*.


* **HTTP Connector Rule on DP-600:**
* **Downloading a public file (CSV/JSON) from a URL** $\rightarrow$ HTTP connector + Anonymous authentication + **`GET`** request method (`B`).



## Q9

![Q9](/question-images/renewal-questions/9.png)

### 1. Extracted Question Summary

* **Scenario:** You have a Microsoft Fabric tenant containing a warehouse named `Warehouse1`.
* **Requirements:** Use a **Data Factory pipeline** to:
1. **Ingest** data from **multiple supported data sources**,
2. **Transform** the data, and
3. **Merge** the data before saving the results to `Warehouse1`.


* **Question:** Which pipeline activity should you use? (Select only one answer.)
* **Options:**
* **A.** Copy data activity
* **B.** Dataflow activity
* **C.** Notebook activity
* **D.** Spark job definition activity
* **E.** Stored procedure activity


* **Visible Answer Key / Highlight in Screenshot:** Option **B** (`Dataflow activity`) is boxed in red, and `The correct answer is: B` (`"Dataflow activity"`) is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Correct Answer:** **B: Dataflow activity**


* **Verification:** Both the red selection box and the displayed answer key (**B**) are **correct**. Inside a Fabric Data Factory pipeline, the **Dataflow activity** executes a **Dataflow Gen2**—which natively connects to multiple supported data sources, provides Power Query transformations (including **Merge queries** / joins and **Append queries**), and writes the resulting output directly to a **Fabric Warehouse (`Warehouse1`)** data destination.



---

### 3. Official Microsoft Justification

* **Fabric Data Factory Pipeline Activities — Dataflow Activity vs. Copy Data & Spark Activities (Prepare Data / Ingestion & Transformation Domain):**
1. **Why `Dataflow activity` (`B`) Fits Every Requirement:**
* **Multiple sources + Transform + Merge:** A single **Dataflow Gen2** (triggered inside a pipeline via the **Dataflow activity**) can connect to multiple disparate data sources, apply rich Power Query transformations (filtering, type casting, calculated columns), **merge** (join) queries across those sources, and load the final table straight into `Warehouse1` via a configured **Warehouse data destination**.
* **Direct Warehouse Destination:** Unlike Spark-based items (`Notebook` or `Spark job definition`), Dataflow Gen2 natively supports a **Fabric Warehouse** (`Warehouse1`) as a built-in destination without requiring custom JDBC/Spark connector configuration.





---

### 4. Distractor Analysis (Why Others Are Wrong)

* **A. Copy data activity:** Designed for high-throughput point-to-point data movement (one source to one destination per Copy activity with basic column mapping); it cannot ingest from **multiple** sources simultaneously, perform complex transformations, or **merge** datasets before loading into `Warehouse1`.
* **C. Notebook activity / D. Spark job definition activity:** Spark runs against Lakehouses/OneLake using Spark SQL or PySpark—it cannot natively write directly to a Fabric Warehouse's T-SQL tables without staging in a Lakehouse or using the Spark Warehouse connector, and it is not the standard multi-source Power Query merge pattern tested here.
* **E. Stored procedure activity:** Executes T-SQL code *inside* `Warehouse1` on data already accessible to the warehouse—it cannot ingest data from external/multiple data sources on its own.

---

### 5. Pipeline Activity Decision Matrix (DP-600 Quick Reference)

| Pipeline Activity | Primary Role in Fabric Data Factory | Can Ingest Multiple Sources + Transform + Merge into Warehouse? |
| --- | --- | --- |
| **Dataflow activity (`B`)** | Runs a **Dataflow Gen2** (Power Query low-code ETL: ingest multiple sources, transform, merge/append, load to Warehouse/Lakehouse) | **Yes** |
| **Copy data activity (`A`)** | Fast raw data ingestion from a single source to a single destination with minimal mapping | No |
| **Notebook activity (`C`)** | Interactive PySpark / Spark SQL / Scala transformations primarily targeting Lakehouse Delta tables | Not directly without extra connectors |
| **Spark job definition (`D`)** | Batch compiled Spark applications (Python/Scala/Java) targeting Lakehouse storage | Not directly without extra connectors |
| **Stored procedure (`E`)** | Runs T-SQL transformations inside `Warehouse1` after data is already landed | No (cannot ingest external sources) |

---

### 6. Exam Keyword / Trap Alert

* **Trigger Phrases:** *"use a Data Factory pipeline to ingest data from multiple supported data sources, transform the data, and then merge the data before saving the results to Warehouse1"*.
* **Pipeline Activity Rule on DP-600:**
* **1 source $\rightarrow$ 1 sink (as-is copy)** $\rightarrow$ **Copy data activity** (`A`)
* **Multiple sources + transform + merge $\rightarrow$ Warehouse (`Warehouse1`)** $\rightarrow$ **Dataflow activity** (`B`)
* **In-warehouse T-SQL transformation (post-load)** $\rightarrow$ **Stored procedure activity** (`E`)


## Q10
![Q10](/question-images/renewal-questions/10.png)

### 1. Extracted Question Summary

* **Scenario:** You have a Fabric tenant containing a lakehouse named `Lakehouse1`.
* **Requirements:** Use a **Data Factory pipeline** to create a repeatable process that:
1. **Ingests** Parquet files stored on a **network drive** (on-premises file system via an On-premises Data Gateway), and
2. **Loads** them directly into `Lakehouse1` as a **Delta table** **without any transformations**.


* **Question:** Which pipeline activity should you use? (Select only one answer.)
* **Options:**
* **A.** Copy data activity
* **B.** Get Metadata activity
* **C.** Lookup activity
* **D.** Notebook activity
* **E.** Stored procedure activity


* **Visible Answer Key / Highlight in Screenshot:** Option **A** (`Copy data activity`) is boxed in red, and `The correct answer is: A` (`"Copy data activity"`) is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Correct Answer:** **A: Copy data activity**


* **Verification:** Both the red selection box and the displayed answer key (**A**) are **correct**. When you need a repeatable, high-throughput pipeline process to ingest raw files from an external or on-premises source (such as a network drive via an On-premises Data Gateway) and write them directly into a Fabric Lakehouse **Tables** folder as a **Delta table without transformations**, the **Copy data activity** is the purpose-built, low-code activity designed specifically for that task.



---

### 3. Official Microsoft Justification

* **Fabric Data Factory — Copy Data Activity for Direct Ingestion to Lakehouse Delta Tables (Prepare Data / Ingestion Domain):**
1. **Native On-Premises / Network Drive Connectivity + Direct Delta Table Output:**
* The **Copy data activity** supports connecting to an on-premises **File System** (network share) through an **On-premises Data Gateway**, reading Parquet files natively, and writing directly to a **Lakehouse (`Tables`)** destination—automatically converting and registering the ingested data in **Delta Lake** format (with `Append` or `Overwrite` table actions).


2. **Zero-Transformation Requirement (`without any transformations`):**
* Microsoft guidance explicitly recommends the **Copy data activity** over Dataflow Gen2 or Spark Notebooks when data is being moved as-is (`no transformations` beyond optional column mapping or file-to-Delta format conversion), minimizing compute overhead and maximizing ingestion throughput.





---

### 4. Distractor Analysis (Why Others Are Wrong)

* **B. Get Metadata activity:** Only inspects file/folder properties (such as file names, item types, row counts, or last modified timestamps) for control-flow logic—it does not read file payloads or load data into a Delta table.
* **C. Lookup activity:** Reads small configuration values or query results (up to 5,000 rows / 4 MB) to pass parameters to downstream pipeline activities—it is not built for bulk file ingestion into Lakehouse Delta tables.
* **D. Notebook activity:** Executes Spark code (`PySpark` / `Spark SQL`) inside Fabric's managed Spark compute, which does not natively connect directly to an on-premises network drive via an On-premises Data Gateway and introduces unnecessary code-first compute when **no transformations** are needed.
* **E. Stored procedure activity:** Executes T-SQL stored procedures inside a Fabric Warehouse or SQL Server—it cannot ingest Parquet files from a network drive or write Delta tables to `Lakehouse1`.

---

### 5. Pipeline Ingestion Activities Quick Reference (DP-600)

| Pipeline Activity | Primary Function in Fabric Data Factory | Moves Files into Lakehouse Delta Table? |
| --- | --- | --- |
| **Copy data activity (`A`)** | High-throughput ingestion from on-premises/cloud sources straight into Lakehouse `Files` or `Tables` (Delta) **without transformations** | **Yes** |
| **Get Metadata activity (`B`)** | Retrieves folder/file attributes (existence, child items, size, modified date) for pipeline branching | No |
| **Lookup activity (`C`)** | Fetches control/parameter records from a table or file for downstream activities | No |
| **Notebook activity (`D`)** | Code-first Spark transformations (`PySpark` / `Spark SQL`) on OneLake/cloud data | Only after data is accessible to Spark |
| **Stored procedure (`E`)** | Runs T-SQL logic inside a Warehouse or SQL database | No |

---

### 6. Exam Keyword / Trap Alert

* **Trigger Phrases:** *"ingest Parquet files stored on a network drive and load them to Lakehouse1 as a Delta table without any transformations"*.


* **Ingestion Rule on DP-600:**
* **Raw source $\rightarrow$ Lakehouse Delta table + `without any transformations**` $\rightarrow$ **Copy data activity** (`A`).


* **Multiple sources + transform + merge $\rightarrow$ Warehouse/Lakehouse** $\rightarrow$ **Dataflow activity** (`Dataflow Gen2`).


## Q11

![Q11](/question-images/renewal-questions/11.png)



## Q12

![Q12](/question-images/renewal-questions/12.png)



## Q13

![Q13](/question-images/renewal-questions/13.png)



## Q14

![Q14](/question-images/renewal-questions/14.png)



## Q15

![Q15](/question-images/renewal-questions/15.png)


## Q16

![Q16](/question-images/renewal-questions/16.png)



## Q17

![Q17](/question-images/renewal-questions/17.png)


## Q18

![Q18](/question-images/renewal-questions/18.png)


## Q19

![Q19](/question-images/renewal-questions/19.png)



## Q20

![Q20](/question-images/renewal-questions/20.png)

### 1. Extracted Question Summary

* **Scenario:** You have a Microsoft Fabric tenant containing a lakehouse named `Lakehouse1`. You create several tables in `Lakehouse1` and load data into them.
* **Requirement:** Define relationships for the **default semantic model** in `Lakehouse1`.
* **Question:** What should you do **first**? (Select only one answer.)
* **Options:**
* **A.** From the Fabric lakehouse view, connect to SQL analytics endpoint.
* **B.** From the Fabric lakehouse view, disable the Sync the default Power BI semantic model option.
* **C.** From the Microsoft Fabric portal, switch to the Model view of the Data Warehouse experience.
* **D.** From the Microsoft Fabric portal, switch to the Query view of the Data Warehouse experience.


* **Visible Answer Key / Highlight in Screenshot:** `The correct answer is: A` (`"From the Fabric lakehouse view, connect to SQL analytics endpoint."`) is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Correct Answer:** **A: From the Fabric lakehouse view, connect to SQL analytics endpoint.**


* **Verification:** The displayed answer key (**A**) is **correct**. When working in the **Lakehouse explorer** (`Lakehouse view`)—which displays `Tables` and `Files`—you cannot edit the default Power BI semantic model directly. You must **first** switch from the **Lakehouse** view to the **SQL analytics endpoint** using the mode-switcher dropdown in the top-right corner of the Lakehouse editor; once inside the SQL analytics endpoint experience, you can open the **Model** view (bottom-left tab) to define relationships, measures, and hierarchies on the default semantic model.



---

### 3. Official Microsoft Justification

* **Editing the Default Power BI Semantic Model in Fabric (Design and Build Semantic Models Domain):**
1. **Step 1 — Switch to the SQL Analytics Endpoint (`A`):**
* Every Fabric Lakehouse automatically provisions an accompanying **SQL analytics endpoint** and a **default Power BI semantic model** (unless disabled/deprecated in newer tenant configurations, though this workflow defines the standard DP-600 exam UI path).
* In the **Lakehouse** view, the ribbon and left-hand navigation only expose data engineering operations (`Files`, `Tables`, `Load to Tables`, `New notebook`, `New Dataflow Gen2`). To access semantic modeling tools, you must **first** click the mode dropdown at the top-right (`Lakehouse` $\rightarrow$ **`SQL analytics endpoint`**).




2. **Step 2 — Open the Model View to Create Relationships:**
* After switching into the **SQL analytics endpoint**, three views appear at the bottom-left of the canvas: **Data**, **Query**, and **Model**. Selecting **Model** opens the semantic model diagram where you drag columns between tables to define relationships.





---

### 4. Distractor Analysis (Why Others Are Wrong)

* **B. From the Fabric lakehouse view, disable the Sync the default Power BI semantic model option:** Incorrect because disabling automatic sync stops newly created Lakehouse tables from being automatically added to the default semantic model—it does not open the modeling canvas or allow you to define relationships.
* **C. From the Microsoft Fabric portal, switch to the Model view of the Data Warehouse experience:** Incorrect as a **first** step because `Lakehouse1` opens in the **Lakehouse** view by default, and the **Model** view tab is only accessible *after* you first switch `Lakehouse1` to its **SQL analytics endpoint** (`A`).


* **D. From the Microsoft Fabric portal, switch to the Query view of the Data Warehouse experience:** Incorrect on two counts: **Query** view is for writing T-SQL `SELECT` queries (not defining semantic model relationships), and you must first switch to `Lakehouse1`'s **SQL analytics endpoint** (`A`) before any SQL/Model tabs appear.



---

### 5. Lakehouse vs. SQL Analytics Endpoint Navigation Quick Reference (DP-600)

| UI Mode / View | How to Reach It | Available Capabilities |
| --- | --- | --- |
| **Lakehouse view** | Default view when opening `Lakehouse1` | Browse `Files` & `Tables`, load files to Delta tables, launch Notebooks / Dataflows |
| **SQL analytics endpoint (`A`)** | Top-right switcher inside `Lakehouse1` (`Lakehouse` $\rightarrow$ `SQL analytics endpoint`) | Unlocks **Data**, **Query** (T-SQL), and **Model** views for `Lakehouse1` |
| **Model view (inside SQL endpoint)** | Bottom-left **Model** tab *after* connecting to the SQL analytics endpoint | Define **relationships**, DAX measures, display folders, and column properties on the default semantic model |

---

### 6. Exam Keyword / Trap Alert

* **Trigger Phrases:** *"contains a lakehouse named Lakehouse1"* + *"define relationships for the default semantic model in Lakehouse1"* + *"What should you do first?"*.


* **UI Sequence Rule on DP-600:**
1. **First:** From the Lakehouse view, connect/switch to the **SQL analytics endpoint** (`A`).


2. **Second:** Switch to the **Model** view tab at the bottom-left and create the table relationships.


## Q21

![Q21](/question-images/renewal-questions/21.png)



## Q22

![Q22](/question-images/renewal-questions/22.png)


## Q23
![Q23](/question-images/renewal-questions/23.png)


## Q24
![Q24](/question-images/renewal-questions/24.png)


## Q25

![alt text](/question-images/renewal-questions/25.png)

### 1. Extracted Question Summary

* **Scenario:** You use Microsoft Power BI Desktop to generate and display DAX query-based visuals, and you plan to use **Performance analyzer** to determine how long it takes to load a visual included in a report.
* **Requirement:** Eliminate any impact of the **visual cache** on your performance analysis.
* **Question:** What should you do **first**? (Select only one answer.)
* **Options:**
* **A.** Add a blank page to the report.
* **B.** Change the filter on the visual.
* **C.** Refresh the data model.
* **D.** Reopen the Performance Analyzer pane.


* **Visible Answer Key / Highlight in Screenshot:** `The correct answer is: B` (`Change the filter on the visual.`) is displayed at the bottom.



---

### 2. Correct Answer & Verification

* **Correct Answer:** **B: Change the filter on the visual.** (as scored by the exam key, though see the critical nuance below comparing Microsoft's official documentation for `A` vs. `B`).


* **Verification:**
* **Why `B` (`Change the filter on the visual`) is keyed as correct in this question bank:** In Power BI Desktop, both the visual-level cache and the VertiPaq Formula Engine query cache store results keyed by the exact DAX query signature (including filter context). Changing a filter or slicer value alters the filter context and forces Power BI to generate and execute a **new, uncached DAX query** rather than serving a cached result.


* **Important Official Microsoft Documentation Nuance (`A: Add a blank page to the report`):** In Microsoft's official Power BI documentation (*Use Performance Analyzer to examine report element performance — Clear the visual cache*), Microsoft's recommended procedure to clear the **visual cache** before starting a recording is actually to **add a blank page** to the `.pbix` file, switch to that blank page, save/reopen the file (so the report opens on the blank page with zero visuals rendered into cache), start Performance Analyzer, and then navigate back to the target report page. However, because **only adding a blank page (`A`) without saving and reopening the file does not clear an already-populated cache**, this specific DP-600 question item keys **B (`Change the filter on the visual`)** as the immediate action to bypass cached visual results.





---

### 3. Official Microsoft Justification

* **Bypassing Visual & Query Caching During Performance Analysis (Optimize Enterprise-Scale Semantic Models Domain):**
1. **How Visual & Query Caching Skew Recordings:**
* When a report page is already open in Power BI Desktop, visuals on that page have already rendered and populated both the visual rendering cache and the VertiPaq engine cache. Recording a static visual without changing its query context measures warm-cache retrieval rather than cold query execution.


2. **Why `Change the filter on the visual` (`B`) Forces a Cold Query Execution:**
* Modifying a filter or slicer applied to the visual changes the `FILTER` / `KEEPFILTERS` predicates inside the generated DAX query. Because the new DAX query text has not been evaluated yet in the current session, Power BI bypasses the cached result set and executes a fresh Storage Engine / Formula Engine evaluation.







---

### 4. Distractor Analysis (Why Others Are Wrong)

* **A. Add a blank page to the report:** By itself, merely adding a blank page in the open session does not clear the existing visual cache for visuals that have already loaded (Microsoft's full blank-page workaround requires adding a blank page, saving, **closing, and reopening** Power BI Desktop on that blank page).
* **C. Refresh the data model:** Reloads source data into the semantic model (which triggers heavy data-import I/O and automatically refreshes all open visuals outside your controlled Performance Analyzer measurement window) rather than acting as the standard Performance Analyzer cache-bypass step.
* **D. Reopen the Performance Analyzer pane:** Closing and reopening the Performance Analyzer UI pane only resets the pane's display—it does not clear Power BI Desktop's underlying visual cache or VertiPaq query cache.

---

### 5. Exam Keyword / Trap Alert

* **Trigger Phrases:** *"use Power BI Desktop Performance analyzer to determine how long it takes to load a visual"* + *"eliminate any impact of the visual cache"* + *"What should you do first?"*.


* **Cache-Bypass Rule on DP-600:**
* If a question mentions **saving, closing, and reopening on a blank page**, follow the blank-page cold-start workflow.
* When the options are single in-session actions without reopening the file (`Add a blank page` vs. `Change the filter on the visual`), select **B: Change the filter on the visual**.