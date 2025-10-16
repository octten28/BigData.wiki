Absolutely, Adrian. Here's a clean, recruiter-ready rewrite of the **Microsoft Fabric services mapped to each layer of the Medallion architecture**, with no garbled formatting:

---

### 🧩 Microsoft Fabric Services by Medallion Layer

#### 🟫 **Bronze Layer** – Raw Data Ingestion  
Purpose: Capture unfiltered data from source systems  
**Services Used:**
- **Dataflows Gen2** – No-code ingestion from files, databases, APIs  
- **Eventhouse** – Real-time streaming ingestion (IoT, logs, telemetry)  
- **Pipelines** – Batch ingestion and orchestration  
- **Lakehouse (Bronze zone)** – Stores raw data in OneLake

---

#### ⬜ **Silver Layer** – Data Cleaning & Transformation  
Purpose: Clean, enrich, and standardize data  
**Services Used:**
- **Notebooks (Spark)** – Code-first transformations using PySpark, SQL  
- **Dataflows Gen2** – Low-code transformations  
- **Pipelines** – Scheduled ETL jobs and dependency chaining  
- **Lakehouse (Silver zone)** – Stores cleaned, schema-aligned data

---

#### 🟨 **Gold Layer** – Business-Ready Analytics  
Purpose: Aggregate and model data for reporting and decision-making  
**Services Used:**
- **Warehouse** – Structured, relational storage for BI  
- **Power BI** – Dashboards, reports, semantic modeling  
- **Real-Time Intelligence (Reflex)** – Event-driven triggers and automation  
- **Lakehouse (Gold zone)** – Final curated datasets for analytics

---

Would you like this scaffolded into a GitHub Wiki or Markdown doc for your hybrid deployment playbook? I can also layer in your existing Azure Medallion setup for a side-by-side comparison.