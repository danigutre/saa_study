---
category: "Analytics"
category_code: "09-analytics"
---

# Analytics Services

Services for querying, streaming, transforming, and visualizing data at scale.

## Services in This Category

| Service | Exam Weight | Primary Use Case |
|---------|-------------|------------------|
| [Athena](athena.md) | Medium | Serverless SQL queries on S3 |
| [Kinesis](kinesis.md) | Medium | Real-time streaming data |
| [EMR](emr.md) | Low | Managed Hadoop/Spark |
| [Glue](glue.md) | Medium | Serverless ETL |
| [QuickSight](quicksight.md) | Low | Business intelligence dashboards |
| [Lake Formation](lake-formation.md) | Low | Data lake setup & governance |
| [OpenSearch](opensearch.md) | Low | Search & log analytics |

## Exam Tips

- **Athena** = "query S3 with SQL, no servers." Often paired with Glue for schema discovery.
- **Kinesis Data Streams** = real-time ingestion. **Kinesis Firehose** = near-real-time delivery to S3/Redshift/OpenSearch.
- **Glue** = serverless ETL. Glue Data Catalog = central metadata store.
- **Redshift** (in Databases) for data warehousing; **Athena** for ad-hoc queries on S3.
