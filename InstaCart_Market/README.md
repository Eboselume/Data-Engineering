# Instacart Market Basket: Star Schema in Snowflake

A hands-on data warehousing project that takes raw grocery-order data from the
Instacart Market Basket dataset (Kaggle), loads it into Snowflake, models it as a
star schema, and answers business questions with SQL.

**Raw source data in, queryable star schema out.**

## Overview
The dataset has 5 raw tables. The largest, `order_products`, holds one row for every
item in every cart ([row count] rows). This project turns those raw tables into a
dimensional model built for analytics.

## Pipeline
1. **Load:** CSV files are loaded from cloud storage into Snowflake using a stage,
   a CSV file format and bulk `COPY INTO` (not row-by-row inserts)
2. **Model:** the dimensional model is designed before any SQL is written
3. **Build dimensions:** `dim_users`, `dim_products`, `dim_aisles`,
   `dim_departments`, `dim_orders`
4. **Build the fact table:** `fact_order_products`, joined to pull in the keys for
   every dimension
5. **Analyse:** run analytical queries on the star schema

## Data model
| | |
| --- | --- |
| **Business process** | Grocery orders |
| **Grain** | One row per product per order |
| **Measures** | `add_to_cart_order`, `reordered` |
| **Dimensions** | Users, products, aisles, departments, orders |

```
dim_users   dim_products   dim_orders
      \          |          /
       fact_order_products
      /                      \
dim_aisles              dim_departments
```

## Example analysis
Every query follows the same pattern: start at the fact table, join the
dimensions you need, then aggregate.
- Total products ordered per department
- Top 5 aisles by reordered products
- Average basket activity by day of week
- Top 10 users by number of unique products ordered

## Tech stack
Snowflake · SQL . AWS

## Key decisions
- **Declared the grain first**, so every row and every `COUNT(*)` has a clear meaning
- **Built dimensions before the fact table**, because the fact build needs their keys
- **Used bulk loading** (`COPY INTO`), which suits columnar storage

## Running it yourself
1. Create a free Snowflake trial account
2. Download the dataset from Kaggle and upload it to your own stage
3. Run the SQL scripts in order: load, dimensions, fact, queries

No credentials are stored in this repository.

## Credit
Based on the Instacart Fact & Dim project from the DataVidhya Associate Data Engineer
course. Dataset: Instacart Market Basket Analysis (Kaggle).
