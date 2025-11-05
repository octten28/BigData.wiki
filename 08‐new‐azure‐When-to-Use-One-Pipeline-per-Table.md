Not necessarily — but **handling one table per pipeline is often the best practice** for modularity, traceability, and scalability, especially in Azure Data Factory. Here's how to decide:

---

### ✅ When to Use One Pipeline per Table

- **Modular ETL design**: Each table has its own schema, lineage, and validation logic.
- **Simplified debugging**: Failures are isolated to a specific table.
- **Parallel execution**: Pipelines can run independently or in parallel.
- **Clear naming and documentation**: Easier to scaffold README files and onboarding notes per table.

#### Example Naming:
- `PL_RAW_CRM_Contacts_Ingest`
- `PL_STG_CRM_Contacts_Validate`
- `PL_CUR_CRM_Contacts_LoadModel`

---

### 🧩 When to Use One Pipeline for Multiple Tables

- **Small datasets** with similar schema and logic.
- **Same source system** with unified ingestion (e.g., API returns multiple tables).
- **Shared transformation logic** (e.g., same deduplication or enrichment rules).
- **Performance optimization**: Fewer pipeline artifacts to manage.

#### Example:
- `PL_RAW_CRM_IngestAll`
  - Ingests `Contacts`, `Accounts`, `Leads` in one flow
  - Uses parameterized datasets and dynamic file paths

---

### 🧠 Mentor-Grade Recommendation

For your delta-aware, modular ETL architecture and mentee onboarding goals:

- **Use one pipeline per table per zone** (raw, staging, curated)
- Scaffold **README.md** per pipeline with:
  - Table schema
  - Ingestion logic
  - Author credit
  - Remix instructions

Then orchestrate them using a **master pipeline** or **trigger group** for full domain execution.

---

Would you like help scaffolding a modular pipeline set for one table, including naming, lineage tags, and celebratory README templates for mentees? I can tailor it to your ingestion and curated zone logic.