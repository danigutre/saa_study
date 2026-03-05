---
service: "AWS Lambda"
service_code: "lambda"
category: "Compute"
aws_url: "https://docs.aws.amazon.com/lambda/"
exam_weight: "high"
---

# AWS Lambda

## Overview
AWS Lambda runs code in response to events without provisioning or managing servers. You upload your code, define a trigger, and AWS handles everything else — scaling, patching, and availability. Lambda is the cornerstone of serverless architecture on AWS.

## Exam Relevance
- Key service for "least operational overhead" and "serverless" scenarios.
- Questions cover triggers, execution limits, concurrency, and integration patterns.
- Appears in all 4 domains — security (execution role), resilience (retries), performance (memory/timeout), cost (pay-per-invocation).

## Key Features
- Supports Python, Node.js, Java, .NET, Go, Ruby, and custom runtimes.
- Event-driven: triggered by S3, API Gateway, SQS, SNS, DynamoDB Streams, EventBridge, Kinesis, ALB, and many more.
- Automatic scaling — concurrent executions scale with demand.
- Provisioned Concurrency — pre-warm functions to eliminate cold starts.
- Lambda@Edge and CloudFront Functions for edge compute.
- Lambda Layers for shared code/dependencies.
- Ephemeral storage: /tmp up to 10 GB.
- Supports container images up to 10 GB.

## Pros
- Zero server management.
- Pay only for what you use (per-millisecond billing).
- Scales automatically from 0 to thousands of concurrent executions.
- Tight integration with 200+ AWS services.

## Cons
- 15-minute maximum execution time — not for long-running tasks.
- Cold starts can add latency (especially Java/.NET).
- Limited compute resources (up to 10 GB RAM, 6 vCPUs).
- Stateless — must use external storage for persistence.
- Debugging and local testing is more complex than EC2.

## Pricing Model
- **Requests**: $0.20 per 1 million requests.
- **Duration**: Billed per ms based on memory allocated. $0.0000166667/GB-second.
- **Free tier**: 1 million requests + 400,000 GB-seconds per month (perpetual).
- **Provisioned Concurrency**: Charged for keeping instances warm even without invocations.

## Throughput & Limits

| Limit | Value |
|-------|-------|
| Timeout | 15 minutes (900 seconds) |
| Memory | 128 MB to 10,240 MB |
| vCPUs | Scales proportionally with memory (6 vCPU at 10 GB) |
| Deployment package | 50 MB zipped / 250 MB unzipped (or 10 GB container image) |
| /tmp storage | 512 MB to 10,240 MB |
| Concurrent executions | 1,000 per region (soft limit, can be increased) |
| Burst concurrency | 500–3,000 (region dependent) |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| API Gateway | REST/HTTP API triggers Lambda functions |
| S3 | S3 events trigger Lambda (e.g., image processing) |
| DynamoDB Streams | Process DynamoDB changes in real-time |
| SQS | Lambda polls SQS queue for messages |
| SNS | SNS pushes notifications to Lambda |
| Step Functions | Orchestrate multiple Lambda functions |
| EventBridge | Route events to Lambda based on rules |
| CloudWatch | Logs, metrics, and alarms for Lambda functions |
| CloudFront | Lambda@Edge for request/response manipulation |

## Exam Tips
- **15 min timeout**: If the scenario needs longer processing, use EC2, ECS, or Step Functions + Lambda.
- **Cold starts**: Mention of "consistent low latency" + Lambda → consider Provisioned Concurrency.
- **Lambda + SQS**: Lambda polls the queue. Batch size configurable. Failed messages go to DLQ.
- **Lambda + API Gateway**: The standard serverless API pattern.
- **Lambda execution role**: The IAM role that Lambda assumes to access other AWS services.
- **Resource-based policy**: Controls who/what can invoke the function.
- **VPC-attached Lambda**: Can access private resources but needs a NAT Gateway for internet access.
- **Lambda@Edge** vs **CloudFront Functions**: Edge = more power (5 sec timeout, network access), CF Functions = lightweight (< 1 ms, no network).
- **Concurrency**: Reserved concurrency = guaranteed + throttle cap. Provisioned concurrency = pre-warmed.
