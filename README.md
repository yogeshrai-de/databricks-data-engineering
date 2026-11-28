
# Databricks Data Engineering

A hands-on collection of data engineering projects built using Databricks, PySpark, SQL, and Delta Lake.

This repository documents my practical journey of designing, building, and understanding modern data pipelines, from basic batch ingestion to incremental processing, real-time streaming, and workflow orchestration.

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?logo=apachespark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?logo=databricks&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta_Lake-003366)
![SQL](https://img.shields.io/badge/SQL-4479A1)
![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)

## Objectives

- Build batch and streaming data pipelines.
- Implement Medallion Architecture.
- Explore different data ingestion connectors.
- Understand incremental data processing.
- Implement data quality and validation.
- Learn pipeline orchestration and monitoring.
- Apply Spark performance optimization techniques.

## Architecture

```mermaid
flowchart LR
    A[Data Sources] --> B[Landing Zone]
    B --> C[Bronze Layer]
    C --> D[Silver Layer]
    D --> E[Gold Layer]
    E --> F[Analytics]
```

## Projects

| No. | Project | Key Concepts |
|---|---|---|
| 01 | [CSV Batch Pipeline](./01-csv-batch-pipeline) | Batch ingestion, Delta Lake, Medallion Architecture |
| 02 | [JSON and Parquet Pipeline](./02-json-parquet-pipeline) | Nested JSON, schema definition, joins, Parquet |
| 03 | REST API Ingestion | HTTP requests, pagination, API ingestion |
| 04 | Database Ingestion | PostgreSQL, JDBC, full load |
| 05 | Incremental Database Pipeline | Watermarks, MERGE, upserts |
| 06 | COPY INTO Pipeline | Incremental file ingestion |
| 07 | Auto Loader Pipeline | Schema evolution, checkpoints |
| 08 | Structured Streaming | Streaming ingestion |
| 09 | Kafka Pipeline | Event-driven ingestion |
| 10 | Streaming Aggregations | Event time, windows, watermarks |
| 11 | Delta Change Data Feed | Change propagation |
| 12 | Data Quality Pipeline | Validation, quarantine |
| 13 | Lakeflow Declarative Pipelines | Streaming tables, expectations |
| 14 | Workflow Orchestration | Jobs, scheduling, retries |
| 15 | End-to-End Data Pipeline | Multi-source integration |

## Development Environment

- Databricks Free Edition
- Serverless Compute
- Unity Catalog
- PySpark and Spark SQL
- Delta Lake

## Repository Structure

Each project contains:

- Project documentation
- Databricks notebook
- Sample input data, where applicable
- Pipeline architecture
- Results and validation

## Learning Approach

Each project focuses on implementing a specific data engineering concept through practical scenarios, followed by testing, validation, and documentation.

This repository is continuously updated as I explore new data engineering concepts and build additional pipelines.

## Note

All projects use synthetic or publicly available datasets for educational purposes.
