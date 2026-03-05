---
service: "AWS Key Management Service"
service_code: "kms"
category: "Security & Identity"
aws_url: "https://docs.aws.amazon.com/kms/"
exam_weight: "high"
---

# AWS KMS

## Overview
AWS KMS creates and manages encryption keys used to encrypt data across AWS services. It integrates with most AWS services that support encryption at rest. KMS uses envelope encryption — a data key encrypts your data, and a KMS key encrypts the data key.

## Exam Relevance
- Encryption at rest for almost every service (S3, EBS, RDS, EFS, etc.).
- Key types: AWS-managed vs customer-managed vs AWS-owned.
- Cross-account key sharing and key policies.
- Appears in every security question involving encryption.

## Key Features
- **Symmetric keys** (AES-256): Most common, used by AWS service integrations.
- **Asymmetric keys** (RSA, ECC): For encryption/signing outside AWS.
- **Key Types**:
  - **AWS-owned**: Managed by AWS, shared across accounts. Free. No control.
  - **AWS-managed** (`aws/service`): Per-service, auto-rotated yearly. Visible but limited control.
  - **Customer-managed**: You create, manage rotation, control access. Full control.
- **Envelope encryption**: KMS encrypts data keys; data keys encrypt data.
- **Automatic key rotation**: Every year for customer-managed keys (configurable).
- **Key policies**: Resource-based policies controlling access to keys.
- **Grants**: Temporary, programmatic access to keys.
- **Multi-Region keys**: Replicate keys across regions for cross-region encryption.

## Pros
- Centralized key management.
- Deep integration with 100+ AWS services.
- FIPS 140-2 Level 2 validated (Level 3 for CloudHSM).
- Audit key usage via CloudTrail.

## Cons
- Request limits per second (may need throttling management for high-volume).
- Customer-managed keys cost $1/month + per-request charges.
- Keys are region-specific (unless using multi-region keys).
- Cannot export KMS key material (by design for security).

## Pricing Model
- **Customer-managed key**: $1/month per key.
- **API requests**: $0.03 per 10,000 requests.
- **AWS-managed keys**: Free (requests still charged).
- **AWS-owned keys**: Free.

## Throughput & Limits

| Limit | Value |
|-------|-------|
| Symmetric encrypt/decrypt | 5,500–30,000 requests/second (region-dependent) |
| Key aliases per account | 2,500 |
| Keys per account | 100,000 |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| S3 | SSE-KMS encryption |
| EBS | Volume encryption |
| RDS / Aurora | Database encryption at rest |
| EFS | File system encryption |
| Lambda | Environment variable encryption |
| Secrets Manager | Encrypt secrets with KMS keys |
| CloudTrail | Audit every KMS API call |
| DynamoDB | Table encryption |

## Exam Tips
- **SSE-S3** = AWS-owned key, simplest. **SSE-KMS** = more control, audit trail, slightly higher cost.
- **Customer-managed key** = you control rotation, deletion, and cross-account access.
- **Envelope encryption**: Large data goes through: GenerateDataKey → encrypt data locally → store encrypted data + encrypted data key.
- **Cross-account**: Share customer-managed keys via key policy + IAM policy in the other account.
- **Multi-Region keys** = same key in multiple regions. Use for encrypted data that must be decrypted in another region (e.g., DynamoDB Global Tables, S3 CRR).
- **Key deletion** has a mandatory 7-30 day waiting period (cannot undo after deletion).
- **CloudTrail** logs every KMS call — key for compliance and auditing.
- **KMS vs CloudHSM**: KMS = shared, managed, multi-tenant. CloudHSM = dedicated, single-tenant, FIPS 140-2 L3.
