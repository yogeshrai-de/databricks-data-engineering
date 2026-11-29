
# Databricks Data Engineering

A collection of hands-on data engineering implementations using Databricks, Apache Spark and Delta Lake.

This repository explores practical approaches to data ingestion, transformation, storage and processing through reproducible data pipelines built in Databricks Free Edition.

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?logo=apachespark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?logo=databricks&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta_Lake-003366)
![SQL](https://img.shields.io/badge/SQL-4479A1)

## Pipeline Architecture

```mermaid
flowchart LR
    A[Source Systems] --> B[Landing Zone]
    B --> C[Bronze]
    C --> D[Silver]
    D --> E[Gold]
    E --> F[Analytics]
```

The pipelines follow Medallion Architecture, separating raw data ingestion, data transformation and business-level aggregations.

## Project Implementations

### 01. CSV Batch Ingestion

A batch processing pipeline that ingests e-commerce transaction data from CSV files into Delta Lake and generates product-level revenue metrics.

**Technical implementation:**

- File-based ingestion using Unity Catalog Volumes
- Bronze, Silver and Gold Delta tables
- Data validation and deduplication
- Ingestion metadata tracking
- Business-level aggregations

[Explore implementation](./01-csv-batch-pipeline)

---

### 02. JSON and Parquet Ingestion

A multi-source batch pipeline that integrates nested JSON customer records with Parquet transaction data to generate customer and geographical revenue insights.

**Technical implementation:**

- Explicit schema definition
- Nested JSON flattening
- Struct and array transformations
- Multi-source data integration
- Parquet predicate and projection pushdown
- Data reconciliation

[Explore implementation](./02-json-parquet-pipeline)


### 03. REST API Data Ingestion

An external API ingestion pipeline implementing
paginated data extraction, retry handling,
raw response persistence and inventory analytics.

**Technical implementation:**

- REST API integration using Python Requests
- Offset-based pagination
- HTTP error handling and retries
- Run-based raw data storage
- JSON array processing
- Inventory analytics and data reconciliation

[Explore implementation](./03-rest-api-pipeline)


## Engineering Concepts

| Domain | Implementation |
|---|---|
| Data Ingestion | CSV, JSON, Parquet |
| Data Processing | PySpark, Spark SQL |
| Storage | Delta Lake, Unity Catalog Volumes |
| Architecture | Medallion Architecture |
| Data Quality | Validation, filtering, deduplication |
| Data Integration | Multi-source joins and enrichment |
| Query Optimization | Predicate and projection pushdown |

## Development Environment

- Databricks Free Edition
- Serverless Compute
- Unity Catalog
- Apache Spark
- Delta Lake

## Reproducibility

Each project includes its implementation notebook, architecture, source data generation, transformation logic and expected results.

The notebooks can be imported and executed within a Databricks workspace.

All datasets used in this repository are synthetic or publicly available.
