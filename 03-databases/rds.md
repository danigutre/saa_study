---
service: "Amazon Relational Database Service"
service_code: "rds"
category: "Databases"
aws_url: "https://docs.aws.amazon.com/rds/"
exam_weight: "high"
---

# Amazon RDS

## Overview
Amazon RDS is a managed relational database service supporting six engines: MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, and Amazon Aurora. RDS handles provisioning, patching, backups, and failover so you can focus on your application.

## Exam Relevance
- Multi-AZ vs Read Replicas (high availability vs read performance).
- Backup strategies (automated snapshots, manual snapshots).
- Encryption at rest and in transit.
- Scaling options (vertical, read replicas, Aurora migration).

## Key Features
- **Multi-AZ**: Synchronous standby in a different AZ. Automatic failover (1-2 min). Not for read scaling.
- **Read Replicas**: Asynchronous replication. Up to 15 replicas (Aurora) or 5 (other engines). Same region, cross-region, or cross-account.
- **Automated Backups**: Point-in-time recovery within retention period (1-35 days). Stored in S3.
- **Manual Snapshots**: User-initiated, persist until deleted.
- **Encryption**: KMS for at rest; SSL/TLS for in transit. Must be enabled at creation (cannot encrypt existing unencrypted DB).
- **Storage Auto Scaling**: Automatically increases storage when running low.
- **IAM Authentication**: Token-based auth for MySQL and PostgreSQL.
- **RDS Proxy**: Connection pooling for Lambda and high-connection workloads.

## Pros
- Managed patching, backups, and failover.
- Multi-AZ for HA with automatic failover.
- Read Replicas for read scaling.
- Six engine choices for compatibility.

## Cons
- No SSH access to the underlying instance.
- Vertical scaling requires downtime (modify instance size).
- Multi-AZ failover is not instant (~60-120 seconds).
- Max storage: 64 TB (Aurora is more elastic).
- Cannot convert unencrypted DB to encrypted in-place.

## Pricing Model
- **Instance hours**: Per-hour based on instance class (db.m5, db.r5, etc.).
- **Storage**: Per GB/month (gp2, gp3, io1, magnetic).
- **I/O**: io1 charges per provisioned IOPS. gp2/gp3 included.
- **Backup storage**: Free up to DB size; charged beyond.
- **Data transfer**: Cross-AZ and cross-region replication incurs transfer costs.
- **Reserved Instances**: 1yr or 3yr commitment for up to 60% savings.

## Throughput & Limits

| Limit | Value |
|-------|-------|
| Max storage | 64 TB (io1/gp2/gp3) |
| Read Replicas | Up to 5 (15 for Aurora) |
| Max IOPS | 256,000 (io1 on large instances) |
| Multi-AZ failover | ~60-120 seconds |
| Backup retention | 1-35 days |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| EC2 | Application servers connecting to RDS |
| CloudWatch | DB metrics (CPU, connections, IOPS) and alarms |
| KMS | Encryption at rest |
| IAM | IAM DB authentication (MySQL, PostgreSQL) |
| Secrets Manager | Automatic rotation of DB credentials |
| RDS Proxy | Connection pooling (great for Lambda) |
| AWS Backup | Centralized backup management |
| DMS | Migrate to/from RDS |

## Exam Tips
- **Multi-AZ** = HA and automatic failover. Not for read scaling.
- **Read Replicas** = read performance. Can be promoted to standalone DB (breaks replication).
- **Multi-AZ + Read Replicas** = combine for HA + read scaling.
- **Cross-region Read Replicas** = DR + low-latency reads in other regions.
- **RDS Proxy** = "Lambda + RDS" scenario (avoids DB connection exhaustion).
- **Encryption**: To encrypt an unencrypted DB → snapshot → copy with encryption → restore.
- **Automated backups** enable point-in-time recovery. **Manual snapshots** persist until you delete them.
- **Storage Auto Scaling**: Set a max limit; RDS scales storage automatically when space is low.
- **Cannot scale down storage** — only up.
- **Maintenance window** for patches: Choose a time with low traffic.
