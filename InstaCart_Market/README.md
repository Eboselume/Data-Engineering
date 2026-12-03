# Instacart Market Basket Data Warehouse

An end-to-end data pipeline that loads the Instacart Market Basket dataset
(~30M order-line rows) into Snowflake, models it as a star schema, and runs
analytical queries on top of it.

## What it does
- Loads 5 raw CSV tables (orders, products, aisles, departments, order_products)
  into Snowflake using a stage, file format and `COPY INTO`
- Builds a dimensional model: `fact_order_products` plus `dim_users`,
  `dim_products`, `dim_aisles`, `dim_departments` and `dim_orders`
- [Transforms and tests the models with dbt]
- [Uses idempotent `MERGE` loads so the pipeline is safe to re-run]
- [Orchestrates the daily run with Airflow in Docker]

## Data model
**Grain:** one row per product per order.
**Measures:** `add_to_cart_order`, `reordered`.

```
dim_users   dim_products   dim_orders
      \          |          /
       fact_order_products
      /                      \
dim_aisles              dim_departments
```

## Tech stack
Snowflake · SQL · [dbt] · [Airflow] · [Docker] · [PySpark] · Python

## Example questions answered
- Top 5 aisles by reordered products
- Total products ordered per department
- Which hours and days of the week have the most orders
- Users with the most unique products ordered

## Results
- Rows loaded: [ ]
- Pipeline run time: [ ]
- Data quality tests passing: [ ]

## How to run
1. Create a free Snowflake trial account
2. Copy `.env.example` to `.env` and add your own credentials (never commit `.env`)
3. Run `[command]`

## Key design decisions
- Declared the grain before building any tables
- Built dimensions before the fact table
- [Why you chose MERGE / SCD2 / a given partitioning]

## Notes
No credentials are stored in this repo. Dataset: Instacart Market Basket Analysis (Kaggle).
