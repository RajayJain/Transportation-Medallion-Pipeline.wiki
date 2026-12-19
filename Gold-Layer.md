# 🥇 Gold Layer

Business-ready views built entirely in SQL.

## `gold/gold_trips.sql`

Creates `transportation.gold.fact_trips` — the central fact view:

* Trips from `transportation.silver.trips`
* Joined with `transportation.silver.city` on `city_id` → city name
* Joined with `transportation.silver.calendar` on `business_date` → month, quarter, week, weekday/weekend, holiday flags

## Per-city views

One filtered view per operating city:

| View | City | `city_id` |
| --- | --- | --- |
| `fact_trips_surat` | Surat | GJ01 |
| `fact_trips_vadodara` | Vadodara | GJ02 |
| `fact_trips_jaipur` | Jaipur | RJ01 |
| `fact_trips_chandigarh` | Chandigarh | CH01 |
| `fact_trips_lucknow` | Lucknow | UP01 |
| `fact_trips_coimbatore` | Coimbatore | TN01 |
| `fact_trips_visakhapatnam` | Visakhapatnam | AP01 |
| `fact_trips_mysore` | Mysore | KA01 |
| `fact_trips_indore` | Indore | MP01 |
| `fact_trips_kochi` | Kochi | KL01 |

All views publish to catalog `transportation`, schema `gold`. The [[Dashboard]] reads from this layer.