%md
# 🚕 Transportation Medallion Pipeline — Wiki

End-to-end transportation analytics on **Databricks**: GoodCabs intercity cab data flows through a **Bronze → Silver → Gold** medallion architecture built on **Spark Declarative Pipelines**, orchestrated by a continuous **Lakeflow Job**, and visualized in an **AI/BI dashboard**.

## Pages

* [[Architecture]] — data flow and medallion design
* [[Bronze Layer]] — raw ingestion from UC Volumes
* [[Silver Layer]] — cleaning, validation, Auto CDC
* [[Gold Layer]] — fact table + per-city views
* [[Dashboard]] — AI/BI dashboard and snapshots
* [[Orchestration]] — pipeline and Lakeflow Job settings
* [[Setup and Reproduction]] — run it in your own workspace
* [[CI]] — linting pipeline

## Repository layout

| Folder | Contents |
| --- | --- |
| `bronze/` | Raw ingestion — Auto Loader (streaming) + batch CSV |
| `silver/` | Cleaning, data-quality expectations, Auto CDC (SCD Type 1) |
| `gold/` | `fact_trips` view + 10 per-city views |
| `dashboard/` | AI/BI dashboard definition + PNG/PDF snapshots |
| `pipeline/` | Spark Declarative Pipeline settings (JSON) |
| `job/` | Lakeflow Job definition (JSON) |
| `setup/` | Catalog & schema bootstrap notebook |
| `.github/workflows/` | CI linting (sqlfluff + ruff) |

## Tech stack

Databricks · Unity Catalog · Spark Declarative Pipelines · Auto Loader · Auto CDC · Delta Lake · PySpark · SQL · Lakeflow Jobs · AI/BI Dashboards