Here’s a sample Azure Data Factory (ADF) pipeline template for a full ingestion scenario, designed to support a modular Medallion architecture (Bronze → Silver → Gold). This template assumes batch ingestion from a REST API or flat file source into Azure Data Lake Storage Gen2, with transformation via Mapping Data Flows and metadata-driven orchestration.

---

### 🧱 Pipeline Overview: `FullIngestion_MedallionPipeline`

#### 📥 1. Ingest Raw Data (Bronze Layer)
- **Activity**: Copy Data
- **Source**: REST API / Blob Storage / SFTP
- **Sink**: ADLS Gen2 → `/bronze/{entity}/{yyyy}/{MM}/{dd}/`
- **Dataset Parameters**: `entityName`, `sourcePath`, `sinkPath`

#### 🔄 2. Data Validation & Logging
- **Activity**: Azure Function / Stored Procedure
- **Purpose**: Validate schema, log metadata (row count, file size, timestamp)
- **Output**: Audit log in Azure SQL or Log Analytics

#### 🧪 3. Transform to Curated (Silver Layer)
- **Activity**: Mapping Data Flow
- **Source**: ADLS Gen2 → `/bronze/...`
- **Sink**: ADLS Gen2 → `/silver/{entity}/{yyyy}/{MM}/{dd}/`
- **Logic**: Clean nulls, standardize schema, deduplicate

#### 🧠 4. Enrich & Aggregate (Gold Layer)
- **Activity**: Mapping Data Flow or Synapse Notebook
- **Source**: `/silver/...`
- **Sink**: `/gold/{entity}/latest/`
- **Logic**: Join with reference data, compute KPIs, flatten nested structures

#### 📅 5. Metadata-Driven Loop (Optional)
- **Activity**: ForEach
- **Items**: List of entities from config table or JSON
- **Inner Activities**: Copy → Validate → Transform → Enrich

#### 🧩 6. Orchestration & Alerts
- **Trigger**: Scheduled (e.g., daily at 2 AM PST)
- **Failure Handling**: Email via Logic App or Webhook
- **Monitoring**: Pipeline logs to Log Analytics or Azure Monitor

---

### 🗂️ Suggested Folder Structure in ADLS Gen2

```
/bronze/
  /sales/2025/10/16/
/silver/
  /sales/2025/10/16/
/gold/
  /sales/latest/
```

---

Would you like this scaffolded into a downloadable ARM template or a modular GitHub Wiki format for reuse across tenants? I can also tailor it for Microsoft Fabric Data Pipelines if you're transitioning from ADF.