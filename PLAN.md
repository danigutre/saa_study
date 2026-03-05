# AWS Solutions Architect Associate (SAA-C03) — Study Guide Plan

## About This Plan

This document outlines the step-by-step creation of a comprehensive study guide for the **AWS Certified Solutions Architect – Associate (SAA-C03)** exam.

### What is SAA-C03?

SAA-C03 is the current version code for the AWS Solutions Architect Associate certification exam. AWS periodically updates its certification exams and appends a version identifier (C01, C02, C03…). **SAA-C03** launched in August 2022 and is the version active as of 2026. It replaced SAA-C02. The version matters because each revision shifts domain weights, adds newly-released services, and retires deprecated topics. Study materials targeting an older version may miss key areas or over-invest in topics that are no longer emphasized.

### Exam Structure

| Attribute            | Detail                              |
|----------------------|-------------------------------------|
| Exam code            | SAA-C03                             |
| Format               | 65 questions (multiple choice / multiple response) |
| Duration             | 130 minutes                         |
| Passing score        | 720 / 1000                          |
| Cost                 | $150 USD                            |
| Validity             | 3 years                             |

### Exam Domains & Weights

| Domain | Name                                  | Weight |
|--------|---------------------------------------|--------|
| 1      | Design Secure Architectures           | 30%    |
| 2      | Design Resilient Architectures        | 26%    |
| 3      | Design High-Performing Architectures  | 24%    |
| 4      | Design Cost-Optimized Architectures   | 20%    |

---

## Deliverables

All files are Markdown with consistent YAML-like frontmatter and structured headings so they can be programmatically parsed into JSON in the future.

### Directory Structure (Target)

```
Lab/
├── PLAN.md                          # ← This file
├── README.md                        # Quick-start navigation & study tips
│
├── 00-exam-overview/
│   └── exam-guide.md                # Domains, question types, strategy
│
├── 01-compute/
│   ├── _category.md                 # Category overview
│   ├── ec2.md
│   ├── lambda.md
│   ├── ecs.md
│   ├── eks.md
│   ├── fargate.md
│   ├── elastic-beanstalk.md
│   ├── auto-scaling.md
│   └── aws-batch.md
│
├── 02-storage/
│   ├── _category.md
│   ├── s3.md
│   ├── ebs.md
│   ├── efs.md
│   ├── fsx.md
│   ├── storage-gateway.md
│   ├── snow-family.md
│   └── aws-backup.md
│
├── 03-databases/
│   ├── _category.md
│   ├── rds.md
│   ├── aurora.md
│   ├── dynamodb.md
│   ├── elasticache.md
│   ├── redshift.md
│   ├── neptune.md
│   ├── documentdb.md
│   └── timestream.md
│
├── 04-networking/
│   ├── _category.md
│   ├── vpc.md
│   ├── elb.md
│   ├── route-53.md
│   ├── cloudfront.md
│   ├── api-gateway.md
│   ├── direct-connect.md
│   ├── transit-gateway.md
│   ├── global-accelerator.md
│   ├── vpn.md
│   └── privatelink.md
│
├── 05-security-identity/
│   ├── _category.md
│   ├── iam.md
│   ├── cognito.md
│   ├── organizations.md
│   ├── iam-identity-center.md
│   ├── kms.md
│   ├── cloudhsm.md
│   ├── waf.md
│   ├── shield.md
│   ├── guardduty.md
│   ├── inspector.md
│   ├── macie.md
│   ├── security-hub.md
│   ├── acm.md
│   ├── secrets-manager.md
│   └── parameter-store.md
│
├── 06-management-governance/
│   ├── _category.md
│   ├── cloudwatch.md
│   ├── cloudtrail.md
│   ├── aws-config.md
│   ├── systems-manager.md
│   ├── trusted-advisor.md
│   ├── control-tower.md
│   ├── cloudformation.md
│   ├── service-catalog.md
│   └── health-dashboard.md
│
├── 07-application-integration/
│   ├── _category.md
│   ├── sqs.md
│   ├── sns.md
│   ├── step-functions.md
│   ├── eventbridge.md
│   └── amazon-mq.md
│
├── 08-migration-transfer/
│   ├── _category.md
│   ├── dms.md
│   ├── datasync.md
│   ├── transfer-family.md
│   └── migration-hub.md
│
├── 09-analytics/
│   ├── _category.md
│   ├── athena.md
│   ├── kinesis.md
│   ├── emr.md
│   ├── glue.md
│   ├── quicksight.md
│   ├── lake-formation.md
│   └── opensearch.md
│
├── 10-developer-tools/
│   ├── _category.md
│   ├── codepipeline.md
│   ├── codebuild.md
│   ├── codedeploy.md
│   └── xray.md
│
├── 11-containers/
│   ├── _category.md
│   └── ecr.md
│
├── 12-front-end-web-mobile/
│   ├── _category.md
│   └── appsync.md
│
├── exams/
│   ├── exam-1.md                    # 65-question practice exam #1
│   ├── exam-1-answers.md            # Detailed answer explanations
│   ├── exam-2.md                    # 65-question practice exam #2
│   └── exam-2-answers.md            # Detailed answer explanations
│
└── appendix/
    ├── service-comparison-tables.md # Side-by-side comparisons
    ├── exam-domain-mapping.md       # Which services map to which domains
    └── acronyms-glossary.md         # Quick reference
```

---

## Service File Template

Every service file will follow this parsable structure:

