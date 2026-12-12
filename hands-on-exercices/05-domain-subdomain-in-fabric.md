In Microsoft Fabric, **Domains** and **Subdomains** are logical governance boundaries used to group workspaces by business area, department, or region so you can organize data discovery in OneLake catalog and delegate administrative settings without making everyone a tenant-wide Fabric Admin.

*(Note: Fabric domains are purely a logical metadata and governance layer—moving a workspace into a domain does not move its physical OneLake storage region, capacity, or workspace access permissions.)*

---

### 1. Hierarchy & Architecture Diagram

```text
+-----------------------------------------------------------------------------+
|                           MICROSOFT FABRIC TENANT                           |
|                  (Managed by Tenant-Wide Fabric Admins)                     |
+-----------------------------------------------------------------------------+
         |                                                 |
         v                                                 v
+-----------------------------------+     +-----------------------------------+
|        DOMAIN: Finance            |     |     DOMAIN: Sales & Marketing     |
|    (Domain Admin: Finance Lead)   |     |    (Domain Admin: Sales Ops)      |
+-----------------------------------+     +-----------------------------------+
    |                           |                     |
    v                           v                     v
+-----------------------+ +-----------------+ +-------------------------------+
| SUBDOMAIN:            | | SUBDOMAIN:      | | SUBDOMAIN:                    |
| Financial Planning    | | Accounting &    | | Retail Analytics              |
| (FP&A)                | | Tax             | |                               |
+-----------------------+ +-----------------+ +-------------------------------+
    |                           |                     |
    +--> [WS: Budget 2027]      +--> [WS: GL Core]    +--> [WS: POS Lakehouse]
    +--> [WS: Forecast Prod]    +--> [WS: Tax Audit]  +--> [WS: Campaign BI]

```

* **Domain (Top-Level):** Represents a major organizational pillar or line of business (e.g., *Finance*, *Human Resources*, *Supply Chain*, *Retail Banking*). Created only by a **Fabric Admin**.
* **Subdomain (Second-Level):** Subdivides a parent domain into finer functional teams, regions, or product lines (e.g., *Accounting*, *Payroll*, *APAC Region*). Created by a **Fabric Admin** or that parent domain's **Domain Admin**.
* **Workspaces:** Each Fabric workspace can be assigned to **at most one** domain or subdomain at a time. (Subdomains cannot be nested a third level deep—Fabric supports a strict two-level hierarchy: `Domain -> Subdomain -> Workspace`.)

---

### 2. Why Use Domains & Subdomains? (Core Capabilities)

| Capability | What It Does in Practice |
| --- | --- |
| **1. Data Mesh Enablement** | Lets business units own their own analytical data products (Lakehouses, Warehouses, Semantic Models) with clear domain ownership instead of bottlenecking everything inside a single central IT team. |
| **2. OneLake Catalog Filtering** | End users browsing the **OneLake catalog** can filter datasets, lakehouses, and reports by a specific **Domain** or **Subdomain** (e.g., *"Show me only certified Finance -> Accounting data"*). |
| **3. Delegated Tenant Settings** | Fabric Admins can delegate specific tenant settings (such as *Certifying items*, *External data sharing*, or *Copilot* toggles) down to the **Domain level**, allowing each Domain Admin to enforce rules tailored to their unit's risk profile. |
| **4. Visual Branding & Default Sensitivity** | Each domain can display custom branding (a cover image/theme color) in the OneLake catalog and inherit default Microsoft Purview sensitivity labels (e.g., *HR* domain items defaulting to `Confidential`). |

---

### 3. Real-World Example Scenarios

#### Scenario A: Enterprise Data Mesh by Business Function (Most Common)

A large retail enterprise has 150+ workspaces and struggles with report sprawl and unclear data ownership.

* **Structure:**
* **Domain:** `Supply Chain`
* **Subdomain 1:** `Procurement & Vendors` $\rightarrow$ Workspaces: `Vendor_Scorecard_Prod`, `PO_Ingestion_Dev`
* **Subdomain 2:** `Warehouse & Logistics` $\rightarrow$ Workspaces: `Inventory_DW`, `Fleet_Telemetry_RTI`


* **Domain:** `Human Resources`
* **Subdomain 1:** `Talent Acquisition` $\rightarrow$ Workspaces: `Recruitment_Analytics`
* **Subdomain 2:** `Compensation & Payroll` $\rightarrow$ Workspaces: `Payroll_Restricted_Prod`




* **Why Subdomains Help Here:** `Compensation & Payroll` needs strict sensitivity labeling and restricted certification rules managed by HR Operations, whereas `Talent Acquisition` shares hiring funnel metrics more broadly across managers—both still roll up under the `Human Resources` umbrella in the OneLake catalog.

#### Scenario B: Multi-Country / Regional Systems Integrator or Conglomerate

A regional enterprise operates across South Asia and Southeast Asia with country-specific regulatory requirements.

* **Structure:**
* **Domain:** `Commercial Banking`
* **Subdomain 1:** `Sri Lanka Operations` $\rightarrow$ Workspaces: `SL_CoreBanking_LH`, `SL_Regulatory_BI`
* **Subdomain 2:** `Singapore Operations` $\rightarrow$ Workspaces: `SG_Wealth_DW`, `SG_MAS_Reporting`
* **Subdomain 3:** `Maldives Operations` $\rightarrow$ Workspaces: `MV_Retail_Analytics`




* **Why Subdomains Help Here:** Regional analysts filter OneLake by their country subdomain to find local datasets immediately, while the group Head of Banking (Domain Admin) oversees all regional banking workspaces under one domain.

#### Scenario C: Regulated vs. Non-Regulated Workloads (Delegated Governance)

A healthcare or financial organization wants fast self-service BI for marketing teams, while locking down external sharing and certification for clinical/statutory reporting.

* **Structure:**
* **Domain:** `Clinical & Regulatory` (Delegated tenant setting: external sharing **disabled**; item certification restricted to approved stewards)
* **Subdomain:** `Statutory Submissions`


* **Domain:** `Customer Experience` (Delegated tenant setting: external sharing **enabled** for partner agencies)
* **Subdomain:** `Digital Campaigns`




* **Why Domains Help Here:** Instead of applying one rigid tenant-wide rule that either blocks marketing or exposes clinical data, Fabric Admins delegate those tenant settings to the Domain level.

---

### 4. Quick Governance Rules to Remember for DP-600

1. **Two levels max:** `Domain` $\rightarrow$ `Subdomain` (you cannot create a sub-subdomain).
2. **One-to-many assignment:** One workspace belongs to **one** domain/subdomain; one domain/subdomain can hold **many** workspaces.
3. **No automatic data access:** Being assigned as a **Domain Admin** or **Domain Contributor** lets you organize workspaces and manage domain metadata/settings—it does **not** automatically grant you Viewer/Member/Admin access to read data inside those workspaces.