# Retail Sales Analytics Pipeline (Olist, Medallion Architecture)

An end-to-end analytics project on the Olist Brazilian e-commerce dataset. Raw CSVs are ingested, cleaned and modeled in **Databricks** (Bronze, Silver, Gold), then analysed in a **Power BI** dashboard.

**Author:** Shravani Saindore (B.E. Information Technology, 2025), aiming for Data Engineer / Data Analyst roles.
**GitHub:** [Shravaniii-gitstudio](https://github.com/Shravaniii-gitstudio)

![Architecture](images/architecture.png)

## Tools

- Databricks Free Edition (PySpark, Spark SQL, Unity Catalog volume and tables)
- Power BI Desktop (data model, DAX measures, dashboard)
- Source data: Olist Brazilian E-Commerce dataset (Kaggle), 9 CSV files

## How the pipeline works

| Layer | What it does | Notebook |
|---|---|---|
| **Bronze** | Loads the 9 CSVs as-is into tables. All columns are strings, plus `_ingested_at` and `_source_file`. | `01_bronze_ingestion` |
| **Silver** | Cleans and types the data. Problems are marked with **flags instead of deleting rows**. | `02_silver_cleaning` |
| **Gold** | Star schema: 4 dimensions, 2 fact tables and 1 SCD2 demonstration table, built for reporting. | `03_gold_modeling` |

**Bronze row counts:** customers 99,441 | geolocation 1,000,163 | order_items 112,650 | order_payments 103,886 | order_reviews 99,224 | orders 99,441 | products 32,951 | sellers 3,095 | category_translation 71

**Gold tables:** `dim_date` (800 rows, 2016-09-04 to 2018-11-12), `dim_customer`, `dim_product`, `dim_seller`, `dim_seller_scd2` (3,096 rows), `fact_order_items` (112,650 rows), `fact_orders` (99,441 rows)

## Data quality findings and decisions

- **review_id repeats across different orders** (814 cases). These are not true duplicates, so they were kept. An `is_latest_review` flag marks the latest review per order.
- **Geolocation has 280,009 duplicate rows.** Collapsed from 1,000,163 rows to 19,015 rows, one per zip prefix.
- **610 products have no category.** Set to `unknown`.
- **Misspelled columns** (`lenght`) were corrected.
- **Orders with missing delivery dates** are mostly explained by their order status. The exceptions are flagged, not deleted: 8 orders marked delivered have no delivery date, and 6 canceled orders have one (`dq_delivered_without_date`, `dq_canceled_with_delivery_date`).
- **98,673 orders have a review, 768 do not.**
- **775 orders have no items** (603 unavailable, 164 canceled, 8 other statuses). They are kept, since they add no revenue.
- **Reconciliation:** the sum of `price` is **13,591,643.70 BRL** in Silver, `fact_order_items` and `fact_orders`, so no revenue was lost between layers.

## Dashboard (Power BI)

Page 1: Sales Overview

![Sales Overview](images/dashboard-page-1.png)

Page 2: Delivery and Reviews

![Delivery and Reviews](images/dashboard-page-2.png)

**Data model:** 6 CSV tables, 6 relationships, all many-to-one with single-direction filters (`fact_order_items` to customer, product, seller and date; `fact_orders` to customer and date).

**Measures (each checked against Databricks):**

| Measure | Value |
|---|---|
| Total Revenue (item price only, freight excluded; excludes canceled and unavailable orders) | 13,494,400.74 BRL |
| Total Orders | 98,207 |
| Avg Review Score | 4.09 |
| Late Delivery % | 8.11% |

## Key findings

- Monthly revenue peaked in **November 2017** at about R$1.0M.
- **health_beauty** is the top category by revenue (about R$1.26M).
- **bed_bath_table** sells the most items (11,097) but ranks third by revenue.
- Late orders are about 8% of delivered orders. Their average review score is **2.57** against **4.29** for on-time orders, and average delivery time is **31.48 days** against **10.82 days**. This is an association, not proof of cause.

## Honest notes and limitations

- **The SCD2 change is simulated.** The Olist data has no real seller history. For `dim_seller_scd2`, I simulated one address change (seller `0015a82c...` moved from Santo Andre to Cariacica, using a real address from the data) to practise the SCD Type 2 pattern. The fact tables use `dim_seller`, not the SCD2 table.
- **Currency is BRL (Brazilian real).** Some screenshots show Indian digit grouping (lakhs/crores) because of my laptop's regional settings. The numbers are the same.
- **The revenue trend chart is filtered to Jan 2017 to Aug 2018.** 2016 has very little data, and Sep 2018 has only 1 order, which would distort the trend.
- **Flag, don't delete.** No rows are removed in Silver. Problem rows are flagged (`is_delivered`, `is_late`, `dq` flags, `is_zero_value`, `is_latest_review`) so that the decision to include or exclude them is visible and reversible.
- **Databricks Free Edition limits.** A direct Power BI connection to Free Edition was not confirmed in the documentation, so the 7 Gold tables were exported as CSV (to a volume) and downloaded. Power BI loads 6 of them (not `dim_seller_scd2`).
- **Azure phase is planned, not built.** I do not have an Azure account, so cloud storage and orchestration on Azure are on the roadmap only.

## Repository structure

```
olist-retail-sale-pipeline/
  notebooks/        01_bronze_ingestion, 02_silver_cleaning, 03_gold_modeling (.ipynb)
  powerbi/          retail_sales_dashboard.pbix
  images/           architecture diagram and dashboard screenshots
  Screenshots/      pipeline, data model and verification screenshots
  README.md
```

## Data credit and license

Data: *Brazilian E-Commerce Public Dataset by Olist* on Kaggle. The dataset is licensed under CC BY-NC-SA 4.0 (please check the license on the Kaggle page). This project is for learning and portfolio use only, not for commercial use. All credit for the data goes to Olist.

## Next steps (planned)

- Azure phase (Part G): planned, not started.
