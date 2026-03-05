---
service: "Amazon SQS"
service_code: "sqs"
category: "Application Integration"
aws_url: "https://docs.aws.amazon.com/sqs/"
exam_weight: "high"
---

# Amazon SQS (Simple Queue Service)

## Overview
Amazon SQS is a fully managed message queuing service for decoupling application components. Producers send messages to a queue, consumers poll and process them. SQS guarantees at-least-once delivery (Standard) or exactly-once processing (FIFO).

## Exam Relevance
- Core decoupling pattern — appears in nearly every architecture question.
- Standard vs FIFO differences.
- Dead-letter queues, visibility timeout, long polling.

## Key Features
- **Standard Queue**: Unlimited throughput, at-least-once delivery, best-effort ordering.
- **FIFO Queue**: Exactly-once processing, strict ordering, 300 msgs/sec (3,000 with batching).
- **Visibility Timeout**: Message hidden from other consumers while being processed (default 30s, max 12h).
- **Long Polling**: Reduce empty responses and cost (wait up to 20s for messages).
- **Dead-Letter Queue (DLQ)**: Messages that fail processing after max retries go to DLQ.
- **Delay Queue**: Postpone message delivery (0s–15min).
- **Message retention**: 1 minute to 14 days (default 4 days).
- **Max message size**: 256 KB (use S3 + Extended Client for larger).
- **Encryption**: SSE-SQS or SSE-KMS at rest, TLS in transit.

## Pros
- Unlimited throughput (Standard).
- Fully managed, serverless.
- Decouples components for resiliency.
- Very cheap.

## Cons
- 256 KB message size limit.
- No real-time push — consumers must poll.
- FIFO throughput is limited.
- At-least-once delivery (Standard) means consumers must be idempotent.

## Pricing Model
- **Standard**: $0.40 per million requests (first million free/month).
- **FIFO**: $0.50 per million requests.
- **Data transfer**: Standard rates.

## Throughput & Limits
- **Standard**: Unlimited messages/sec.
- **FIFO**: 300 send/receive/delete operations/sec (3,000 with batching).
- **Max message size**: 256 KB.
- **Max retention**: 14 days.
- **Max inflight messages**: 120,000 (Standard), 20,000 (FIFO).

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| Lambda | Event source mapping — Lambda polls SQS |
| SNS | Fan-out pattern: SNS → multiple SQS queues |
| EC2/ECS | Consumer workers poll queue |
| Auto Scaling | Scale consumers based on queue depth (ApproximateNumberOfMessagesVisible) |
| S3 | Extended Client for messages > 256 KB |
| EventBridge | Dead-letter target |

## Exam Tips
- **"Decouple components"** or **"asynchronous processing"** = SQS.
- **Standard** = unlimited throughput, possible duplicates. **FIFO** = exactly-once, ordered.
- **Visibility Timeout** too short = message processed twice. Too long = slow retries.
- **Long Polling** = always preferred over short polling (saves cost and reduces empty responses).
- **DLQ** = "messages failing repeatedly" — investigate and reprocess later.
- **Auto Scaling by queue depth**: CloudWatch metric `ApproximateNumberOfMessagesVisible` → ASG policy.
- **Fan-out**: SNS topic → multiple SQS queues. Common exam pattern.
- **SQS + Lambda**: Lambda automatically scales consumers (up to 1,000 concurrent). Batch size configurable.
- FIFO queue names **must end in `.fifo`**.
