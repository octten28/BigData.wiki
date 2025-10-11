**In Azure Medallion Architecture, each layer—Bronze, Silver, and Gold—applies progressively refined transformations to improve data quality, usability, and performance.**

Here’s a breakdown of the *common transformations per layer* in the Azure Medallion Architecture, especially when implemented with Azure Databricks or Synapse:

---

### 🥉 Bronze Layer: Raw Ingestion
**Purpose:** Capture raw, unfiltered data from various sources.

**Common Transformations:**
- *Schema inference or enforcement* (basic structure validation)
- *Data format standardization* (e.g., converting CSV to Parquet)
- *Partitioning* by ingestion time or source
- *Minimal cleansing* (e.g., removing corrupt records)
- *Metadata tagging* for lineage and audit
- *Append-only ingestion* to preserve raw history

**Tools:** Azure Data Factory, Azure Event Hubs, Azure Synapse Pipelines, Databricks Autoloader

---

### 🥈 Silver Layer: Cleansed and Validated
**Purpose:** Refine and standardize data for downstream analytics.

**Common Transformations:**
- *Deduplication* and *null handling*
- *Data type casting* and *normalization*
- *Join and enrich* with reference datasets
- *Filtering* based on business rules
- *Surrogate key generation* for dimensional modeling
- *Incremental load logic* (e.g., watermarking)
- *Audit logging* and *error handling*

**Tools:** Azure Databricks notebooks, Delta Lake, Synapse SQL, Azure Functions

---

### 🥇 Gold Layer: Business-Ready Analytics
**Purpose:** Deliver curated, high-quality datasets for reporting, ML, and BI.

**Common Transformations:**
- *Aggregation* and *grouping* (e.g., monthly sales by region)
- *Dimensional modeling* (star/snowflake schemas)
- *Business logic application* (e.g., KPI calculations)
- *Data masking* or *row-level security*
- *Flattening nested structures* for BI tools
- *Materialized views* or *precomputed metrics*
- *Export to Power BI, ML models, or external systems*

**Tools:** Azure Analysis Services, Power BI, Azure Machine Learning, Synapse SQL Pools

---

### 🔁 Cross-Layer Practices
- **Audit Logging:** Track transformations and lineage across layers.
- **Versioning:** Maintain historical snapshots for reproducibility.
- **CI/CD Pipelines:** Automate deployment and testing of transformations.

Sources: [[Microsoft Learn](https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion)](https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion), [[ProjectPro Guide](https://www.projectpro.io/article/azure-medallion-architecture/1159)](https://www.projectpro.io/article/azure-medallion-architecture/1159), [[ERStudio Blog](https://erstudio.com/blog/understanding-the-three-layers-of-medallion-architecture/)](https://[erstudio.com](https://erstudio.com/blog/understanding-the-three-layers-of-medallion-architecture/)/blog/understanding-the-three-layers-of-medallion-architecture/)

---

Would you like a modular Terraform scaffold or CI/CD pipeline template that aligns with this architecture? I can also help you structure audit folders or documentation for recruiter visibility.