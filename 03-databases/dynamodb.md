---
service: "Amazon DynamoDB"
service_code: "dynamodb"
category: "Databases"
aws_url: "https://docs.aws.amazon.com/dynamodb/"
exam_weight: "high"
---

# Amazon DynamoDB

## Overview
Amazon DynamoDB is a fully managed, serverless NoSQL database that delivers single-digit millisecond performance at any scale. It supports key-value and document data models. DynamoDB handles capacity management, patching, and replication automatically.

## Exam Relevance
- Serverless, NoSQL, any-scale scenarios.
- Capacity modes: On-demand vs Provisioned.
- DynamoDB Streams for change data capture.
- Global Tables for multi-region active-active.
- DAX for microsecond caching.

## Key Features
- **Serverless**: No servers to provision or manage.
- **Capacity Modes**:
  - **On-Demand**: Pay per request. Auto-scales instantly. Good for unpredictable traffic.
  - **Provisioned**: Specify RCU/WCU. Auto Scaling available. Cheaper for predictable traffic.
- **DynamoDB Streams**: Ordered stream of item-level changes (inserts, updates, deletes). Triggers Lambda.
- **Global Tables**: Multi-region, active-active replication. Sub-second cross-region latency.
- **DAX (DynamoDB Accelerator)**: In-memory cache, microsecond reads. Fully managed.
- **TTL (Time to Live)**: Auto-delete expired items at no cost.
- **Point-in-Time Recovery (PITR)**: Continuous backups, restore to any second in last 35 days.
- **PartiQL**: SQL-compatible query language for DynamoDB.
- **Transactions**: ACID transactions across multiple items and tables.

## Pros
- True serverless — no capacity planning (On-Demand mode).
- Single-digit millisecond latency at any scale.
- Global Tables for multi-region active-active with automatic conflict resolution.
- Built-in encryption, backup, and streams.

## Cons
- **No joins** — must denormalize or use multiple queries.
- Complex querying: Only query by partition key + sort key or GSI/LSI.
- Hot partitions can throttle if access pattern is skewed.
- Max item size: 400 KB.
- Provisioned mode requires capacity planning or auto-scaling tuning.

## Pricing Model
- **On-Demand**: Per read/write request unit.
  - ~$1.25 per million write request units.
  - ~$0.25 per million read request units.
- **Provisioned**: Per RCU/WCU per hour.
  - Reserved Capacity available (1yr/3yr) for significant savings.
- **Storage**: ~$0.25 per GB/month.
- **DAX**: Per node-hour (instance-based).
- **Global Tables**: Per replicated write request unit.
- **Streams**: Per 100,000 read requests.

## Throughput & Limits

| Limit | Value |
|-------|-------|
| Max item size | 400 KB |
| Max partition throughput | 3,000 RCU / 1,000 WCU per partition |
| Global Secondary Indexes | 20 per table |
| Local Secondary Indexes | 5 per table (must be created at table creation) |
| On-Demand max throughput | 40,000 RCU / 40,000 WCU (soft limit) |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| Lambda | DynamoDB Streams triggers Lambda functions |
| DAX | In-memory microsecond cache layer |
| API Gateway | Direct DynamoDB integration (no Lambda needed) |
| S3 | Export DynamoDB table to S3 for analytics |
| Kinesis Data Streams | Alternative to DynamoDB Streams for higher throughput |
| CloudWatch | Table metrics, throttle alarms |
| IAM | Fine-grained access control (item-level, attribute-level) |
| Global Tables | Multi-region replication |

## Exam Tips
- **"Serverless database"** + **"any scale"** + **"key-value"** = DynamoDB.
- **On-Demand mode** = "unpredictable traffic", "auto-scale instantly."
- **Provisioned mode** = "predictable traffic", "cost savings."
- **DAX** = "microsecond reads", "read-heavy caching." DAX is DynamoDB-specific (not ElastiCache).
- **Global Tables** = "multi-region active-active", "low-latency global reads/writes."
- **DynamoDB Streams** = "react to changes", "trigger Lambda on insert/update/delete."
- **TTL** = auto-expire items. Free. Great for session data, temp records.
- **400 KB item limit**: If you need larger items, store in S3 and reference in DynamoDB.
- **GSI** = different partition key. **LSI** = same partition key, different sort key (created at table creation only).
- **Strongly consistent reads** cost 2x eventually consistent reads.
- **Transactions** cost 2x normal reads/writes (2 phases: prepare + commit).
