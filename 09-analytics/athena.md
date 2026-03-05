---
service: "Amazon Athena"
service_code: "athena"
category: "Analytics"
aws_url: "https://docs.aws.amazon.com/athena/"
exam_weight: "medium"
---

# Amazon Athena

## Overview
Amazon Athena is a serverless, interactive query service that uses standard SQL to analyze data directly in Amazon S3. No infrastructure to manage — point Athena at your data in S3, define the schema, and start querying.

## Exam Relevance
- Ad-hoc querying of S3 data.
- Querying CloudTrail logs, VPC Flow Logs, ELB logs.
- Serverless analytics on data lakes.

## Key Features
- **Serverless**: No infrastructure. Pay per query.
- **Standard SQL**: Presto/Trino engine.
- **Data formats**: CSV, JSON, Parquet, ORC, Avro.
- **Data Catalog**: Uses AWS Glue Data Catalog for schema.
- **Federated queries**: Query data in RDS, DynamoDB, Redshift, and other sources.
- **CTAS (Create Table As Select)**: Transform and store query results.
- **Workgroups**: Separate users, control costs, set limits.

## Pros
- No infrastructure to manage.
- Pay only for data scanned.
- Query any data in S3 without loading.
- Columnar format (Parquet/ORC) dramatically reduces cost.

## Cons
- Not for transactional queries or frequent small queries.
- Performance depends on data format and partitioning.
- No indexes — full scan of partitions.
- Cold start on first query.

## Pricing Model
- **$5 per TB of data scanned**.
- Cancelled queries charged for data scanned before cancellation.
- DDL and failed queries: free.
- **Save money**: Use columnar formats (Parquet/ORC), partitioning, and compression.

## Throughput & Limits
- Concurrent query limit: 20–200 (depending on region, adjustable).
- Max query result: 2 GB.
- Query timeout: 30 minutes.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| S3 | Data source (query data in place) |
| Glue | Data Catalog (schema), ETL to optimize format |
| QuickSight | Visualization of Athena query results |
| CloudTrail | Query API logs with SQL |
| VPC Flow Logs | Analyze flow logs stored in S3 |
| Lake Formation | Fine-grained access control |

## Exam Tips
- **"Query S3 data with SQL"** or **"serverless analytics"** = Athena.
- **Reduce cost**: Convert to Parquet/ORC, partition data, compress.
- **CloudTrail log analysis** = Athena (common exam scenario).
- **Athena vs Redshift**: Athena = ad-hoc queries on S3. Redshift = complex analytics, dashboards, ongoing workloads.
- **Glue Data Catalog** is the metastore for Athena tables.
- **Federated queries** = query across multiple data sources (not just S3).
