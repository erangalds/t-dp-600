# AI Assistants in Microsoft Fabric, Databricks and Snowflake

Each of the three major data platforms brands its native AI assistant ecosystem differently—and both Snowflake and Databricks have evolved their naming toward unified agentic suites:

* **Microsoft Fabric:** **Copilot in Microsoft Fabric** (branded per workload, such as *Copilot for Data Engineering and Data Science*, *Copilot for Data Warehouse*, *Copilot for Data Factory*, *Copilot for Real-Time Intelligence*, and *Copilot for Power BI*, alongside **Fabric Data Agents** for custom conversational Q&A).
* **Databricks:** **Databricks Assistant**—now organized under the **Databricks AI assistive features** umbrella as **Genie Code** (for developers/analysts in notebooks, SQL editors, and workflows) and **AI/BI Genie** / **Genie One** (for natural-language business intelligence and self-service data exploration).
* **Snowflake:** **Snowflake Cortex Code** (nicknamed **CoCo** in Snowsight, available in both Snowsight Workspaces and the Cortex Code CLI), which replaces the legacy **Snowflake Copilot** for SQL/Python authoring and administration, paired with **Cortex Analyst** and **Cortex Agents** for business-user natural-language data Q&A.

---

### 1. Side-by-Side Capability Comparison

The capabilities below reflect standard platform behavior, though exact availability can vary by cloud region, licensing tier, and administrator tenant settings:

| Dimension | Microsoft Fabric (**Copilot & Fabric Data Agents**) | Databricks (**Genie Code / Assistant & AI/BI Genie**) | Snowflake (**Cortex Code / CoCo & Cortex Analyst**) |
| --- | --- | --- | --- |
| **Developer & Engineer Assistant Name** | **Copilot in Fabric** (Notebooks, Warehouse, Data Factory, KQL, Power BI) | **Genie Code** (formerly Databricks Assistant) | **Cortex Code (CoCo)** (replacing legacy Snowflake Copilot) |
| **Business User / BI Q&A Name** | **Copilot in Power BI** & **Fabric Data Agents** | **AI/BI Genie** (**Genie Agents** & **Genie One**) | **Cortex Analyst** & **Cortex Agents** (via Snowflake Intelligence / Streamlit) |
| **Supported Languages & Surfaces** | PySpark, Spark SQL, T-SQL, KQL, DAX, Power Query M, Data Factory pipelines, and Power BI report pages | Python, PySpark, SQL, R, Scala across Notebooks, SQL Editor, File Editor, and Lakeflow Jobs | SQL, Python, Snowpark, dbt projects, and Streamlit apps across Snowsight Workspaces and **Cortex Code CLI** |
| **Code Debugging & Transformation** | Inline cell generation, `/fix` diagnostics, code explanation, and diff-review auto-apply in notebooks | Inline autocomplete, `/fix` error diagnosis, language translation (e.g., pandas to PySpark), and query explanation | Side-by-side diff comparison view in Snowsight, query plan/performance optimization, and local Git/CLI editing |
| **Semantic & Metadata Context Engine** | OneLake catalog metadata, Power BI semantic models (measures, relationships, synonyms), and verified answers | **Unity Catalog** schemas, lineage, tags, AI-generated comments, and **Genie Ontology** | **Snowflake Semantic Views**, table/column metadata, query history, and account RBAC context |
| **Governance & Security Model** | Inherits Microsoft Entra ID identity, workspace roles, OneLake security, and SQL endpoint RLS/CLS; gated by Fabric capacity (F2+/P1+) and tenant security groups | Enforces **Unity Catalog** fine-grained permissions, row filters, and column masks at query time | Enforces Snowflake **RBAC**, per-model application roles (`CORTEX_USER`, `CORTEX_AGENT_USER`), network policies, and daily credit limits |
| **Extensibility & Agentic Workflows** | Custom **Fabric Data Agents** (publishable to Microsoft Copilot Studio / Foundry agents) | Compound AI agent systems, MCP/external source connectors (Google Drive, SharePoint), and Lakeflow trigger recommendations | **Custom Agent Skills** (`/skills`), `AGENTS.md` project instructions, and **Model Context Protocol (MCP)** integrations (GitHub, Jira, Slack) |
| **Underlying LLM Providers** | Azure OpenAI Service (hosted in Microsoft-managed boundaries) | Partner-powered (Azure OpenAI, OpenAI, Anthropic) or Databricks-hosted models | Snowflake-hosted and partner base models (e.g., Anthropic Claude, Mistral, Meta Llama, OpenAI) selectable via RBAC |

---

### 2. Key Architectural Differentiators

* **Microsoft Fabric — End-to-End BI & Low-Code Breadth:**
* Fabric's biggest differentiator is that Copilot spans **both data engineering and the BI presentation layer**. Beyond writing PySpark and T-SQL, it generates Power Query M transformations in Dataflow Gen2, writes DAX measures and summarizes semantic models in DAX Query View, and builds multi-page Power BI report visuals automatically.
* Licensing is capacity-based: Copilot consumption draws directly against your paid Fabric capacity (F2 or higher) rather than per-user seat licenses.


* **Databricks — Deep Unity Catalog & Lakehouse Engineering Intelligence:**
* Databricks separates its persona experiences cleanly into **Genie Code** (for engineers/analysts writing Spark/SQL) and **Genie One / AI/BI Genie** (for business stakeholders asking questions in plain English).
* Its standout strength is **Genie Ontology** and **Unity Catalog** integration: it combines explicit semantic definitions with usage patterns, lineage, and AI-generated table/column documentation so natural-language SQL generation remains accurate even across complex, multi-domain lakehouses.


* **Snowflake — Agentic Developer CLI & Semantic Views:**
* Snowflake's transition from the older **Snowflake Copilot** to **Cortex Code (CoCo)** focuses heavily on agentic engineering. Unlike Fabric or Databricks, Snowflake offers a dedicated **Cortex Code CLI** alongside Snowsight, allowing data engineers to use custom slash-command **Skills**, repository-level `AGENTS.md` instructions, and **MCP servers** to work across local dbt projects, Git repos, and Snowflake objects simultaneously.
* On the business side, **Cortex Analyst** relies on curated **Snowflake Semantic Views** to translate natural language into deterministic SQL with strict RBAC governance.
