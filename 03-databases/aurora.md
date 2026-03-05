---
service: "Amazon Aurora"
service_code: "aurora"
category: "Databases"
aws_url: "https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/"
exam_weight: "high"
---

# Amazon Aurora

## Overview
Amazon Aurora is a MySQL and PostgreSQL-compatible relational database built for the cloud. It offers up to 5x the throughput of MySQL and 3x the throughput of PostgreSQL, with a distributed, fault-tolerant, self-healing storage system that automatically grows up to 128 TB.

## Exam Relevance
- High-performance relational database scenarios.
- Aurora Global Database for cross-region DR.
- Aurora Serverless for variable/unpredictable workloads.
- Compare with standard RDS for performance and cost trade-offs.

## Key Features
- **6 copies of data across 3 AZs**: 4/6 quorum for writes, 3/6 for reads.
- **Auto-scaling storage**: 10 GB to 128 TB automatically.
- **Up to 15 Read Replicas** with millisecond replication lag.
- **Aurora Global Database**: Up to 5 secondary regions, < 1 second replication lag, cross-region DR.
- **Aurora Serverless v2**: Scales compute in fine-grained increments (0.5 ACU). Scales to zero (v1 only).
- **Aurora Multi-Master**: Multiple write nodes (for write HA).
- **Backtrack**: Rewind database to a point in time without restoring from backup.
- **Cloning**: Fast, cost-efficient copy of database (copy-on-write).
- **Custom Endpoints**: Route read traffic to specific subsets of replicas.

## Pros
- Significantly faster and more durable than standard RDS MySQL/PostgreSQL.
- Storage is automatically replicated 6 ways — no manual configuration.
- Up to 15 read replicas with near-zero lag.
- Global Database for sub-second cross-region replication.
- Serverless v2 scales seamlessly for variable workloads.

## Cons
- More expensive than standard RDS (~20% higher base cost).
- Not available for Oracle, SQL Server, or MariaDB.
- Aurora Serverless v1 has cold start latency; v2 is smoother but not free.
- Cannot SSH into instances (same as RDS).
- Some MySQL/PostgreSQL features may not be fully compatible.

## Pricing Model
- **Instance hours**: Per-hour based on instance class (Aurora-specific types).
- **Storage**: Per GB/month of actual data stored (auto-scaling).
- **I/O**: Per million I/O requests.
- **Serverless v2**: Per ACU-hour consumed (Aurora Capacity Units).
- **Global Database**: Cross-region replicated data and I/O charges.
- **Backtrack**: Per change record per hour.
- **Reserved Instances**: Same as RDS — 1yr/3yr commitment.

## Throughput & Limits

| Limit | Value |
|-------|-------|
| Max storage | 128 TB (auto-scaling) |
| Read Replicas | Up to 15 |
| Replication lag | Typically < 10 ms |
| Global Database regions | Up to 5 secondary |
| Global Database replication | < 1 second |
| Failover time | < 30 seconds |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| RDS | Aurora is an RDS engine — managed via RDS console/API |
| CloudWatch | Aurora-specific metrics (replica lag, buffer cache hit) |
| Lambda | Aurora invokes Lambda for event-driven processing |
| Secrets Manager | Automatic credential rotation |
| RDS Proxy | Connection pooling for Lambda/microservices |
| DMS | Migrate to Aurora from other databases |
| S3 | Export/import data to/from S3 |

## Exam Tips
- **"High-performance MySQL/PostgreSQL"** = Aurora.
- **"Faster than RDS"** or **"cloud-native relational database"** = Aurora.
- **Aurora Global Database** = cross-region DR with < 1 second replication. **Failover promotion** < 1 minute.
- **Aurora Serverless v2** = variable/unpredictable workloads. Scales in half-ACU increments.
- **Backtrack** = rewind to a specific time without restore. Faster than point-in-time recovery.
- **Aurora Cloning** = fast copy for test/dev. Uses copy-on-write (initially no extra storage cost).
- **Custom Endpoints** = route analytics queries to specific larger replicas.
- **6 copies across 3 AZs** — Aurora tolerates loss of 2 copies for writes, 3 copies for reads.
- **Failover priority**: Assign tiers to replicas. Highest priority (lowest tier number) gets promoted first.
- **Aurora vs RDS**: Aurora is better for performance and scaling. RDS is cheaper for small, predictable workloads or when you need Oracle/SQL Server.
