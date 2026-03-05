---
service: "Amazon Redshift"
service_code: "redshift"
category: "Databases"
aws_url: "https://docs.aws.amazon.com/redshift/"
exam_weight: "medium"
---

# Amazon Redshift

## Overview
Amazon Redshift is a fully managed, petabyte-scale data warehouse. It uses columnar storage and massively parallel processing (MPP) to execute complex analytical queries across large datasets. Redshift is optimized for OLAP (Online Analytical Processing), not OLTP.

## Exam Relevance
- Data warehousing and business intelligence.
- Differentiate from RDS (OLTP), Athena (serverless S3 queries), and DynamoDB (NoSQL).
- Redshift Spectrum and Redshift Serverless scenarios.

## Key Features
- **Columnar storage**: Optimized for analytical queries on large datasets.
- **MPP architecture**: Distributes data and queries across multiple nodes.
- **Redshift Spectrum**: Query data in S3 without loading it into Redshift.
- **Redshift Serverless**: Auto-provisioned, auto-scaled warehouse (no cluster management).
- **Concurrency Scaling**: Automatically adds capacity for burst query demand.
- **Materialized Views**: Pre-computed query results for faster repeated queries.
- **Automated snapshots**: Continuous backups to S3. Cross-region copy available.
- **Enhanced VPC Routing**: All COPY/UNLOAD traffic routes through VPC.

## Pros
- Handles petabyte-scale analytical workloads.
- Cost-effective for large-scale data warehousing.
- SQL interface — familiar for analysts and BI tools.
- Spectrum extends queries to S3 without ETL.

## Cons
- Not suited for OLTP (transactional workloads).
- Single-AZ deployment (no Multi-AZ for RA3 clusters — use snapshots for DR).
- Loading data (COPY command) can be complex.
- Leader node can become a bottleneck for complex queries.
- Resizing a cluster involves data redistribution.

## Pricing Model
- **Provisioned**: Per node-hour (leader node + compute nodes). RA3 nodes: separate storage pricing.
- **Serverless**: Per RPU-hour (Redshift Processing Unit) consumed.
- **Spectrum**: Per TB of data scanned in S3.
- **Reserved Instances**: 1yr/3yr for significant savings.
- **Storage**: RA3 managed storage at ~$0.024/GB-month.

## Throughput & Limits

| Limit | Value |
|-------|-------|
| Max nodes per cluster | 128 |
| Max storage (RA3) | Virtually unlimited (managed storage) |
| Max concurrent queries | 500 (with concurrency scaling) |
| Leader node | 1 per cluster (free for 2+ node clusters) |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| S3 | COPY/UNLOAD for data loading/exporting; Spectrum for querying S3 |
| Glue | ETL to load data into Redshift; Glue Data Catalog as metastore |
| Kinesis Firehose | Stream data directly into Redshift |
| QuickSight | BI dashboards connected to Redshift |
| Athena | Alternative for ad-hoc S3 queries (vs Spectrum) |
| DMS | Migrate data from other databases into Redshift |
| VPC | Enhanced VPC Routing for secure data flow |

## Exam Tips
- **"Data warehouse"** or **"OLAP"** or **"business analytics on large datasets"** = Redshift.
- **Redshift Spectrum** = "query S3 data from Redshift without loading." Extends Redshift's reach.
- **Redshift Serverless** = "no cluster management", "variable analytics workloads."
- **Redshift vs Athena**: Redshift = persistent data warehouse, complex joins, dashboards. Athena = ad-hoc, serverless, per-query billing.
- **COPY command** is the most efficient way to load data into Redshift (from S3, DynamoDB, EMR).
- **Single-AZ**: Use automated snapshots + cross-region copy for DR.
- **Concurrency Scaling** = automatically handles burst read queries without provisioning.
- **RA3 nodes** separate compute from storage — scale them independently.
