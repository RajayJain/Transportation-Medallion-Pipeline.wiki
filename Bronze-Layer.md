# 🥉 Bronze Layer

Raw, immutable ingestion of the source CSVs from Unity Catalog Volumes.

## `bronze/bronze_trips.py`

* **Auto Loader** (`cloudFiles`) streaming ingestion from `/Volumes/transportation/goodcabs/data_store/trips`.
* Schema inference enabled, plus **rescue mode** so unexpected columns are preserved instead of dropped.
* `maxFilesPerTrigger` = 100 to keep micro-batches bounded.
* Published as a Delta table with **Change Data Feed** and auto-optimization enabled.

## `bronze/bronze_city.py`

* Batch CSV read of the city reference data from `/Volumes/transportation/goodcabs/data_store/city`.
* Corrupt-record capture via `_rescued_data`.
* Deterministic per-file ingest timestamps for traceability.

> Both files keep the raw payload intact — no business logic happens here. Cleaning lives in the [[Silver Layer]].