```markdown
---
service: "<Official AWS Service Name>"
service_code: "<short-code>"       # e.g. "ec2", "s3"
category: "<Category Name>"        # e.g. "Compute", "Storage"
aws_url: "<docs URL>"
exam_weight: "<low | medium | high>"
---

# <Service Name>

## Overview
Brief 2-3 sentence summary of what the service does.

## Exam Relevance
- Key topics the exam tests on for this service.
- Common question patterns.

## Key Features
- Feature 1
- Feature 2

## Pros
- Pro 1
- Pro 2

## Cons
- Con 1
- Con 2

## Pricing Model
How the service is billed (on-demand, provisioned, per-request, etc.)

## Throughput & Limits
Notable quotas, throughput caps, or scaling characteristics.

## Synergies
| Partner Service | Integration Description |
|-----------------|------------------------|
| Service A       | How they work together |

## Exam Tips
- Tip 1
- Tip 2
```

---

## Practice Exam File Template

```markdown
---
exam_number: 1
total_questions: 65
time_limit_minutes: 130
passing_score: 720
---

# Practice Exam 1

## Question 1
<!-- domain: 1 | difficulty: medium | services: s3, cloudfront -->

A company wants to serve static content globally with low latency...

- A) Option A
- B) Option B
- C) Option C
- D) Option D

...repeated for 65 questions
```

Answer files follow the same numbering with detailed explanations per question.

---

## Execution Steps

Each step below is a discrete unit of work. Steps within the same phase can be executed in parallel.

### Phase 0 — Scaffolding
| Step | Task | Output |
|------|------|--------|
| 0.1  | Create all directories and placeholder `_category.md` files | Folder tree |
| 0.2  | Create `README.md` with navigation links and study tips | `README.md` |
| 0.3  | Create `00-exam-overview/exam-guide.md` | Exam strategy doc |

### Phase 1 — Core Services (High Exam Weight)
| Step | Task | Output |
|------|------|--------|
| 1.1  | Write all **Compute** service files (EC2, Lambda, ECS, EKS, Fargate, Elastic Beanstalk, Auto Scaling, Batch) | `01-compute/*.md` |
| 1.2  | Write all **Storage** service files (S3, EBS, EFS, FSx, Storage Gateway, Snow Family, Backup) | `02-storage/*.md` |
| 1.3  | Write all **Database** service files (RDS, Aurora, DynamoDB, ElastiCache, Redshift, Neptune, DocumentDB, Timestream) | `03-databases/*.md` |
| 1.4  | Write all **Networking** service files (VPC, ELB, Route 53, CloudFront, API Gateway, Direct Connect, Transit Gateway, Global Accelerator, VPN, PrivateLink) | `04-networking/*.md` |
| 1.5  | Write all **Security & Identity** service files (IAM, Cognito, Organizations, Identity Center, KMS, CloudHSM, WAF, Shield, GuardDuty, Inspector, Macie, Security Hub, ACM, Secrets Manager, Parameter Store) | `05-security-identity/*.md` |

### Phase 2 — Supporting Services
| Step | Task | Output |
|------|------|--------|
| 2.1  | Write all **Management & Governance** service files | `06-management-governance/*.md` |
| 2.2  | Write all **Application Integration** service files | `07-application-integration/*.md` |
| 2.3  | Write all **Migration & Transfer** service files | `08-migration-transfer/*.md` |
| 2.4  | Write all **Analytics** service files | `09-analytics/*.md` |
| 2.5  | Write all **Developer Tools** service files | `10-developer-tools/*.md` |
| 2.6  | Write all **Containers** + **Front-end** service files | `11-containers/*.md`, `12-front-end-web-mobile/*.md` |

### Phase 3 — Practice Exams
| Step | Task | Output |
|------|------|--------|
| 3.1  | Write Practice Exam 1 (65 questions covering all 4 domains proportionally) | `exams/exam-1.md` |
| 3.2  | Write Practice Exam 1 Answer Key with detailed explanations | `exams/exam-1-answers.md` |
| 3.3  | Write Practice Exam 2 (65 questions, different scenarios) | `exams/exam-2.md` |
| 3.4  | Write Practice Exam 2 Answer Key with detailed explanations | `exams/exam-2-answers.md` |

### Phase 4 — Appendix & Cross-References
| Step | Task | Output |
|------|------|--------|
| 4.1  | Build service comparison tables (e.g., EBS vs EFS vs S3, SQS vs SNS vs EventBridge) | `appendix/service-comparison-tables.md` |
| 4.2  | Map every service to its relevant exam domain(s) | `appendix/exam-domain-mapping.md` |
| 4.3  | Compile acronyms and glossary | `appendix/acronyms-glossary.md` |

### Phase 5 — Review & Polish
| Step | Task | Output |
|------|------|--------|
| 5.1  | Cross-check all service synergy tables for bidirectional consistency | All service files |
| 5.2  | Verify practice exam domain distribution matches SAA-C03 weights | Exam files |
| 5.3  | Final `README.md` update with completion status | `README.md` |

---

## Conventions

- **Filenames**: lowercase, hyphens, `.md` extension.
- **YAML frontmatter**: Every content file starts with `---` delimited metadata for future JSON parsing.
- **Internal links**: Use relative paths (`../02-storage/s3.md`) so the repo works offline.
- **Exam weight tags**: `low` = rarely tested, `medium` = appears regularly, `high` = expect multiple questions.
- **Question metadata**: HTML comments (`<!-- domain: X | difficulty: Y -->`) keep exams human-readable but machine-parsable.

---

## Status

| Phase | Status      |
|-------|-------------|
| 0     | Not started |
| 1     | Not started |
| 2     | Not started |
| 3     | Not started |
| 4     | Not started |
| 5     | Not started |
