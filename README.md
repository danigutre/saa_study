---
title: "AWS Solutions Architect Associate (SAA-C03) Study Guide"
version: "1.0"
last_updated: "2026-03-04"
---

# AWS Solutions Architect Associate (SAA-C03) Study Guide

A comprehensive, self-contained study guide for the **AWS Certified Solutions Architect – Associate** exam (SAA-C03).

## How to Use This Guide

1. **Start** with the [Exam Overview](00-exam-overview/exam-guide.md) to understand domains, question types, and strategy.
2. **Study** each service category in order (or jump to weak areas). Each service file has a consistent structure: overview, exam relevance, pros/cons, pricing, synergies, and exam tips.
3. **Compare** similar services using the [Service Comparison Tables](appendix/service-comparison-tables.md).
4. **Practice** with the two full-length exams (65 questions each) in the `exams/` folder.
5. **Review** wrong answers using the detailed answer-key files.

## Study Tips

- **Focus proportionally**: Security (30%), Resilient (26%), High-Performance (24%), Cost-Optimized (20%).
- **Know the "why"**: The exam tests architectural decisions, not CLI commands.
- **Eliminate two**: Most questions let you quickly rule out 2 options. Practice narrowing to 2.
- **Watch for keywords**: "cost-effective", "least operational overhead", "most resilient" — these steer you to the right answer.
- **Understand defaults**: Know what's enabled/disabled by default for each service.

## Table of Contents

### Exam Overview
- [Exam Guide & Strategy](00-exam-overview/exam-guide.md)

### Service Categories

| # | Category | Folder | Key Services |
|---|----------|--------|-------------|
| 01 | [Compute](01-compute/_category.md) | `01-compute/` | EC2, Lambda, ECS, EKS, Fargate, Elastic Beanstalk, Auto Scaling, Batch |
| 02 | [Storage](02-storage/_category.md) | `02-storage/` | S3, EBS, EFS, FSx, Storage Gateway, Snow Family, Backup |
| 03 | [Databases](03-databases/_category.md) | `03-databases/` | RDS, Aurora, DynamoDB, ElastiCache, Redshift, Neptune, DocumentDB, Timestream |
| 04 | [Networking](04-networking/_category.md) | `04-networking/` | VPC, ELB, Route 53, CloudFront, API Gateway, Direct Connect, Transit Gateway, Global Accelerator, VPN, PrivateLink |
| 05 | [Security & Identity](05-security-identity/_category.md) | `05-security-identity/` | IAM, Cognito, Organizations, Identity Center, KMS, CloudHSM, WAF, Shield, GuardDuty, Inspector, Macie, Security Hub, ACM, Secrets Manager, Parameter Store |
| 06 | [Management & Governance](06-management-governance/_category.md) | `06-management-governance/` | CloudWatch, CloudTrail, Config, Systems Manager, Trusted Advisor, Control Tower, CloudFormation, Service Catalog, Health Dashboard |
| 07 | [Application Integration](07-application-integration/_category.md) | `07-application-integration/` | SQS, SNS, Step Functions, EventBridge, Amazon MQ |
| 08 | [Migration & Transfer](08-migration-transfer/_category.md) | `08-migration-transfer/` | DMS, DataSync, Transfer Family, Migration Hub |
| 09 | [Analytics](09-analytics/_category.md) | `09-analytics/` | Athena, Kinesis, EMR, Glue, QuickSight, Lake Formation, OpenSearch |
| 10 | [Developer Tools](10-developer-tools/_category.md) | `10-developer-tools/` | CodePipeline, CodeBuild, CodeDeploy, X-Ray |
| 11 | [Containers](11-containers/_category.md) | `11-containers/` | ECR |
| 12 | [Front-End Web & Mobile](12-front-end-web-mobile/_category.md) | `12-front-end-web-mobile/` | AppSync |

### Practice Exams

| Exam | Questions | Answers |
|------|-----------|---------|
| Practice Exam 1 | [exam-1.md](exams/exam-1.md) | [exam-1-answers.md](exams/exam-1-answers.md) |
| Practice Exam 2 | [exam-2.md](exams/exam-2.md) | [exam-2-answers.md](exams/exam-2-answers.md) |

### Appendix

- [Service Comparison Tables](appendix/service-comparison-tables.md)
- [Exam Domain Mapping](appendix/exam-domain-mapping.md)
- [Acronyms & Glossary](appendix/acronyms-glossary.md)
