# Setup and Reproduction

Run the whole project in your own Databricks workspace:

1. **Bootstrap** — import `setup/project_setup.py` as a notebook and run it. It creates the `transportation` catalog with `bronze`, `silver`, and `gold` schemas (a commented `DROP CATALOG` is included for teardown).
2. **Land raw data** — place `city` and `trips` CSV files under `/Volumes/transportation/goodcabs/data_store/` (paths are set at the top of the bronze files).
3. **Create the pipeline** — from `pipeline/Transportation_Medallion_pipeline.json`: serverless compute with Photon, publishing to `transportation.gold`, with parameters `start_date` = `2025-01-01`, `end_date` = `2025-12-31`. Adjust the library glob path to where you place the `bronze/`, `silver/`, `gold/` folders in your workspace, then run it.
4. **Orchestrate (optional)** — create the Lakeflow Job from `job/Transportation_Medallion_job.json` (replace `<YOUR_PIPELINE_ID>` with your pipeline's id) for continuous execution with retry-on-failure and email alerts.
5. **Restore the dashboard** — import `dashboard/Transportation_Dash.lvdash.json` (Dashboards → import). See [[Dashboard]].

CI lints every change automatically — see [[CI]].