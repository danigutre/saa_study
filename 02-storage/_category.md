---
category: "Storage"
category_code: "02-storage"
---

# Storage Services

AWS storage services span object, block, and file storage — plus specialized solutions for data migration and backup. The SAA-C03 exam heavily tests your ability to choose the right storage type for a given scenario.

## Key Decision: Object vs Block vs File

| Type   | Service        | Access Pattern    | Best For                          |
|--------|----------------|-------------------|-----------------------------------|
| Object | S3             | HTTP/API          | Unstructured data, static assets  |
| Block  | EBS            | Attached to EC2   | Databases, boot volumes           |
| File   | EFS / FSx      | NFS / SMB mount   | Shared file systems               |

## Services in This Category

| Service | Exam Weight | Primary Use Case |
|---------|-------------|------------------|
| [S3](s3.md) | High | Object storage, static hosting, data lake |
| [EBS](ebs.md) | High | Block storage for EC2 instances |
| [EFS](efs.md) | Medium | Managed NFS file system |
| [FSx](fsx.md) | Medium | Managed Windows / Lustre file systems |
| [Storage Gateway](storage-gateway.md) | Medium | Hybrid cloud storage |
| [Snow Family](snow-family.md) | Medium | Offline data transfer |
| [AWS Backup](aws-backup.md) | Low | Centralized backup management |

## Exam Tips for Storage

- **S3** appears in almost every exam. Know storage classes, lifecycle policies, versioning, encryption, and replication.
- **EBS vs EFS**: EBS is single-AZ, single-attach (except io1/io2 Multi-Attach). EFS is multi-AZ, multi-attach.
- **Storage Gateway** bridges on-premises to cloud — know File, Volume, and Tape gateway modes.
- When they say "petabytes of data" + "limited bandwidth" → **Snow Family**.
