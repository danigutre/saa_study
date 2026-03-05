---
service: "AWS Database Migration Service"
service_code: "dms"
category: "Migration & Transfer"
aws_url: "https://docs.aws.amazon.com/dms/"
exam_weight: "medium"
---

# AWS Database Migration Service (DMS)

## Overview
AWS DMS migrates databases to AWS quickly and securely. The source database remains operational during migration. It supports homogeneous (e.g., Oracle→Oracle) and heterogeneous (e.g., Oracle→Aurora) migrations. When schemas differ, use the Schema Conversion Tool (SCT) first.

## Exam Relevance
- Database migration strategy (homogeneous vs heterogeneous).
- Continuous replication (CDC).
- SCT for schema/code conversion.

## Key Features
- **Replication Instance**: EC2 instance that runs the migration task.
- **Source/Target Endpoints**: RDS, Aurora, S3, DynamoDB, Redshift, on-prem databases, etc.
- **Full Load + CDC (Change Data Capture)**: Migrate existing data then replicate ongoing changes.
- **Schema Conversion Tool (SCT)**: Converts schema, views, stored procedures between engines.
- **Continuous replication**: Keep source and target in sync.
- **Multi-AZ**: Replication instance with standby in another AZ.

## Pros
- Source database remains fully operational during migration.
- Supports many source/target combinations.
- CDC enables near-zero downtime migration.
- Can migrate to different engine (heterogeneous).

## Cons
- SCT needed for heterogeneous migrations (extra step).
- Replication instance sizing matters for performance.
- Large databases take time for full load.
- Some features/data types may not convert perfectly.

## Pricing Model
- **Replication instance hours**: Per hour based on instance type.
- **Storage**: Per GB/month on replication instance.
- **Data transfer**: Standard outbound rates.
- Free Tier: 750 hours/month of dms.t2.micro for 6 months.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| RDS/Aurora | Common migration target |
| S3 | Source or target for data |
| Redshift | Migrate/replicate to data warehouse |
| DynamoDB | Target for NoSQL migrations |
| SCT | Schema conversion for heterogeneous migrations |
| KMS | Encrypt replication data |

## Exam Tips
- **Homogeneous** (same engine): DMS only. **Heterogeneous** (different engine): SCT + DMS.
- **"Migrate database with minimal downtime"** = DMS with CDC.
- **"Continuous replication"** = DMS ongoing replication (great for active-active or DR).
- **SCT** converts stored procedures, views, and schema — not just data.
- DMS can also migrate **to S3** (as Parquet/CSV) or **from S3** for data lake scenarios.
- Replication instance needs proper sizing — undersized = slow migration.
