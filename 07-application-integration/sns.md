---
service: "Amazon SNS"
service_code: "sns"
category: "Application Integration"
aws_url: "https://docs.aws.amazon.com/sns/"
exam_weight: "high"
---

# Amazon SNS (Simple Notification Service)

## Overview
Amazon SNS is a fully managed pub/sub messaging service. Publishers send messages to topics, and all subscribers to that topic receive the message. Subscribers can be SQS queues, Lambda functions, HTTP endpoints, email, SMS, or mobile push.

## Exam Relevance
- Pub/sub pattern — one message to many consumers.
- Fan-out architecture (SNS + SQS).
- Alarm notifications from CloudWatch.

## Key Features
- **Topics**: Standard (high throughput, at-least-once) and FIFO (ordered, exactly-once, SQS FIFO only).
- **Subscribers**: SQS, Lambda, HTTP(S), Email, SMS, mobile push, Kinesis Firehose.
- **Message filtering**: Subscriber-side filter policies to receive only relevant messages.
- **Fan-out**: Publish once, deliver to all subscribers.
- **Encryption**: SSE-KMS at rest, TLS in transit.
- **Message attributes**: Metadata key-value pairs.
- **FIFO Topics**: Ordered, deduplicated messages (only SQS FIFO subscriptions).

## Pros
- Instant push delivery to multiple endpoints.
- Many subscriber types.
- Message filtering reduces downstream processing.
- Serverless, fully managed.

## Cons
- Messages not persisted — if subscriber is unavailable, message is lost (unless subscriber is SQS).
- 256 KB max message size.
- FIFO topics only support SQS FIFO subscribers.
- SMS costs vary by country.

## Pricing Model
- **Publishes**: $0.50 per million (first million free).
- **Deliveries**: Free to SQS and Lambda. $0.06/100K HTTP. $2/100K email. SMS varies.
- **Data transfer**: Standard rates.

## Throughput & Limits
- **Standard Topics**: Unlimited publishes/sec.
- **FIFO Topics**: 300 publishes/sec (3,000 with batching).
- **Max message size**: 256 KB.
- **Subscriptions per topic**: 12.5 million.
- **Topics per account**: 100,000.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| SQS | Fan-out: SNS → multiple SQS queues |
| Lambda | Invoke functions on publish |
| CloudWatch | Alarm actions send to SNS |
| S3 | S3 event notifications to SNS |
| EventBridge | Alternative event routing |
| Kinesis Firehose | Stream messages to S3/Redshift |

## Exam Tips
- **"Notify multiple consumers"** or **"fan-out"** = SNS.
- **SNS + SQS fan-out**: SNS topic publishes to multiple SQS queues for parallel processing.
- **SNS** = push. **SQS** = pull. Different use cases.
- **Message filtering**: Subscriber filter policies reduce processing. Only get relevant messages.
- **FIFO topics** pair with **FIFO queues** only.
- **SNS cannot retry** failed deliveries to HTTP endpoints indefinitely (use SQS as the subscriber for durability).
- **CloudWatch Alarms** → SNS → Email/Lambda = common notification pattern.
