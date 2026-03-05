---
service: "AWS Glue"
service_code: "glue"
category: "Analytics"
aws_url: "https://docs.aws.amazon.com/glue/"
exam_weight: "medium"
---

# AWS Glue

## Overview
AWS Glue is a serverless ETL (Extract, Transform, Load) service. It discovers data schemas (crawlers), maintains a central Data Catalog, and runs ETL jobs to transform data. It's the backbone of AWS analytics pipelines.

## Exam Relevance
- ETL processing, data preparation.
- Data Catalog as central metadata store.
- Crawlers for schema discovery.

## Key Features
- **Data Catalog**: Central metadata repository. Used by Athena, EMR, Redshift Spectrum.
- **Crawlers**: Automatically discover schema and populate the Data Catalog.
- **ETL Jobs**: PySpark or Python Shell scripts. Serverless execution.
- **Glue Studio**: Visual ETL job authoring.
- **Data Quality**: Define and enforce data quality rules.
- **Glue DataBrew**: Visual data preparation (no-code).
- **Job Bookmarks**: Track processed data to avoid reprocessing.

## Pros
- Serverless — no infrastructure.
- Central Data Catalog used by many services.
- Visual ETL authoring.
- Auto-generated ETL code.

## Cons
- Cold start latency.
- Debugging ETL jobs can be difficult.
- Cost per DPU-hour can add up.
- Not suitable for real-time (batch-oriented).

## Pricing Model
- **ETL Jobs**: $0.44 per DPU-hour (minimum 2 DPUs).
- **Crawlers**: $0.44 per DPU-hour.
- **Data Catalog**: Free for first million objects. $1 per 100K objects/month after.
- **DataBrew**: $1 per session (30-min interactive), jobs by node-hour.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| S3 | Source and target for ETL |
| Athena | Uses Glue Data Catalog for tables |
| Redshift | ETL target / Spectrum uses Data Catalog |
| EMR | Shared Data Catalog |
| Lake Formation | Built on Glue Data Catalog |
| RDS | Data source for ETL |

## Exam Tips
- **"ETL"** or **"data transformation"** or **"data catalog"** = Glue.
- **Glue Crawlers** = "automatically discover schema" from S3, RDS, etc.
- **Glue Data Catalog** is the **metastore** for Athena, EMR, and Redshift Spectrum.
- **Glue vs EMR**: Glue = serverless, simpler ETL. EMR = full big data platform, more control.
- **Convert CSV to Parquet** = classic Glue ETL exam scenario.
- **Job Bookmarks** = don't reprocess already-processed data.
