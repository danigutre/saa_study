---
category: "Migration & Transfer"
category_code: "08-migration-transfer"
---

# Migration & Transfer Services

Services that help move data, databases, and workloads from on-premises (or other clouds) into AWS.

## Services in This Category

| Service | Exam Weight | Primary Use Case |
|---------|-------------|------------------|
| [DMS](dms.md) | Medium | Database migration |
| [DataSync](datasync.md) | Medium | File/object data transfer |
| [Transfer Family](transfer-family.md) | Low | SFTP/FTPS/FTP to S3 |
| [Migration Hub](migration-hub.md) | Low | Track migration progress |

## Exam Tips

- **DMS** for database-to-database migrations (supports heterogeneous with SCT).
- **DataSync** for fast, automated file transfers between on-prem and S3/EFS/FSx.
- **Snow Family** (in Storage category) for massive offline transfers.
- **Transfer Family** when legacy apps need FTP/SFTP access to S3.
