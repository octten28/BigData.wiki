Great question, Adrian — and the answer depends on your goals for **modularity, maintainability, and observability**. Here's a breakdown of the pros and cons of using **one pipeline vs separate pipelines** for raw, staging, and curated layers in Azure Data Factory:

---

### 🧩 Option 1: **One Unified Pipeline**

#### ✅ Pros
- **Simplified orchestration**: One trigger handles the full flow from ingestion to curation.
- **Easier to visualize end-to-end lineage** in monitoring dashboards.
- **Fewer artifacts to manage** in ADF.

#### ❌ Cons
- **Harder to debug**: Failures in one layer (e.g., staging validation) can block the entire pipeline.
- **Less modular**: Difficult to reuse logic across sources or domains.
- **Limited parallelism**: All steps are tightly coupled, reducing flexibility.

---

### 🧱 Option 2: **Separate Pipelines per Layer**

#### ✅ Pros
- **Modular and reusable**: Each pipeline handles a specific responsibility (e.g., `PL_RAW_CRM_Ingest`, `PL_STG_CRM_Validate`, `PL_CUR_CRM_LoadModel`).
- **Easier to test and debug**: Failures are isolated to specific layers.
- **Supports parallel development**: Multiple teams can work on different layers.
- **Better observability**: Each pipeline has its own metrics, logs, and triggers.

#### ❌ Cons
- **More orchestration needed**: Requires triggers or master pipelines to coordinate execution.
- **More artifacts to manage**: Slightly higher overhead in naming and documentation.

---

### 🧠 Mentor-Grade Recommendation

For your modular, delta-aware ETL architecture and mentee onboarding goals, **use separate pipelines per layer**:

- `PL_RAW_<Source>_Ingest`
- `PL_STG_<Source>_ValidateTransform`
- `PL_CUR_<Domain>_LoadModel`

Then orchestrate them using a **master pipeline** or **event-based triggers**. This gives you:

- **Clear lineage**
- **Modular troubleshooting**
- **Scalable onboarding templates**
- **Celebratory README scaffolding** per layer

---

Would you like help scaffolding a modular ADF pipeline set with naming conventions, lineage tags, and README templates for mentees? I can tailor it to your delta-aware ingestion and curated zone logic.