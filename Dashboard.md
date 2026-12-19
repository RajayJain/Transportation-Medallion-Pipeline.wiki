# 📊 Dashboard

`dashboard/Transportation_Dash.lvdash.json` — a BI (Lakeview) dashboard.

## Widgets

* **Total Trips** and **Avg Fare per Trip** — KPI counters
* **Pickups Over Time** — daily line, split weekday vs weekend
* **Weekly Pickups Trend** — weekly line
* **Pickups by Hour of Day** — hourly bars
* **Pickups by Day of Week** — daily bars
* **Avg Trip Distance by Pickup ZIP** — top-ZIP horizontal bars

## Sharing options

1. **Databricks users** — import the `.lvdash.json` (Dashboards → import) into any workspace. It queries `samples.nyctaxi.trips`, which exists in nearly every workspace, so it renders out of the box.
2. **Non-Databricks viewers** — `dashboard/Transportation_Dash.png` (screenshot, shown inline in the README) and `dashboard/Transportation_Dash.pdf` (one-page snapshot).