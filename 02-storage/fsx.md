---
service: "Amazon FSx"
service_code: "fsx"
category: "Storage"
aws_url: "https://docs.aws.amazon.com/fsx/"
exam_weight: "medium"
---

# Amazon FSx

## Overview
Amazon FSx provides fully managed third-party file systems. The exam focuses on two variants: **FSx for Windows File Server** (SMB protocol) and **FSx for Lustre** (high-performance computing). FSx for NetApp ONTAP and FSx for OpenZFS are less commonly tested.

## Exam Relevance
- FSx for Windows = "SMB", "Windows", "Active Directory", "shared Windows file storage."
- FSx for Lustre = "HPC", "machine learning", "high-throughput compute."
- Differentiate from EFS (Linux NFS) and EBS (block storage).

## Key Features

### FSx for Windows File Server
- Fully managed Windows-native file system.
- SMB protocol, NTFS, Active Directory integration.
- Multi-AZ deployment for HA.
- DFS (Distributed File System) namespaces and replication.
- Supports Windows ACLs and quotas.

### FSx for Lustre
- High-performance parallel file system.
- Sub-millisecond latency, hundreds of GB/s throughput.
- Native S3 integration — use S3 as a data repository (lazy loading).
- Scratch (temporary, no replication) and Persistent (replicated within AZ) deployment types.

## Pros
- Fully managed — no file server infrastructure.
- FSx for Windows: Only AWS service with native SMB/NTFS support.
- FSx for Lustre: Extreme throughput for HPC and ML workloads.
- S3 integration for Lustre enables hybrid storage patterns.

## Cons
- FSx for Windows: Windows-only workloads.
- FSx for Lustre Scratch: Data not replicated — not durable.
- More expensive than EFS for general Linux file sharing.
- Capacity must be provisioned (not elastic like EFS).

## Pricing Model
- **FSx for Windows**: Per GB/month of provisioned SSD/HDD + throughput capacity per MB/s.
- **FSx for Lustre**: Per GB/month of provisioned storage (SSD or HDD). Scratch is cheaper.
- **Backups**: Per GB/month of backup storage.

## Throughput & Limits

| Variant | Max Throughput | Latency |
|---------|---------------|---------|
| FSx for Windows | Up to 2 GB/s | Sub-millisecond |
| FSx for Lustre | Hundreds of GB/s | Sub-millisecond |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| Active Directory | FSx for Windows integrates with AWS Managed AD or self-managed AD |
| S3 | FSx for Lustre uses S3 as data repository |
| EC2 | Mount from EC2 instances (Windows or Linux) |
| SageMaker | FSx for Lustre as high-speed training data source |
| AWS Backup | Backup FSx file systems |

## Exam Tips
- **"Windows file shares"** or **"SMB protocol"** or **"Active Directory"** = FSx for Windows.
- **"HPC"** or **"high-throughput"** or **"machine learning training"** = FSx for Lustre.
- **EFS** is for Linux/NFS. **FSx for Windows** is for Windows/SMB. Don't mix them up.
- **FSx for Lustre + S3**: Data is lazy-loaded from S3 on first read. Results can be written back.
- **Scratch** = temporary, highest performance, no replication. **Persistent** = data replicated within AZ.
- FSx for Windows supports **Multi-AZ** for HA; FSx for Lustre does not.
