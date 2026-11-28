
# Project 02 - JSON and Parquet Data Pipeline

## Overview

This project implements a multi-source batch data pipeline using Databricks, PySpark, and Delta Lake.

Customer information is ingested from nested JSON files, while order transactions are ingested from Parquet files. Both datasets are cleaned, transformed, and integrated to generate customer-level and city-level revenue insights.

## Business Requirement

An e-commerce organization receives customer information and order transactions from different source systems.

The objective is to combine these datasets and generate meaningful business metrics while maintaining data quality and consistency.

## Architecture

```mermaid
flowchart TD
    A[Nested JSON Customers] --> C[Bronze Customers]
    B[Parquet Orders] --> D[Bronze Orders]
    C --> E[Silver Customers]
    D --> F[Silver Orders]
    E --> G[Enriched Orders]
    F --> G
    E --> J[Customer Interests]
    G --> H[Gold Customer Revenue]
    G --> I[Gold City Revenue]
```

## Technologies Used

- Databricks Free Edition
- PySpark
- Apache Spark
- Delta Lake
- Unity Catalog
- JSON
- Apache Parquet
- Spark SQL

## Source Datasets

### Customers - JSON

- customer_id
- name
- email
- address (nested struct)
- interests (array)

### Orders - Parquet

- order_id
- customer_id
- product
- quantity
- price
- status

Both datasets are synthetically generated for educational purposes.

## Pipeline Implementation

### Bronze Layer

- Ingest nested JSON using an explicit schema.
- Read Parquet files with embedded schema information.
- Preserve the original data structure.
- Add ingestion timestamps and source file metadata.
- Store data in Delta tables.

### Silver Layer

- Flatten nested JSON structures using dot notation.
- Transform arrays using explode().
- Remove duplicate customer and order records.
- Filter invalid quantities and prices.
- Calculate total order amount.
- Integrate customers and orders using a LEFT JOIN.

### Gold Layer

- Calculate customer-wise revenue.
- Calculate city-wise revenue.
- Calculate completed order counts.
- Calculate distinct customer counts by city.

## Data Model

| Layer | Table |
|---|---|
| Bronze | de_lab.bronze.customers |
| Bronze | de_lab.bronze.orders_parquet |
| Silver | de_lab.silver.customers |
| Silver | de_lab.silver.customer_interests |
| Silver | de_lab.silver.orders_parquet |
| Silver | de_lab.silver.enriched_orders |
| Gold | de_lab.gold.customer_revenue |
| Gold | de_lab.gold.city_revenue |

## Results

### Customer Revenue

| Customer | City | Revenue | Orders |
|---|---|---:|---:|
| Amit | Pune | 51500 | 2 |
| Neha | Pune | 51500 | 2 |
| Priya | Bangalore | 4000 | 1 |
| Rahul | Indore | 1000 | 1 |

### City Revenue

| City | Revenue | Orders | Customers |
|---|---:|---:|---:|
| Pune | 103000 | 4 | 2 |
| Bangalore | 4000 | 1 | 1 |
| Indore | 1000 | 1 | 1 |

Total Revenue: 108000

## Data Validation

| Table | Record Count |
|---|---:|
| Bronze Customers | 4 |
| Bronze Orders | 9 |
| Silver Customers | 4 |
| Silver Customer Interests | 8 |
| Silver Orders | 7 |
| Silver Enriched Orders | 7 |
| Gold Customer Revenue | 4 |
| Gold City Revenue | 3 |

Revenue totals from both Gold tables are reconciled to verify data consistency.

## Spark Optimization

The project explores the following Parquet optimization concepts:

- Predicate pushdown
- Projection pushdown
- Columnar storage
- Embedded schema
- Execution plan analysis using explain()

## Key Learnings

- Handling multiple file formats.
- Reading nested JSON structures.
- Working with StructType and ArrayType.
- Explicit schema definition.
- Flattening nested data.
- Exploding arrays without duplicating business metrics.
- Multi-source data integration.
- Revenue reconciliation.
- Understanding Parquet query optimization.

## How to Run

1. Open Databricks Free Edition.
2. Complete the Unity Catalog setup from Project 01.
3. Import the pipeline.ipynb notebook.
4. Attach serverless compute.
5. Execute the notebook cells sequentially.
6. Verify the output tables and validation results.

The notebook generates both input datasets automatically.

## Future Improvements

- Implement incremental processing.
- Handle schema evolution.
- Add automated data quality checks.
- Handle unmatched customer records.
- Introduce pipeline orchestration.
