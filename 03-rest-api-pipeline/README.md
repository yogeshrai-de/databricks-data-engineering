
# REST API Data Ingestion Pipeline

## Overview

A batch data engineering pipeline that extracts product
information from an external REST API and processes it
using Databricks, PySpark and Delta Lake.

The implementation demonstrates paginated API ingestion,
retry handling, raw data persistence, data transformation
and inventory analytics.

## Architecture

```mermaid
flowchart LR
    A[REST API] --> B[Python Requests]
    B --> C[Raw JSON Files]
    C --> D[Bronze Delta]
    D --> E[Silver Delta]
    E --> F[Category Inventory]
    E --> G[Low Stock Alerts]
```

## Data Source

- Provider: DummyJSON
- Endpoint: https://dummyjson.com/products
- Authentication: Not required
- Response format: JSON
- Pagination: Limit and offset

## Technical Implementation

### Extraction

- HTTP GET requests
- Offset-based pagination
- Request timeouts
- Retry handling with backoff
- Run-specific raw response storage

### Bronze Layer

- JSON ingestion from Unity Catalog Volumes
- Array expansion using explode()
- Ingestion metadata tracking
- Delta Lake persistence

### Silver Layer

- Data validation and deduplication
- Category standardization
- Missing brand handling
- Discounted price calculation
- Inventory valuation
- Stock classification

### Gold Layer

- Category-level inventory analytics
- Average product price and rating
- Product and stock counts
- Low stock identification

## Data Model

| Layer | Table |
|---|---|
| Bronze | de_lab.bronze.products_api |
| Silver | de_lab.silver.products_api |
| Gold | de_lab.gold.category_inventory |
| Gold | de_lab.gold.low_stock_alerts |

## Data Quality

- Source-to-Bronze record reconciliation
- Duplicate product ID validation
- Stock quantity validation
- Silver-to-Gold reconciliation

## Tech Stack

- Databricks Free Edition
- Python Requests
- PySpark
- Spark SQL
- Delta Lake
- Unity Catalog

## Execution

1. Complete the Unity Catalog setup from Project 01.
2. Import the pipeline notebook into Databricks.
3. Verify outbound API connectivity.
4. Execute the notebook sequentially.
5. Verify the output tables and validation checks.

## Processing Strategy

The pipeline uses full-refresh processing for Delta
tables while retaining historical raw API responses
in separate run-specific directories.

The source contains synthetic data provided by DummyJSON.
