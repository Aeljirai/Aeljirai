# Alae Ddine El Jirari

### Data Engineer · GCP · Azure · Databricks · dbt · Terraform · Airflow

I build data pipelines that turn raw operational data into warehouses people can actually query: ingestion, cleaning, dimensional modeling, orchestration and the CI/CD around it.

My background is a Master's in Big Data & Cloud Computing, and I back it with projects that run end to end, from the source database to the star schema.

**Open to Data Engineer roles** (full-time, remote or on-site).

---

## What I do

- **Data warehousing**: star schema design, fact and dimension tables, SCD2 snapshots, ELT with dbt into BigQuery, Snowflake and Azure Synapse
- **Batch and streaming**: Apache Spark and Spark SQL for batch, Apache Kafka and Kafka Streams for real-time
- **Lakehouse**: Databricks notebooks and a medallion (bronze / silver / gold) architecture
- **Infrastructure as code**: whole GCP pipelines (buckets, BigQuery datasets, Cloud Run functions, Cloud Composer, IAM, secrets) deployed with one `terraform apply`
- **Orchestration**: Apache Airflow DAGs on Cloud Composer or Docker, with SQL tasks, sensors and data checks that alert on failure
- **Data quality**: cleaning messy sources (mixed date formats, duplicates, missing values) into reliable tables
- **MLOps and CI/CD**: data and model versioning with DVC, automated training reports with GitHub Actions and CML
- **Backend**: Java / Spring Boot and Python / FastAPI services on top of PostgreSQL

## Tech stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![T-SQL](https://img.shields.io/badge/T--SQL-CC2927?style=flat-square)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

**Data engineering**

![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

**Cloud: Google Cloud**

![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white)
![Cloud Storage](https://img.shields.io/badge/Cloud%20Storage-4285F4?style=flat-square&logo=googlecloudstorage&logoColor=white)
![Cloud Run](https://img.shields.io/badge/Cloud%20Run-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Cloud Composer](https://img.shields.io/badge/Cloud%20Composer-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini%20API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

**Cloud: Azure**

![Azure Data Factory](https://img.shields.io/badge/Azure%20Data%20Factory-0078D4?style=flat-square)
![Azure Synapse](https://img.shields.io/badge/Azure%20Synapse%20Analytics-0078D4?style=flat-square)
![Azure Data Lake](https://img.shields.io/badge/Azure%20Data%20Lake%20Gen2-0078D4?style=flat-square)
![Azure Blob Storage](https://img.shields.io/badge/Azure%20Blob%20Storage-0078D4?style=flat-square)

**DevOps and MLOps**

![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![DVC](https://img.shields.io/badge/DVC-13ADC7?style=flat-square&logo=dvc&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## Featured projects

| Project | What it shows | Stack |
|---|---|---|
| [Football data pipeline on GCP](https://github.com/Aeljirai/football-data-pipeline) | API to GCS to BigQuery, a dbt star schema, everything deployed with Terraform, plus a Gemini agent that answers football questions in plain language | GCP (GCS, BigQuery), dbt, Terraform, Gemini ADK, Python |
| [Music insights on Databricks](https://github.com/Aeljirai/music-insights-databricks) | Listening history explored and ingested with MusicBrainz metadata into a bronze layer, following the medallion architecture | Databricks, PySpark, Python |
| [dbt + Snowflake MovieLens pipeline](https://github.com/Aeljirai/dbt-snowflake-movielens-pipeline) | 20M MovieLens ratings turned into a tested star schema with dbt models and tests | dbt, Snowflake, SQL |
| [Azure Data Warehouse for Bike Share Analytics](https://github.com/Aeljirai/Building-an-Azure-Data-Warehouse-for-Bike-Data-Analytics) | A full pipeline from an operational PostgreSQL database to a star schema: extract to the data lake, external tables, then fact and dimension tables in a dedicated SQL pool | Azure Synapse, Data Lake Gen2, PostgreSQL, T-SQL, Python |
| [Big Data: Spark and Kafka](https://github.com/Aeljirai/Big-data) | Batch processing with Spark RDDs and Spark SQL, plus a real-time click counter built on Kafka Streams | Apache Spark, Spark SQL, Kafka Streams, Spring Boot, Docker |
| [End-to-end MLOps on Azure](https://github.com/Aeljirai/churn-cml-dvc) | A churn model whose data and models are versioned with DVC on Azure Blob Storage, retrained and reported automatically on every push | DVC, Azure Blob Storage, GitHub Actions, CML, Python |
| [HR Intelligence Platform](https://github.com/Aeljirai/HR-Intelligent-Application-SAAS) | A full-stack HR analytics SaaS with a dedicated analytics service: anomaly detection, headcount forecasting and explainable risk scoring | React, Spring Boot, FastAPI, PostgreSQL (Supabase), Docker |
| [ETL from messy CSV to warehouse](https://github.com/Aeljirai/etl-practice) | An extract, transform, load pipeline that handles inconsistent casing, mixed date formats, currency strings and duplicates | Python, pandas, SQLite |

## How I work

- I model the data before I write the pipeline, so the warehouse answers the business questions it was built for.
- I treat data quality as part of the pipeline, with checks that fail loudly instead of loading bad rows.
- I document what I build, so the next engineer can run it without asking me.

## Let's talk

I'm looking for a team where I can build and own data pipelines. If you are hiring a Data Engineer, [open an issue on this repo](https://github.com/Aeljirai/Aeljirai/issues/new) or reach me through my [GitHub profile](https://github.com/Aeljirai).
