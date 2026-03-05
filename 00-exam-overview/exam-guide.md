---
title: "SAA-C03 Exam Guide & Strategy"
category: "Exam Overview"
---

# SAA-C03 Exam Guide & Strategy

## Exam Details

| Attribute            | Detail                                                        |
|----------------------|---------------------------------------------------------------|
| Exam code            | SAA-C03                                                       |
| Format               | 65 questions (multiple choice & multiple response)            |
| Duration             | 130 minutes                                                   |
| Passing score        | 720 / 1000 (scaled scoring)                                   |
| Cost                 | $150 USD                                                      |
| Validity             | 3 years                                                       |
| Languages            | English, Japanese, Korean, Simplified Chinese, and others     |
| Testing              | Pearson VUE (test center or online proctored)                 |

## Exam Domains

| Domain | Name                                  | Weight | Approx Questions |
|--------|---------------------------------------|--------|------------------|
| 1      | Design Secure Architectures           | 30%    | ~20              |
| 2      | Design Resilient Architectures        | 26%    | ~17              |
| 3      | Design High-Performing Architectures  | 24%    | ~16              |
| 4      | Design Cost-Optimized Architectures   | 20%    | ~13              |

## Domain Breakdown

### Domain 1 — Design Secure Architectures (30%)

**What it covers:**
- Secure access to AWS resources (IAM policies, roles, federation)
- Secure workloads and applications (encryption at rest/in transit, VPC security)
- Data security controls (S3 bucket policies, KMS, Secrets Manager)

**Key services:** IAM, KMS, CloudHSM, WAF, Shield, GuardDuty, VPC (security groups, NACLs), ACM, Cognito, Organizations, SCPs

**Common question patterns:**
- "Which IAM policy type should be used to…"
- "How to encrypt data at rest for…"
- "Least privilege access for cross-account…"
- "How to prevent public access to…"

### Domain 2 — Design Resilient Architectures (26%)

**What it covers:**
- Scalable and loosely coupled architectures
- Highly available and fault-tolerant designs
- Disaster recovery strategies (backup/restore, pilot light, warm standby, multi-site active-active)

**Key services:** ELB, Auto Scaling, Route 53, S3 (Cross-Region Replication), RDS Multi-AZ, Aurora Global, SQS, SNS, DynamoDB Global Tables

**Common question patterns:**
- "Design a highly available architecture that…"
- "Which disaster recovery approach meets an RTO of…"
- "How to decouple components so that…"
- "Failover from primary to standby…"

### Domain 3 — Design High-Performing Architectures (24%)

**What it covers:**
- Selecting appropriate storage, compute, database, and networking solutions
- Performance optimization and caching strategies
- Data ingestion and transformation patterns

**Key services:** EC2 instance types, EBS volume types, S3 storage classes, CloudFront, ElastiCache, DynamoDB (DAX), Kinesis, Global Accelerator, Lambda

**Common question patterns:**
- "Which EBS volume type provides the highest IOPS for…"
- "How to reduce latency for global users…"
- "Which caching strategy for a read-heavy workload…"
- "How to process streaming data in real-time…"

### Domain 4 — Design Cost-Optimized Architectures (20%)

**What it covers:**
- Cost-effective compute, storage, database, and networking
- Right-sizing and purchasing options (Reserved, Savings Plans, Spot)
- Lifecycle policies and tiered storage

**Key services:** EC2 (Spot/Reserved/Savings Plans), S3 Lifecycle, S3 Glacier, Lambda (vs always-on), Aurora Serverless, DynamoDB on-demand, Trusted Advisor, Cost Explorer

**Common question patterns:**
- "Most cost-effective way to run a workload that…"
- "How to reduce storage costs for infrequently accessed…"
- "Spot vs Reserved vs On-Demand for…"
- "Which serverless option minimizes costs for variable traffic…"

## Question Types

### Multiple Choice (1 correct out of 4)
Most questions. Look for the **best** answer, not just a correct one.

### Multiple Response (2-3 correct out of 5-6)
The question will tell you how many to select. All must be correct for credit — no partial scoring.

## Test-Taking Strategy

1. **First pass (90 min):** Answer every question. Flag uncertain ones.
2. **Second pass (40 min):** Return to flagged questions with fresh eyes.
3. **Time math:** ~2 minutes per question. If stuck after 90 seconds, flag and move on.
4. **Elimination:** Discard obviously wrong answers first. Usually 2 are clearly wrong.
5. **Keywords matter:**
   - "Most cost-effective" → cheapest that meets requirements
   - "Least operational overhead" → managed/serverless
   - "Most resilient" → multi-AZ, multi-Region
   - "Highest performance" → provisioned IOPS, caching, edge locations
   - "Minimum changes" → don't re-architect if a small tweak works
6. **"Least privilege"** is always preferred for security questions.
7. **Read ALL options** before answering — the best answer is often C or D because people stop reading.

## What the Exam Does NOT Test

- AWS CLI syntax or SDK code
- Exact pricing numbers (but you must know relative costs)
- Service limits/quotas (exact numbers)
- Third-party tools or specific programming languages
- Account setup or billing console navigation
