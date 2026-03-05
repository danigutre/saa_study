---
service: "AWS DataSync"
service_code: "datasync"
category: "Migration & Transfer"
aws_url: "https://docs.aws.amazon.com/datasync/"
exam_weight: "medium"
---

# AWS DataSync

## Overview
AWS DataSync automates and accelerates moving data between on-premises storage and AWS (S3, EFS, FSx). It handles scheduling, integrity verification, encryption, and bandwidth throttling. Uses an agent deployed on-premises.

## Exam Relevance
- Moving large datasets to/from AWS.
- On-prem NFS/SMB → S3/EFS/FSx.
- DataSync vs Storage Gateway vs Snow Family.

## Key Features
- **Agent**: Software installed on-premises to connect to storage.
- **Sources**: NFS, SMB, HDFS, self-managed object storage, S3, EFS, FSx.
- **Targets**: S3 (all classes), EFS, FSx (Lustre, Windows, NetApp, OpenZFS).
- **Scheduling**: Cron-based transfer schedules.
- **Bandwidth throttling**: Limit network usage during business hours.
- **Data integrity**: Automatic verification at source and destination.
- **Encryption**: TLS in transit, optional KMS at rest.
- **Incremental transfers**: Only transfer changed data.
- **AWS-to-AWS**: Transfer between AWS storage services (no agent needed).

## Pros
- 10x faster than open-source tools.
- Automatic integrity verification.
- Scheduled and incremental transfers.
- Supports many source/target combinations.

## Cons
- Requires agent for on-premises transfers.
- Per-GB cost can add up for large datasets.
- Not for real-time replication (scheduled batch).

## Pricing Model
- **$0.0125 per GB** of data transferred.
- No charge for the agent.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| S3 | Primary destination for data |
| EFS | Migrate on-prem NFS to EFS |
| FSx | Migrate to FSx Windows/Lustre |
| Direct Connect | Faster, dedicated network path |
| CloudWatch | Task monitoring and metrics |

## Exam Tips
- **"Move large amounts of data from on-premises to S3/EFS/FSx"** = DataSync.
- **DataSync vs Storage Gateway**: DataSync = one-time or scheduled **migration**. Storage Gateway = ongoing hybrid **access**.
- **DataSync vs Snow Family**: DataSync = online transfer over network. Snow = offline/physical transfer for massive datasets or limited bandwidth.
- **DataSync agent** = installed on-prem. **No agent** for AWS-to-AWS transfers.
- **Bandwidth throttling** = "transfer data without impacting production network."
- Preserves metadata (timestamps, permissions, etc.).
