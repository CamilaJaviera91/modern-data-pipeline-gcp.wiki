Welcome to the Modern Data Pipeline GCP Wiki!

# 📘 Overview

**modern-data-pipeline-gcp** is a modern data pipeline project built on Google Cloud Platform (GCP), covering data extraction, transformation, and loading (ETL/ELT), analysis, and visualization from a public API. Inspired by projects like [RVegh/data-pipeline-gcp](https://github.com/RVegh/data-pipeline-gcp) and [itsadityagupta/yelposphere](https://github.com/itsadityagupta/yelposphere).

## Goals

* Ingest data from a public API  
* Transform data using Python/PySpark  
* Store in GCS and load into BigQuery  
* Visualize insights via Power BI or Looker Studio  
* (Optional) Orchestrate with Airflow in future


***

# 🧱 Architecture

## Components

- **Source:** Public API (to be specified)
- **Ingestion (Landing):** Python script → GCS
- **Transformation:**
  - Python (Pandas or PySpark)
  - Optionally Airflow + Apache Beam/Dataflow
- **Load:** GCS → BigQuery
- **Visualization:** Looker Studio / Power BI
- **Orchestration (future):** Airflow (Cloud Composer), dbt
- Optional diagram: [API] → [Python ETL] → [GCS Bucket] → [BigQuery] → [Dashboard]


