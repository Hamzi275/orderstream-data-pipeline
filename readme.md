# OrderStream — E-Commerce Data Engineering Pipeline

An end-to-end data engineering pipeline built on **Databricks**, following the
**Medallion Architecture** (Bronze → Silver → Gold) to turn ~1.3M rows of raw
e-commerce data into business-ready analytics — with automated orchestration,
explicit data quality handling, and an executive dashboard.

![Architecture](screenshots/arc.png)

## Why this project

I wanted a project that went beyond a single notebook doing analysis end-to-end
in one place — real data engineering work is about **layered, reproducible
pipelines**: raw data gets ingested once, cleaned deliberately (not blindly),
aggregated into stable business tables, and served through orchestration and
validation, not manual re-runs. This project applies that structure to a
public e-commerce dataset from Olist, a Brazilian online marketplace.

## Dataset

[Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
— 9 relational CSV files covering orders, customers, order items, payments,
reviews, products, sellers, and geolocation data, spanning ~100,000 orders.

## Architecture

```
Raw CSVs → Bronze (raw ingest + profiling)
         → Silver (cleaned, validated, joined)
         → Gold (business aggregates)
         → AI/BI Dashboard
```

Each layer is a separate notebook, and the pipeline runs as a single
**4-task Databricks Job** with explicit task dependencies — Bronze must
succeed before Silver runs, Silver before Gold, and Gold before the final
data quality check. This mirrors how orchestration is actually done in
production, rather than one script running top to bottom.

![Orchestration](screenshots/flow.png)

## Data Quality — what I found and how I handled it

Before writing any cleaning logic, I profiled every Bronze table for null
rates and duplicates rather than assuming what needed fixing. That surfaced
a few real issues, each handled with an explicit decision instead of a
blanket "drop all nulls" approach:

| Finding | Table | Decision & reasoning |
|---|---|---|
| 2.1% of reviews (2,236 rows) had a **null `order_id`** | `order_reviews` | Dropped. These rows can't be joined to any order, so they carry no usable signal and would silently break downstream joins if kept. |
| 1.9% of products (610 rows) missing `product_category_name` | `product` | Labeled `"unknown"` rather than dropped — the rest of the row (weight, dimensions, price context) is still valid and usable in aggregates. |
| 88.5% / 60.6% nulls in review comment title/message | `order_reviews` | Left as-is (filled with empty string, not dropped) — most reviewers only leave a star rating without text. This is expected behavior, not a data quality defect. |
| 1.8–3.0% nulls across delivery timestamp columns | `orders` | Not treated as errors. A null `order_delivered_customer_date` usually means the order simply hasn't been delivered yet. Added an `is_delivered` boolean flag instead of imputing or dropping. |

This distinction — between a genuine defect and an expected business null —
is the main thing I'd walk through in an interview: cleaning isn't about
maximizing "fixed" rows, it's about understanding what a null *means* in
context before deciding what to do with it.

## Gold Layer

Four business-ready tables, each answering a specific operational question:

- **`monthly_revenue`** — revenue and order volume trend by month
- **`category_performance`** — total sales and average review score per product category
- **`delivery_performance`** — average delivery delay (days early/late vs. estimate) by state
- **`seller_performance`** — revenue, order count, and average rating per seller

## Dashboard

Built with Databricks AI/BI Dashboards: KPI summary cards (total revenue,
total orders, average delivery delay, average review score), a revenue/order
volume trend chart, category and delivery performance breakdowns, and a
top-sellers view with conditional color-coding on review scores.

![Dashboard Overview](screenshots/dash1.png)
![Category & Delivery Performance](screenshots/dash2.png)
![Top Sellers](screenshots/dash3.png)

## Data Quality Checks (final task in the pipeline)

The last task in the orchestrated job runs automated validation — row-count
thresholds on the Gold tables and null checks on Silver's `order_reviews` —
so a broken run fails loudly instead of silently producing an empty dashboard.

## Tech Stack

**Platform:** Databricks (Unity Catalog, Serverless Compute, Lakeflow Jobs)
**Processing:** PySpark, Delta Lake
**Orchestration:** Databricks Jobs (4-task DAG with dependencies)
**Analytics:** Databricks SQL, AI/BI Dashboards

## Repository Structure

```
notebooks/
  01_bronze_profiling.py     — raw ingestion + null/duplicate profiling
  02_silver_cleaning.py      — cleaning, validation, category translation join
  03_gold_aggregations.py    — business aggregate tables
  04_data_quality_checks.py  — automated row-count and null validation
screenshots/
  architecture.svg
  orchestration.png
  dashboard_overview.png
  dashboard_performance.png
  dashboard_sellers.png
```

## How to Reproduce

1. Upload the 9 Olist CSVs into a `bronze` schema via the Databricks
   file-upload UI (one table per file — do not batch-upload, since each
   file has a different schema)
2. Run notebooks `01` → `04` in order, or configure them as a Databricks
   Job with task dependencies as shown in the architecture diagram
3. Build an AI/BI Dashboard over the resulting Gold tables

## What I'd improve with more time

- Simulate true streaming ingestion (Kafka → Bronze) instead of a batch CSV
  upload, since the current pipeline is batch-only
- Add schema enforcement/expectations at the Bronze layer using Delta Live
  Tables expectations instead of manual profiling
- Parameterize the Job to run on a schedule against incrementally arriving
  data rather than a one-time static dataset