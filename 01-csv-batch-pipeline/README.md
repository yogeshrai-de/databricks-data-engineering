
# Project 01 - CSV Batch Data Pipeline

## Overview

This project demonstrates a batch data engineering pipeline using Databricks, PySpark, and Delta Lake.

The pipeline ingests raw e-commerce order data from a CSV file, performs data cleaning and transformation, and generates business-level revenue metrics using Medallion Architecture.

## Business Requirement

An e-commerce business receives daily order data in CSV format.

The objective is to process the raw order data and calculate product-wise revenue while ensuring data quality and consistency.

## Architecture

```mermaid
flowchart LR
    A[CSV File] --> B[Unity Catalog Volume]
    B --> C[Bronze Delta Table]
    C --> D[Silver Delta Table]
    D --> E[Gold Delta Table]
    E --> F[Business Analytics]
```

## Technologies Used

- Databricks Free Edition
- Apache Spark
- PySpark
- Delta Lake
- Unity Catalog
- Spark SQL

## Source Dataset

The synthetic dataset contains the following columns:

| Column | Description |
|---|---|
| order_id | Unique order identifier |
| customer_id | Customer identifier |
| product | Product name |
| quantity | Number of units ordered |
| price | Price per unit |
| status | Order status |

The source data intentionally contains duplicate records and invalid quantities to demonstrate data cleaning.

## Pipeline Implementation

### Bronze Layer

- Read CSV files from a Unity Catalog Volume.
- Preserve incoming records.
- Add ingestion timestamp.
- Capture source file metadata.
- Store data in Delta format.

### Silver Layer

- Remove duplicate orders.
- Filter invalid quantities and prices.
- Calculate total order amount.
- Preserve valid cancelled orders.

### Gold Layer

- Filter completed orders.
- Calculate product-wise revenue.
- Calculate total units sold.
- Calculate total completed orders.

## Data Model

| Layer | Table |
|---|---|
| Bronze | de_lab.bronze.orders |
| Silver | de_lab.silver.orders |
| Gold | de_lab.gold.product_revenue |

## Results

| Product | Revenue | Units Sold | Orders |
|---|---:|---:|---:|
| Laptop | 100000 | 2 | 2 |
| Keyboard | 3000 | 2 | 1 |
| Mouse | 2500 | 5 | 2 |

Total Revenue: 105500

## Data Validation

| Stage | Record Count |
|---|---:|
| Raw CSV | 8 |
| Bronze | 8 |
| Silver | 6 |
| Gold | 3 |

## Key Learnings

- Batch file ingestion using PySpark.
- Unity Catalog and managed volumes.
- Medallion Architecture implementation.
- Delta Lake table operations.
- Data cleaning and deduplication.
- Business-level aggregations.

## How to Run

1. Create a Databricks Free Edition workspace.
2. Import the pipeline.ipynb notebook.
3. Attach serverless compute.
4. Execute the notebook cells sequentially.
5. Verify the Bronze, Silver, and Gold Delta tables.

The notebook generates its own synthetic input dataset.

## Future Improvements

- Implement incremental file ingestion.
- Introduce schema enforcement.
- Add a quarantine table for invalid records.
- Implement automated data quality checks.
- Schedule pipeline execution using Databricks Jobs.
