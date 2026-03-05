---
service: "Amazon Elastic Block Store"
service_code: "ebs"
category: "Storage"
aws_url: "https://docs.aws.amazon.com/ebs/"
exam_weight: "high"
---

# Amazon EBS

## Overview
Amazon EBS provides persistent block storage volumes for EC2 instances. An EBS volume behaves like a raw, unformatted block device that you can mount. Volumes persist independently of the instance lifecycle and are replicated within a single AZ.

## Exam Relevance
- Volume types and their IOPS/throughput characteristics.
- Snapshots for backup and cross-region DR.
- Encryption (at rest and in transit).
- Multi-Attach for io1/io2.

## Key Features
- Persistent block storage attached to EC2 instances.
- Multiple volume types optimized for different workloads.
- Point-in-time snapshots (stored in S3 behind the scenes).
- Encryption with KMS (at rest + in transit to EC2).
- Multi-Attach: io1/io2 volumes can attach to up to 16 Nitro instances in the same AZ.
- Elastic Volumes: Resize, change type, or adjust IOPS without downtime.

## Volume Types

| Type | Code | Max IOPS | Max Throughput | Use Case |
|------|------|----------|----------------|----------|
| General Purpose SSD | gp3 | 16,000 | 1,000 MB/s | Boot volumes, dev/test, general workloads |
| General Purpose SSD | gp2 | 16,000 | 250 MB/s | Legacy; gp3 is preferred |
| Provisioned IOPS SSD | io2 Block Express | 256,000 | 4,000 MB/s | Mission-critical databases |
| Provisioned IOPS SSD | io1/io2 | 64,000 | 1,000 MB/s | High-performance databases |
| Throughput Optimized HDD | st1 | 500 | 500 MB/s | Big data, data warehousing, log processing |
| Cold HDD | sc1 | 250 | 250 MB/s | Infrequently accessed, lowest cost HDD |

## Pros
- Persistent and durable within a single AZ.
- Point-in-time snapshots for backup/DR.
- Encryption is seamless with KMS.
- Dynamic modification (size, type, IOPS) without downtime.

## Cons
- **Single AZ only** — not available across AZs (use EFS for multi-AZ).
- Single-attach by default (except io1/io2 Multi-Attach).
- Snapshots take time; initial snapshot can be slow for large volumes.
- HDD types (st1, sc1) cannot be boot volumes.

## Pricing Model
- **gp3**: Base price per GB/month + additional IOPS/throughput if provisioned above baseline.
- **io1/io2**: Per GB/month + per provisioned IOPS/month.
- **st1/sc1**: Per GB/month (cheapest).
- **Snapshots**: Per GB/month of data stored (incremental).
- **Fast Snapshot Restore**: Additional per-AZ-per-snapshot-hour charge.

## Throughput & Limits

| Limit | Value |
|-------|-------|
| Max volume size | 64 TiB (io2 Block Express: 64 TiB) |
| gp3 baseline | 3,000 IOPS / 125 MB/s (configurable up to 16K/1000) |
| gp2 baseline | 3 IOPS/GB (min 100, burst to 3,000) |
| Volumes per instance | Up to 40 (depends on instance type) |
| Snapshot limit | No hard limit |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| EC2 | Primary block storage for instances |
| KMS | Encryption at rest with customer-managed or AWS-managed keys |
| AWS Backup | Automated backup scheduling and retention |
| Data Lifecycle Manager | Automate snapshot creation and deletion |
| Auto Scaling | Launch templates specify EBS volumes |

## Exam Tips
- **gp3 vs gp2**: gp3 is newer, cheaper, and lets you configure IOPS/throughput independently. Exam may still reference gp2.
- **io1/io2** = "highest IOPS", "mission-critical", "sub-millisecond latency."
- **st1** = "throughput-intensive", "sequential reads", "big data." **sc1** = "cold data", "cheapest."
- **HDD (st1/sc1) cannot be boot volumes** — only SSD (gp2/gp3/io1/io2) can boot.
- **Multi-Attach** only works for io1/io2 on Nitro instances in the same AZ. Use case: clustered databases.
- **Snapshots** are incremental and stored in S3 (managed by AWS). First snapshot = full copy.
- **Encryption**: Once encrypted, snapshots and volumes created from them are also encrypted. Cannot un-encrypt.
- **To encrypt an unencrypted volume**: Snapshot → copy snapshot with encryption → create volume from encrypted snapshot.
- **EBS-optimized instances** provide dedicated throughput between EC2 and EBS.
