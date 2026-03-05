---
service: "Amazon OpenSearch Service"
service_code: "opensearch"
category: "Analytics"
aws_url: "https://docs.aws.amazon.com/opensearch-service/"
exam_weight: "low"
---

# Amazon OpenSearch Service

## Overview
Amazon OpenSearch Service (successor to Amazon Elasticsearch Service) is a managed search and analytics engine. It's used for full-text search, log analytics, application monitoring, and clickstream analysis.

## Exam Relevance
- Log analytics and search.
- Kibana / OpenSearch Dashboards.
- ELK-stack alternative.

## Key Features
- **Search**: Full-text search, fuzzy matching, auto-complete.
- **Analytics**: Aggregation queries, anomaly detection.
- **OpenSearch Dashboards**: Visualization (successor to Kibana).
- **Serverless**: Auto-scaling option, no cluster management.
- **Multi-AZ**: Up to 3 AZs for high availability.
- **Encryption**: At rest (KMS) and in transit (TLS).
- **Fine-grained access control**: Document-level and field-level security.

## Pros
- Powerful search and log analytics.
- OpenSearch Dashboards for visualization.
- Serverless option eliminates cluster sizing.
- Real-time analytics.

## Cons
- Cluster sizing and management (non-serverless).
- Cost scales with data volume and instance count.
- Not a primary database — complement to other stores.

## Pricing Model
- **Managed**: Per instance-hour + EBS storage + data transfer.
- **Serverless**: Per OCU-hour ($0.24/OCU-hour) + data indexed ($0.24/GB) + data stored ($0.024/GB/month).

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| Kinesis Firehose | Stream data to OpenSearch |
| Lambda | Index data from DynamoDB/S3 changes |
| CloudWatch | Forward logs for analysis |
| S3 | UltraWarm/Cold storage tier |
| Cognito | Dashboard authentication |

## Exam Tips
- **"Search" or "log analytics" or "ELK"** = OpenSearch.
- **Kinesis Firehose → OpenSearch** = common log analytics pipeline.
- OpenSearch is a **complement** to other databases (e.g., DynamoDB for CRUD, OpenSearch for search).
- **Cognito** for dashboard authentication is a common exam point.
- Formerly called **Amazon Elasticsearch Service** — same thing, new name.
