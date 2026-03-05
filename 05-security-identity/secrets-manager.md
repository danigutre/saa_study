---
service: "AWS Secrets Manager"
service_code: "secrets-manager"
category: "Security & Identity"
aws_url: "https://docs.aws.amazon.com/secretsmanager/"
exam_weight: "medium"
---

# AWS Secrets Manager

## Overview
AWS Secrets Manager stores, rotates, and retrieves secrets like database credentials, API keys, and tokens. Its key differentiator is **automatic rotation** — it can rotate secrets on a schedule using Lambda functions, with built-in rotation support for RDS, Redshift, and DocumentDB.

## Exam Relevance
- Secure storage and automatic rotation of database credentials.
- Differentiate from Parameter Store (simpler, cheaper, no rotation).
- Combined with RDS for credential management.

## Key Features
- Encrypted secret storage (KMS).
- **Automatic rotation**: Built-in Lambda rotation for RDS (MySQL, PostgreSQL, Oracle, SQL Server, MariaDB), Redshift, and DocumentDB.
- Custom rotation: Write your own Lambda for other secret types.
- Cross-region secret replication.
- Fine-grained IAM access control.
- Versioning with staging labels.
- Resource-based policies for cross-account access.

## Pros
- Built-in rotation for major databases — no custom code needed.
- Eliminates hardcoded credentials.
- Cross-region replication for DR.
- Versioning allows safe rollback.

## Cons
- More expensive than Parameter Store ($0.40/secret/month).
- Rotation requires Lambda (adds complexity for custom secrets).
- API call costs at high volume.

## Pricing Model
- **Per secret**: $0.40/month per secret.
- **Per API call**: $0.05 per 10,000 API calls.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| RDS | Built-in automatic credential rotation |
| Redshift | Built-in credential rotation |
| Lambda | Custom rotation functions |
| KMS | Encrypts secrets at rest |
| CloudFormation | Dynamic references to secrets |
| ECS / EKS | Inject secrets into containers |

## Exam Tips
- **"Automatic rotation of database credentials"** = Secrets Manager.
- **Secrets Manager vs Parameter Store**: SM = rotation, more expensive. PS = simpler, cheaper, no built-in rotation.
- **RDS** integration: Secrets Manager can rotate RDS credentials without application changes.
- **Cross-region replication** for multi-region applications and DR.
- Secrets are encrypted with **KMS** — you choose the key (default or customer-managed).
