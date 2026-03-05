---
service: "AWS Backup"
service_code: "aws-backup"
category: "Storage"
aws_url: "https://docs.aws.amazon.com/aws-backup/"
exam_weight: "low"
---

# AWS Backup

## Overview
AWS Backup is a centralized, fully managed backup service that automates and consolidates backup across AWS services. Instead of configuring backup for each service individually, you create backup plans that apply to multiple resource types.

## Exam Relevance
- Centralized backup management across services.
- Cross-region and cross-account backup for DR.
- Compliance and audit with backup vault lock.

## Key Features
- Centralized backup policies (backup plans) for EC2, EBS, RDS, DynamoDB, EFS, FSx, Storage Gateway, and more.
- Scheduled and on-demand backups.
- Cross-region and cross-account copy for DR.
- Backup Vault Lock: WORM compliance for backup data.
- Lifecycle policies to transition backups to cold storage.
- Backup Audit Manager for compliance reporting.
- Integration with AWS Organizations for multi-account governance.

## Pros
- Single pane of glass for all backup management.
- Policy-driven automation with backup plans.
- Cross-region and cross-account for DR.
- WORM compliance with Vault Lock.

## Cons
- Cost adds up with many resources and long retention.
- Some services have limited backup granularity.
- Vault Lock is irreversible once in compliance mode.

## Pricing Model
- **Backup storage**: Per GB/month based on service type.
- **Restore**: Per GB restored for some service types.
- **Cross-region copy**: Data transfer charges.
- No additional charge for the Backup service itself.

## Throughput & Limits
- Supports backing up most major AWS services.
- Retention: 1 day to 100 years (or indefinite).
- Limits vary by resource type backed up.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| EBS | Automated EBS snapshot management |
| RDS | Automated RDS snapshot management |
| DynamoDB | On-demand and continuous backups |
| EFS | File system backups |
| FSx | File system backups |
| EC2 | AMI-based instance backups |
| Organizations | Cross-account backup policies |

## Exam Tips
- **"Centralized backup"** or **"unified backup across services"** = AWS Backup.
- **Cross-region copy** for disaster recovery scenarios.
- **Vault Lock** = WORM compliance for backups (cannot delete even by root).
- AWS Backup replaces the need to manually manage snapshots and backups per service.
- Use **backup plans** with tags to automatically protect new resources.
