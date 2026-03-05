---
service: "AWS Batch"
service_code: "aws-batch"
category: "Compute"
aws_url: "https://docs.aws.amazon.com/batch/"
exam_weight: "low"
---

# AWS Batch

## Overview
AWS Batch plans, schedules, and executes your batch computing workloads across EC2 (including Spot) and Fargate. You submit jobs, define compute requirements, and Batch handles queue management, instance provisioning, and job scheduling.

## Exam Relevance
- Appears in questions about batch processing at scale.
- Differentiate from Lambda (long-running jobs, large resource needs) and Step Functions (workflow orchestration).

## Key Features
- Job queues with priority-based scheduling.
- Managed or unmanaged compute environments (EC2 or Fargate).
- Automatic provisioning and scaling of compute resources.
- Array jobs for parallel processing.
- Job dependencies (DAG of jobs).
- Supports Docker containers.
- Spot Instance integration for cost optimization.

## Pros
- No job scheduler infrastructure to manage.
- Efficiently uses Spot Instances with automatic retries.
- Scales from a single job to hundreds of thousands.
- Supports multi-node parallel jobs for HPC.

## Cons
- Not real-time — designed for batch workloads with some scheduling latency.
- More complex setup than Lambda for simple tasks.
- Limited to containerized workloads.

## Pricing Model
- **No additional charge** for AWS Batch itself.
- Pay for the underlying EC2 or Fargate resources used.
- Spot instances can reduce cost significantly.

## Throughput & Limits
- Jobs can request up to hundreds of vCPUs and GBs of memory per job.
- Multi-node parallel jobs for tightly-coupled HPC workloads.
- Queue depth and concurrency are limited by service quotas and compute environment capacity.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| EC2 (Spot) | Cost-effective compute for batch jobs |
| Fargate | Serverless compute for batch jobs |
| S3 | Input/output data storage for jobs |
| CloudWatch | Job logs and metrics |
| Step Functions | Orchestrate Batch jobs in workflows |
| ECR | Container images for job definitions |

## Exam Tips
- **AWS Batch** = "batch processing", "HPC", "large-scale compute jobs."
- **Lambda** is better for short tasks (< 15 min). **Batch** for long-running or resource-intensive jobs.
- **Job queues** with priorities: critical jobs run before best-effort jobs.
- Batch manages Spot Instance interruptions with automatic retries.
- Multi-node parallel jobs support frameworks like MPI for HPC.
