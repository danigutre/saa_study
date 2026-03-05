---
service: "Amazon Elastic File System"
service_code: "efs"
category: "Storage"
aws_url: "https://docs.aws.amazon.com/efs/"
exam_weight: "medium"
---

# Amazon EFS

## Overview
Amazon EFS is a fully managed, elastic NFS file system that can be mounted by multiple EC2 instances and Fargate tasks simultaneously across multiple AZs. It grows and shrinks automatically as you add and remove files.

## Exam Relevance
- Multi-AZ shared file storage for EC2/Fargate.
- Compare with EBS (single-AZ, single-attach) and S3 (object storage).
- Performance modes and storage classes for cost optimization.

## Key Features
- NFSv4.1 protocol.
- Multi-AZ by default (Regional) or single-AZ (One Zone) for cost savings.
- Automatic scaling — no capacity provisioning.
- Performance modes: General Purpose (default) and Max I/O.
- Throughput modes: Bursting, Provisioned, and Elastic.
- Storage classes: Standard, Infrequent Access (IA), Archive.
- Lifecycle policies to move files to IA automatically.
- Encryption at rest (KMS) and in transit.
- POSIX-compliant permissions.

## Pros
- Shared file system across instances and AZs.
- Fully managed — no provisioning or capacity planning.
- Elastic — scales to petabytes automatically.
- Compatible with Linux-based workloads.

## Cons
- **Linux only** — NFS protocol not natively supported on Windows (use FSx for Windows).
- More expensive per GB than EBS or S3.
- Higher latency than EBS for single-instance workloads.
- Max I/O mode trades latency for throughput.

## Pricing Model
- **Standard storage**: ~$0.30/GB-month.
- **IA storage**: ~$0.025/GB-month (+ per-access fee).
- **One Zone**: 47% cheaper than Regional (but single AZ).
- **Provisioned Throughput**: Additional charge per MB/s.
- No minimum fee or commitment. Pay for what you store.

## Throughput & Limits

| Limit | Value |
|-------|-------|
| Max file system size | Petabytes |
| Max throughput (Elastic) | Up to 10 GB/s reads, 3 GB/s writes |
| Max throughput (Bursting) | Scales with storage size |
| Max file size | 47.9 TiB |
| Concurrent connections | Thousands |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| EC2 | Mount via NFS across multiple AZs |
| Fargate | Persistent storage for serverless containers |
| Lambda | Mount EFS for shared state/data in functions |
| KMS | Encryption at rest |
| DataSync | Migrate data into EFS |
| AWS Backup | Automated EFS backups |

## Exam Tips
- **"Shared file system"** + **"multiple EC2 instances"** = EFS.
- **EFS vs EBS**: EFS = multi-AZ, shared. EBS = single-AZ, single-attach (mostly).
- **EFS vs S3**: EFS = POSIX file system, mount as NFS. S3 = objects, access via API.
- **EFS + Fargate**: EFS is the only persistent storage option for Fargate tasks.
- **EFS + Lambda**: Lambda can mount EFS for shared data across invocations.
- **One Zone EFS**: 47% cheaper but doesn't survive AZ failure — good for dev/test or reproducible data.
- **Lifecycle policies**: Automatically move files to IA class after N days of no access.
- **General Purpose mode** (default) is best for most workloads. **Max I/O** for highly parallelized big data.
