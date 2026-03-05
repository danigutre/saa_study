---
service: "Amazon Neptune"
service_code: "neptune"
category: "Databases"
aws_url: "https://docs.aws.amazon.com/neptune/"
exam_weight: "low"
---

# Amazon Neptune

## Overview
Amazon Neptune is a fully managed graph database supporting Apache TinkerPop (Gremlin) and RDF (SPARQL) query languages. It's optimized for storing and querying highly connected data with complex relationships.

## Exam Relevance
- Know when a graph database is the right choice.
- Signal words: social networks, recommendation engines, fraud detection, knowledge graphs.

## Key Features
- Supports two graph models: Property Graph (Gremlin) and RDF (SPARQL).
- Up to 15 read replicas.
- Multi-AZ with automatic failover.
- Encryption at rest (KMS) and in transit.
- Point-in-time recovery and automated backups.

## Pros
- Purpose-built for relationship-heavy queries (orders of magnitude faster than relational joins).
- Fully managed with Multi-AZ HA.
- Supports two industry-standard graph APIs.

## Cons
- Niche use case — not a general-purpose database.
- More expensive than RDS for simple relational workloads.
- Learning curve for graph query languages.

## Pricing Model
- **Instance hours**: Per node-hour.
- **Storage**: Per GB/month of data + I/O.
- **Backup storage**: Per GB/month beyond free allocation.

## Throughput & Limits
- Billions of relationships with millisecond latency.
- Storage: auto-scales up to 128 TB.
- Up to 15 read replicas.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| S3 | Bulk load data from S3 |
| Lambda | Trigger graph queries from events |
| VPC | Runs within a VPC (no public endpoint) |
| CloudWatch | Monitoring and metrics |

## Exam Tips
- **"Graph database"** or **"social network"** or **"fraud detection"** or **"recommendation engine"** = Neptune.
- Neptune is NOT a general-purpose DB. Don't choose it unless the scenario involves relationships/graphs.
- Compare with DynamoDB (key-value) and RDS (relational) — Neptune is the relationships specialist.
