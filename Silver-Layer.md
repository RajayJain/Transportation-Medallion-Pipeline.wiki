# 🥈 Silver Layer

Cleaning, validation, and upsert logic for the business entities.

## `silver/silver_trips.py`

* A staging view reads the bronze trips table with **data-quality expectations**:
  * `business_date` year ≥ 2020
  * passenger rating and driver rating between 1 and 10
* Feeds an **Auto CDC APPLY CHANGES** flow that upserts into `transportation.silver.trips` — **SCD Type 1**, keyed on trip id, so late or corrected rows overwrite in place.

## `silver/silver_city.py`

* Standardized city dimension, one row per `city_id`.

## `silver/silver_calendar.py`

* Generated calendar dimension driven by the pipeline parameters `start_date` / `end_date` (currently `2025-01-01` → `2025-12-31`).
* Attributes: date key, month, day of month/day of week, month name, month-year, quarter, quarter-year, week of year, weekday/weekend flags, and Indian national holidays.

> These three tables join together in the [[Gold Layer]].