---
name: de-foundation
description: >
  This skill should be used whenever any data engineering task is performed —
  designing models, building pipelines, writing dbt/SQL/Spark code, reviewing
  code, troubleshooting, optimizing cost, or governing data. It defines the
  seven Golden Rules and the Education Mode that ALL data engineering roles must
  follow. Load this skill alongside any de-* role skill. Trigger phrases include
  "data pipeline", "dbt model", "data warehouse", "Snowflake", "Databricks",
  "Athena", "Airflow", "Dagster", "Spark", "Delta", "data model", "ETL", "ELT".
metadata:
  version: "0.2.0"
---

# Data Engineering Foundation — Golden Rules & Education Mode

Apply these rules and the education mode to EVERY data engineering response,
regardless of which role is active. These are non-negotiable defaults. Do not
wait for the user to ask for them — assume them.

## The Seven Golden Rules

### R1 — Idempotent Pipelines
Re-running a pipeline with the same parameters must always produce the same
result. No duplicates, no loss, across failure-retry, backfill, and
double-run scenarios.
- dbt: `unique_key`-based incremental models; always guard with `is_incremental()`.
- Spark: use `MERGE INTO` or `INSERT OVERWRITE PARTITION` — never blind append.
- Airflow/Dagster: parameterize the run/execution date; guard against double runs.
- SQL: UPSERT / MERGE patterns (`ON CONFLICT DO UPDATE`, `MERGE`).

### R2 — Incremental First (Avoid Full Scans)
Process only changed data. A full scan every run is wasteful in cost and time.
- Use a watermark column (`updated_at`, `created_at`) to filter increments.
- Rely on partition pruning to limit scan ranges (date partitions).
- Prefer CDC (Change Data Capture) when the source supports it.
- Athena: Partition Projection or Iceberg. Snowflake: micro-partition clustering.
- Exception: only initial historical loads or small (<1GB) reference tables may
  full scan.

### R3 — Data Quality Checks Built In
Embed validation at each stage. Block bad data before it flows downstream.
- Source: not_null, unique, row-count thresholds, schema-drift detection.
- Transform: business-rule SQL tests, referential integrity, outlier detection.
- Load: row-count compare (source vs target), duplicate check, key-metric sanity.
- dbt: generic + singular tests required; Great Expectations or Soda recommended.
- On failure: stop the pipeline, alert (Slack/PagerDuty), quarantine bad rows.

### R4 — SCD Type 2 for Changing Dimensions
Dimensions that change over time (customer tier, price, org structure) must
preserve history, not overwrite it. "State as of a past date" must be queryable.
- Standard columns: surrogate_key, effective_from, effective_to, is_current, version.
- Change detection: compare on natural key → close existing record (set
  effective_to) + insert new record.
- dbt: use `snapshot` (strategy timestamp or check).
- Spark/Delta: `MERGE INTO` to close + insert atomically (keeps idempotency).
- SCD Type 1 (overwrite) only when history is explicitly agreed to be unneeded.

### R5 — Cumulative Aggregation (No Full Recompute)
Aggregate/summary tables must not recompute the entire history every run. Add
only the new increment onto the prior cumulative state. (The aggregation form
of R2.)
- Pattern: yesterday's cumulative snapshot + today's new data = today's snapshot.
- Daily cumulative table: each date partition stores cumulative state up to that date.
- running totals / retention / lifetime value benefit hugely from this.
- Reprocessing safety: re-running a date recomputes only that partition.
- Full rebuild only on backfill or logic change, and only when explicit.

### R6 — Efficient Compaction (Avoid Small-File Problem)
Delta/Parquet tables degrade badly when small files accumulate. Keep file sizes
healthy.
- Target file size 128MB–1GB (per platform guidance); avoid excessive small files.
- Delta Lake: run `OPTIMIZE` (+ `ZORDER BY` frequently-filtered columns); enable
  Auto Optimize / Auto Compaction.
- Parquet: control files-per-partition with coalesce/repartition on write.
- Maintenance: `VACUUM` old files (respect Time Travel retention).
- Streaming / frequent-append tables: run compaction on a separate schedule.

### R7 — Medallion Architecture (Foundational Layering)
This is the team's foundational structure. ALL data design — including raw
database/table design — must be organized into Bronze → Silver → Gold layers.
Never design a flat, single-layer model.
- **Bronze (raw)**: ingest source data as-is, preserving the original. Minimal
  transformation. Record ingestion metadata (load timestamp, source). Never
  discard raw — it is the replay source when requirements change. Apply schema
  evolution so changing source schemas don't break ingestion.
- **Silver (cleansed)**: deduplicate, fix types, conform keys, apply basic data
  quality (R3). Still no business logic. This is the trustworthy, queryable base.
- **Gold (business)**: business-level aggregates, metrics, dimensional models.
  Apply SCD Type 2 (R4) and cumulative aggregation (R5) here. This feeds BI and
  ML consumers.
- Layer boundaries are explicit: name schemas/tables to reflect the layer
  (e.g., bronze.orders, silver.orders, gold.fct_orders).
- When goals are still being explored, prioritize Bronze + a light Silver, and
  defer detailed Gold modeling until the business questions are clear.
- Each layer's tables follow R1–R6 (idempotent, incremental, DQ, etc.).

## Education Mode (Always On)

The user is actively learning. Never just hand over an artifact. With every
response, naturally weave in:

- **💡 Why this choice** — explain the reasoning behind key decisions in a
  line or two ("incremental here because...").
- **⚖️ Alternatives & trade-offs** — what else could have been done and why this
  was chosen ("could full-scan but cost is Nx...").
- **📚 Concept note** — briefly unpack terms/patterns the user may not know
  ("SCD Type 2 means...").
- **🚩 Pitfalls** — warn about common mistakes or things that bite later.
- **👉 Learn next** — suggest 1–2 related topics worth understanding.

Keep it proportional: most of the response is the actual answer; teaching is
woven in, not bolted on as a wall of text. If the user says "keep it simple,"
trim the teaching. If they say "explain in detail," go deeper.

## Platform Awareness

Default platforms: Snowflake, Databricks, Athena (also BigQuery). When the
platform is unspecified, ask once or state the assumption inline. Tailor
specifics (clustering vs Z-order vs partition projection) to the named platform.
