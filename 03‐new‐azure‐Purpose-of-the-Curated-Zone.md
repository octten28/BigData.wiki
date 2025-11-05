<html><head></head><body><p><strong>In the <em>curated</em> folder, best practice is to store clean, enriched, and business-ready data in optimized formats like Parquet or Delta Lake, organized by domain and designed for consumption by analytics, reporting, or machine learning.</strong></p>
<p>This is the final layer in a well-structured Azure Data Lake architecture, often referred to as the <em>gold zone</em>. Here's how to treat it:</p>
<hr>
<h3>🏆 Purpose of the Curated Zone</h3>
<p>The curated folder is where <strong>trusted, high-quality data</strong> lives. It’s the result of transformations, validations, and enrichment from upstream layers (raw → staging → curated). This data is:</p>
<ul>
<li>Ready for <strong>BI tools</strong>, <strong>dashboards</strong>, and <strong>data science workflows</strong></li>
<li>Often <strong>joined, aggregated</strong>, and <strong>denormalized</strong></li>
<li>Governed by <strong>business logic</strong> and <strong>domain models</strong></li>
</ul>
<hr>
<h3>✅ Best Practices for Curated Data</h3>
<h4>📁 Structure and Organization</h4>
<ul>
<li><strong>Domain-driven folders</strong>:
<pre><code>/curated/
  └── sales/
  └── finance/
  └── customer/
</code></pre></li>
<li><strong>Partition by business-relevant keys</strong> (e.g., <code>region</code>, <code>year</code>, <code>product_id</code>) to optimize query performance.</li>
</ul>
<h4>📦 Format and Optimization</h4>
<ul>
<li><strong>Use Delta Lake or Parquet</strong> for ACID transactions, schema evolution, and efficient reads.</li>
<li><strong>Optimize for consumption</strong>:
<ul>
<li>Pre-aggregate where needed</li>
<li>Flatten nested structures</li>
<li>Normalize or denormalize based on use case</li>
</ul></li>
</ul>
<h4>🔐 Governance and Access</h4>
<ul>
<li><strong>Apply fine-grained access control</strong> using Azure RBAC or Unity Catalog.</li>
<li><strong>Tag with metadata</strong>: Include lineage, sensitivity, and business definitions.</li>
<li><strong>Enable auditing</strong>: Track who accessed what, when, and how.</li>
</ul>
<h4>🔄 Lifecycle and Versioning</h4>
<ul>
<li><strong>Version curated datasets</strong> to support rollback and reproducibility.</li>
<li><strong>Retain historical snapshots</strong> if needed for compliance or trend analysis  <a href="https://learn.microsoft.com/en-us/answers/questions/763036/do-you-keep-historical-data-in-the-curated-zone-of">Microsoft Learn</a>.</li>
</ul>
<h4>📊 Consumption-Ready Enhancements</h4>
<ul>
<li><strong>Add surrogate keys</strong>, <strong>business-friendly column names</strong>, and <strong>lookup tables</strong>.</li>
<li><strong>Document transformations</strong>: Include README or metadata files explaining logic and lineage.</li>
</ul>
<hr>
<h3>🔁 Comparison Across Zones</h3>

Layer | Purpose | Format | Access | Transformation Level
-- | -- | -- | -- | --
Raw | Immutable source capture | CSV, JSON | Restricted | None
Staging | Validated, lightly transformed | Parquet | Controlled | Light
Curated | Business-ready, enriched | Parquet, Delta | Broad access | Full


<p>Sources: <a href="https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/scenarios/cloud-scale-analytics/best-practices/data-lake-zones">Microsoft Learn – Data Lake Zones</a>  <a href="https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/scenarios/cloud-scale-analytics/best-practices/data-lake-zones">Microsoft Learn</a>, <a href="https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-best-practices">Azure Data Lake Storage Best Practices</a>  <a href="https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-best-practices">Microsoft Learn</a></p>
<hr>
<p>Would you like help scaffolding a curated folder structure with domain-based partitioning and metadata tagging? I can also help generate README templates or lineage guides for mentee onboarding.</p>
</body></html>**In the *curated* folder, best practice is to store clean, enriched, and business-ready data in optimized formats like Parquet or Delta Lake, organized by domain and designed for consumption by analytics, reporting, or machine learning.**

This is the final layer in a well-structured Azure Data Lake architecture, often referred to as the *gold zone*. Here's how to treat it:

---

### 🏆 Purpose of the Curated Zone

The curated folder is where **trusted, high-quality data** lives. It’s the result of transformations, validations, and enrichment from upstream layers (raw → staging → curated). This data is:

- Ready for **BI tools**, **dashboards**, and **data science workflows**
- Often **joined, aggregated**, and **denormalized**
- Governed by **business logic** and **domain models**

---

### ✅ Best Practices for Curated Data

#### 📁 Structure and Organization

- **Domain-driven folders**:
  ```
  /curated/
    └── sales/
    └── finance/
    └── customer/
  ```
- **Partition by business-relevant keys** (e.g., `region`, `year`, `product_id`) to optimize query performance.

#### 📦 Format and Optimization

- **Use Delta Lake or Parquet** for ACID transactions, schema evolution, and efficient reads.
- **Optimize for consumption**:
  - Pre-aggregate where needed
  - Flatten nested structures
  - Normalize or denormalize based on use case

#### 🔐 Governance and Access

- **Apply fine-grained access control** using Azure RBAC or Unity Catalog.
- **Tag with metadata**: Include lineage, sensitivity, and business definitions.
- **Enable auditing**: Track who accessed what, when, and how.

#### 🔄 Lifecycle and Versioning

- **Version curated datasets** to support rollback and reproducibility.
- **Retain historical snapshots** if needed for compliance or trend analysis.

#### 📊 Consumption-Ready Enhancements

- **Add surrogate keys**, **business-friendly column names**, and **lookup tables**.
- **Document transformations**: Include README or metadata files explaining logic and lineage.

---

### 🔁 Comparison Across Zones

| Layer     | Purpose                          | Format         | Access        | Transformation Level |
|-----------|----------------------------------|----------------|---------------|-----------------------|
| Raw       | Immutable source capture         | CSV, JSON      | Restricted    | None                  |
| Staging   | Validated, lightly transformed   | Parquet        | Controlled    | Light                 |
| Curated   | Business-ready, enriched         | Parquet, Delta | Broad access  | Full                  |

Sources: [[Microsoft Learn](https://learn.microsoft.com/en-us/answers/questions/763036/do-you-keep-historical-data-in-the-curated-zone-of) – Data Lake Zones](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/scenarios/cloud-scale-analytics/best-practices/data-lake-zones), [Azure Data Lake Storage Best Practices](https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-best-practices)

---

Would you like help scaffolding a curated folder structure with domain-based partitioning and metadata tagging? I can also help generate README templates or lineage guides for mentee onboarding.