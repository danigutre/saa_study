---
service: "Amazon EMR"
service_code: "emr"
category: "Analytics"
aws_url: "https://docs.aws.amazon.com/emr/"
exam_weight: "low"
---

# Amazon EMR (Elastic MapReduce)

## Overview
Amazon EMR is a managed big data platform for processing large datasets using open-source frameworks like Apache Spark, Hadoop, Hive, HBase, Flink, and Presto. EMR runs on EC2, EKS, or serverless (EMR Serverless).

## Exam Relevance
- Big data processing (Spark, Hadoop).
- ETL at scale.
- Data lake processing on S3.

## Key Features
- **Frameworks**: Spark, Hadoop, Hive, HBase, Flink, Presto, and more.
- **Cluster types**: Persistent (long-running) or transient (spin up, process, terminate).
- **Deployment**: EC2, EKS, or Serverless.
- **EMRFS**: Direct S3 access as a file system (no HDFS needed).
- **Spot Instances**: Use for task nodes to reduce cost.

## Pros
- Massively scalable big data processing.
- Cost-optimized with Spot Instances and transient clusters.
- Open-source — avoid vendor lock-in.
- EMRFS for S3 integration.

## Cons
- Operational complexity for cluster management.
- Requires big data expertise.
- EC2 clusters incur costs even when idle.

## Pricing Model
- **EC2**: EMR charge per instance-hour (on top of EC2 cost). Varies by instance type.
- **EKS**: Per vCPU/hour + memory/hour.
- **Serverless**: Per vCPU/hour + memory-hour + storage/hour.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| S3 | EMRFS — process data directly in S3 |
| EC2 | Cluster instances (Master, Core, Task nodes) |
| Glue | Shared Data Catalog |
| Lake Formation | Fine-grained access for S3 data |
| CloudWatch | Cluster monitoring |

## Exam Tips
- **"Big data" or "Spark/Hadoop"** = EMR.
- **Transient clusters** = cost-effective: launch, process, terminate.
- **Spot Instances** for Task nodes (compute-only, no HDFS data loss risk).
- **EMRFS** = read/write directly to S3 (no need to copy data to HDFS).
- **EMR vs Glue**: EMR = more control, open-source frameworks. Glue = simpler, serverless ETL.
