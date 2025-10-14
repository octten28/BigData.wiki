### SQL optimization — concise framework

A compact, practical framework you can apply immediately to find and fix the slow queries that matter.

---

### Indexes and access patterns
- **Choose the right index type**: clustered index for range/ordering on large scans; nonclustered for selective lookups; composite indexes for combined predicates.  
- **Match indexes to predicates and joins**: ensure leading column of an index is used by WHERE, JOIN, ORDER BY, or GROUP BY.  
- **Avoid index bloat**: remove unused indexes and avoid too many wide indexes; each index costs writes and storage.  
- **Covering indexes**: include columns in the index (INCLUDE / covering) to satisfy queries without a lookup.  
- **Statistics**: keep statistics current so the optimizer picks the right plan.

---

### Query refactoring and plan guidance
- **Look at the execution plan first**: find scans, expensive sorts, hash joins, and high-cost operators.  
- **Reduce row counts early**: filter in subqueries or CTEs before joins; push selective predicates down.  
- **Prefer seeks over scans**: rewrite predicates to use indexed columns and avoid functions on indexed columns.  
- **Eliminate unnecessary columns**: SELECT only needed columns to reduce I/O.  
- **Replace ORs with UNION ALL or indexed OR-friendly constructs** when OR prevents index use.  
- **Avoid SELECT DISTINCT as a performance bandage**; deduplicate in earlier stages if possible.  
- **Smart joins**: join on indexed keys; prefer INNER JOIN when appropriate; ensure join order gives selective filters early.  
- **Window functions vs GROUP BY**: choose the one that matches the intended aggregation; sometimes window + filter is cheaper than grouped subquery.

Example rewrites
```sql
-- Bad: function prevents index use
WHERE LOWER(email) = 'a@b.com'

-- Better: normalize case on write, or use a case-insensitive collation
WHERE email = 'a@b.com'
```

---

### Schema, storage, and data layout
- **Normalization vs denormalization**: normalize for write-heavy correctness; denormalize read-heavy hot paths where join cost dominates.  
- **Partitioning**: use table partitioning for very large tables to limit scans to relevant partitions by date or key.  
- **Compression**: apply page/column compression on large, mostly-read tables to reduce I/O.  
- **Appropriate data types**: use the smallest reasonable type to reduce row size and increase rows-per-page.  
- **Clustered key selection**: choose a monotonic key for clustered indexes to avoid page splits; avoid GUID clustering unless using sequential GUIDs.

---

### Caching, concurrency, and operational tuning
- **Result caching**: use materialized views, persisted computed columns, or cached result sets for expensive aggregations.  
- **Connection and pool sizing**: tune connection pools to avoid queueing and excessive context switching.  
- **Batch writes and transactions**: use batched inserts/updates and keep transactions short to reduce locking.  
- **Locking and isolation**: choose isolation levels that balance consistency and concurrency; consider read-committed snapshot or row-versioning to reduce blocking.  
- **Avoid hotspotting**: distribute writes to avoid contention on single pages or indexes.

---

### Monitoring, measurement, and checklist
- **Measure before and after**: record query runtimes, CPU, IO, and logical reads before changes and validate improvements after.  
- **Use the right tools**: profiler/extended events, execution plans, explain/analyze, and database-specific DMVs to find top consumers.  
- **Automate alerts for regressions**: detect sudden increases in duration or resource use for critical queries.  
- **Checklist for optimizing a slow query**:
  1. Capture full query text and execution plan.  
  2. Confirm that statistics are current.  
  3. Check existing indexes and missing-index suggestions.  
  4. Estimate cardinality and row counts for plan operators.  
  5. Apply minimal changes: predicate rewrite, index tweak, or covering index.  
  6. Test on representative data, measure, and rollback if no gain.  
  7. Consider architectural fixes: partitioning, caching, or denormalization.

---

If you give me one slow query and its execution plan, I will analyze it and propose 2–3 concrete changes with estimated impact and example DDL/DML.