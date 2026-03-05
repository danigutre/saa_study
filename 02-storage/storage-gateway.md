---
service: "AWS Storage Gateway"
service_code: "storage-gateway"
category: "Storage"
aws_url: "https://docs.aws.amazon.com/storagegateway/"
exam_weight: "medium"
---

# AWS Storage Gateway

## Overview
AWS Storage Gateway is a hybrid cloud storage service that connects on-premises environments to AWS cloud storage. It provides a local cache for low-latency access while storing data durably in S3, S3 Glacier, or EBS. Runs as a VM on-premises or as a hardware appliance.

## Exam Relevance
- Hybrid storage scenarios — on-premises applications accessing cloud storage.
- Know the three gateway types and when to use each.
- Common in migration and cost optimization questions.

## Key Features

### Three Gateway Types

| Type | Protocol | Backend Storage | Use Case |
|------|----------|----------------|----------|
| **S3 File Gateway** | NFS / SMB | S3 (all classes) | File shares backed by S3 |
| **FSx File Gateway** | SMB | FSx for Windows | Low-latency Windows file access |
| **Volume Gateway** | iSCSI | S3 + EBS Snapshots | Block storage (Cached or Stored mode) |
| **Tape Gateway** | iSCSI (VTL) | S3 + S3 Glacier | Backup tape replacement |

### Volume Gateway Modes
- **Cached Volumes**: Data in S3, frequently accessed data cached locally.
- **Stored Volumes**: Full data on-premises, asynchronously backed up to S3 as EBS snapshots.

## Pros
- Seamless integration between on-premises and cloud.
- Local caching for low-latency access.
- Compatible with existing applications (NFS, SMB, iSCSI).
- Replaces physical tape infrastructure (Tape Gateway).

## Cons
- Requires on-premises infrastructure (VM or hardware).
- Local cache capacity limits the speed of "hot" data access.
- Network bandwidth between on-premises and AWS can be a bottleneck.
- Added complexity of managing a hybrid deployment.

## Pricing Model
- **Gateway usage**: Per GB of data written through gateway.
- **Storage**: S3 and Glacier pricing for stored data.
- **Snapshots**: EBS snapshot pricing.
- **Hardware appliance**: One-time purchase if not running as VM.

## Throughput & Limits
- Throughput depends on on-premises hardware and network to AWS.
- Cached Volumes: Up to 32 volumes, 32 TB each (1 PB total).
- Stored Volumes: Up to 32 volumes, 16 TB each (512 TB total).

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| S3 | Backend storage for File and Tape Gateways |
| S3 Glacier | Archive tier for Tape Gateway |
| EBS | Snapshots from Volume Gateway |
| FSx for Windows | Backend for FSx File Gateway |
| Direct Connect | Reliable, high-bandwidth link to AWS |
| AWS Backup | Centralized backup policies |

## Exam Tips
- **"On-premises applications need to access S3"** = S3 File Gateway.
- **"Migrate tape backups to cloud"** = Tape Gateway.
- **"On-premises block storage with cloud backup"** = Volume Gateway.
- **Cached vs Stored**: Cached = primary data in S3, Stored = primary data on-premises.
- **S3 File Gateway** supports all S3 storage classes via lifecycle policies.
- **Tape Gateway** uses a Virtual Tape Library (VTL) interface — compatible with existing backup software.
- Requires **at least 150 GB** of local disk for cache (gateway VM).
