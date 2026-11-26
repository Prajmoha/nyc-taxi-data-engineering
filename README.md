# NYC Taxi Data Engineering Pipeline

## Project Overview

An end-to-end Data Engineering project built using Databricks to process, transform and analyze over 3.33 million NYC Yellow Taxi trip records for August 2026.

The project implements Medallion Architecture, data quality validation, Delta Lake optimization, automated workflow orchestration and business intelligence reporting.

## Technology Stack

- Databricks
- Python and PySpark
- Apache Spark and Spark SQL
- Delta Lake
- Unity Catalog
- Medallion Architecture
- Lakeflow Jobs
- Databricks AI/BI Dashboards

## Project Architecture

```text
NYC TLC Source Data (Parquet & CSV)
                |
        Unity Catalog Volume
                |
           Bronze Layer
                |
           Silver Layer
       (Cleaning, DQ, Enrichment)
                |
            Gold Layer
       (Business Aggregations)
                |
        AI/BI Dashboard
```

## Implementation

### Bronze Layer
- Raw data ingestion from Parquet and CSV files.
- Schema standardization and metadata tracking.
- Delta table creation and record count validation.

### Silver Layer
- Data cleansing and deduplication.
- Taxi zone enrichment using broadcast joins.
- Implementation of 20 data quality rules.
- Quarantine handling for invalid records.
- Business feature engineering.

### Gold Layer
- Creation of 11 analytical tables.
- Revenue, demand, payment and route analytics.
- Business KPI calculations.

### Performance Optimization
- Delta Lake OPTIMIZE operations.
- Delta transaction history analysis.
- Spark SQL execution plan analysis.

### Workflow Orchestration
- Automated notebook execution using Lakeflow Jobs.
- Task dependency management.
- Successful end-to-end pipeline execution.

## Project Results

| Metric | Result |
|---|---:|
| Raw records processed | 3,336,716 |
| Bronze records | 3,336,716 |
| Records lost during ingestion | 0 |
| Duplicates removed | 19,245 |
| Valid trip records | 3,144,647 |
| Data quality rules | 20 |
| Data quality pass rate after deduplication | 94.79% |
| Gold analytical tables | 11 |
| Orchestrated tasks | 4 |
| Dashboard visualizations | 11 |

## Business Insights

- Total passenger charges: $94.86 million.
- Average trip amount: $30.17.
- Average fare: $21.12.
- Average trip distance: 3.72 miles.
- Average trip duration: 17.23 minutes.
- Short-distance trips account for 63.57% of valid trips.
- Manhattan records the highest taxi demand.

## Dashboard

The Databricks AI/BI dashboard provides insights into:

- Daily passenger charges
- Hourly taxi demand
- Borough-wise demand
- Payment method distribution
- Trip distance distribution
- Airport revenue analysis
- Popular taxi routes

The exported dashboard PDF is available in this repository.

## Data Source

Public NYC Taxi and Limousine Commission (TLC) Trip Record Data:

https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

## Current Scope

The pipeline processes a fixed monthly batch using Databricks Free Edition. Incremental monthly ingestion and performance benchmarking are potential future enhancements.
