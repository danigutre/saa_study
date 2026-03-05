---
service: "Amazon Macie"
service_code: "macie"
category: "Security & Identity"
aws_url: "https://docs.aws.amazon.com/macie/"
exam_weight: "low"
---

# Amazon Macie

## Overview
Amazon Macie uses machine learning to automatically discover, classify, and protect sensitive data in Amazon S3. It identifies personally identifiable information (PII), financial data, and other sensitive content.

## Exam Relevance
- S3 data classification and sensitive data discovery.
- PII detection and compliance.

## Key Features
- Automatic discovery of sensitive data in S3 (PII, PHI, financial data).
- Custom data identifiers (regex patterns).
- S3 security posture assessment (public buckets, encryption status).
- Findings sent to Security Hub and EventBridge.

## Pros
- Automated PII/sensitive data discovery.
- Helps with compliance (GDPR, HIPAA).
- One-click enable per account.

## Cons
- S3 only — does not scan other services.
- Cost scales with data scanned.
- May require tuning to reduce false positives.

## Pricing Model
- Per S3 bucket inventoried.
- Per GB of data scanned.
- 30-day free trial.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| S3 | Primary data source for scanning |
| Security Hub | Aggregate Macie findings |
| EventBridge | Trigger remediation on findings |
| Organizations | Org-wide Macie management |

## Exam Tips
- **"Sensitive data in S3"** or **"PII detection"** = Macie.
- **Macie** = S3 sensitive data. **GuardDuty** = threats. **Inspector** = vulnerabilities.
- Macie scans **S3 only** — not EBS, EFS, or databases.
