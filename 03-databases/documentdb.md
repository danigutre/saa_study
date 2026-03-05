---
service: "Amazon DocumentDB"
service_code: "documentdb"
category: "Databases"
aws_url: "https://docs.aws.amazon.com/documentdb/"
exam_weight: "low"
---

# Amazon DocumentDB

## Overview
Amazon DocumentDB is a fully managed document database compatible with MongoDB workloads. It supports MongoDB 3.6, 4.0, and 5.0 APIs, allowing existing MongoDB applications to work with minimal changes.

## Exam Relevance
- "MongoDB" or "MongoDB-compatible" = DocumentDB.
- Differentiate from DynamoDB (key-value/document, serverless) and RDS (relational).

## Key Features
- MongoDB 3.6/4.0/5.0 API compatibility.
- Storage auto-scales up to 128 TB (Aurora-like architecture).
- Up to 15 read replicas with automatic failover.
- Multi-AZ by default (6 copies of data across 3 AZs).
- Encryption at rest (KMS) and in transit.
- Continuous backup to S3 with point-in-time recovery.

## Pros
- Drop-in replacement for MongoDB workloads.
- Fully managed with Multi-AZ HA.
- Aurora-like distributed storage (6 copies, 3 AZs).
- Decoupled compute and storage.

## Cons
- Not 100% MongoDB compatible — some features missing.
- More expensive than self-managed MongoDB on EC2.
- Niche service — only relevant for MongoDB migrations.

## Pricing Model
- **Instance hours**: Per-hour based on instance class.
- **Storage**: Per GB/month.
- **I/O**: Per million I/O requests.
- No serverless option (unlike DynamoDB).

## Throughput & Limits
- Storage: auto-scales up to 128 TB.
- Up to 15 read replicas.
- Can handle millions of document reads/writes per second.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| DMS | Migrate from MongoDB to DocumentDB |
| VPC | Runs in VPC for network isolation |
| KMS | Encryption at rest |
| CloudWatch | Monitoring and metrics |

## Exam Tips
- **"MongoDB"** in the question = DocumentDB.
- DocumentDB is to MongoDB what Aurora is to MySQL/PostgreSQL.
- If the question says "document database" without mentioning MongoDB, DynamoDB might be the answer.
- DocumentDB uses the same distributed storage architecture as Aurora.
