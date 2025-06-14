# 🧱 Architecture

* **Data source:** Public API (specify which one)

* **Landing zone:** Python → GCS

* **Transformation:**

  * Basic ETL with Python (Pandas or PySpark)

  * Optional future upgrade: Airflow + Apache Beam/Dataflow

* **Load:** GCS → BigQuery (batch or windowed load)

* **Visualization:** Looker Studio / Power BI

* **Orchestration (future):** Airflow (Cloud Composer) / dbt

* You can include a diagram like:
Source → GCS → BigQuery → Dashboard

