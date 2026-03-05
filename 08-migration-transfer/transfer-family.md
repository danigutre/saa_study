---
service: "AWS Transfer Family"
service_code: "transfer-family"
category: "Migration & Transfer"
aws_url: "https://docs.aws.amazon.com/transfer/"
exam_weight: "low"
---

# AWS Transfer Family

## Overview
AWS Transfer Family provides fully managed SFTP, FTPS, and FTP access to Amazon S3 and Amazon EFS. It allows existing file transfer workflows to continue using familiar protocols while storing data in AWS.

## Exam Relevance
- SFTP/FTPS/FTP access to S3 or EFS.
- Migration of file transfer workflows.

## Key Features
- **Protocols**: SFTP, FTPS, FTP, AS2.
- **Identity providers**: Service-managed, Active Directory, custom (API Gateway + Lambda).
- **Endpoint types**: Public, VPC, VPC with internal access.
- **Stores data in S3 or EFS** (no intermediate storage).

## Pros
- No changes needed for SFTP/FTP clients.
- Fully managed — no servers to manage.
- Direct storage to S3/EFS.

## Cons
- Expensive for high-volume transfers ($0.30/hour endpoint + per-GB).
- Limited protocol customization.
- FTP (unencrypted) only available on VPC endpoints.

## Pricing Model
- **Endpoint**: $0.30/hour (~$216/month).
- **Data transferred**: $0.04/GB (upload), $0.04/GB (download).

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| S3 | Primary storage backend |
| EFS | File system storage backend |
| IAM | Scope user access to S3 prefixes |
| CloudWatch | Transfer logs and metrics |

## Exam Tips
- **"SFTP to S3"** or **"existing FTP workflow"** = Transfer Family.
- Supports **custom identity providers** via API Gateway + Lambda.
- More expensive than direct S3 access — use only when SFTP/FTP protocol is required.
