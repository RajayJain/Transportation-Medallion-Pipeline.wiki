%md
# Architecture

```mermaid
flowchart LR
    A[Raw CSVs in UC Volume] --> B[Bronze raw ingestion]
    B --> C[Silver clean and validate Auto CDC]
    C --> D[Gold fact_trips and per-city views]
    D --> E[BI dashboard]
    J[Lakeflow Job continuous] --> P[Spark Declarative Pipeline]
    P --> B
```

## The medallion pattern

| Layer | Purpose | Technology |
| --- | --- | --- |
| 🥉 Bronze | Immutable raw landing of source CSVs | Auto Loader (streaming) + batch CSV reads from UC Volumes |
| 🥈 Silver | Cleaned, validated, deduplicated business entities | PySpark + data-quality expectations + Auto CDC (SCD Type 1) |
| 🥇 Gold | Business-ready fact and dimension views | SQL views joined across trips, city, and calendar |

## Key design decisions

* **Volumes over external paths** — raw files land in Unity Catalog Volumes (`/Volumes/transportation/goodcabs/data_store/...`), keeping everything governed inside UC.
* **Change Data Feed + auto-optimization** are enabled on the bronze trips table so downstream merges and maintenance stay efficient.
* **One Spark Declarative Pipeline** owns bronze → gold, with libraries loaded from the layer folders.
* **A continuous Lakeflow Job** triggers the pipeline; email alerts fire on failure.

See [[Bronze Layer]], [[Silver Layer]], and [[Gold Layer]] for details.