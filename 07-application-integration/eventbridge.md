---
service: "Amazon EventBridge"
service_code: "eventbridge"
category: "Application Integration"
aws_url: "https://docs.aws.amazon.com/eventbridge/"
exam_weight: "medium"
---

# Amazon EventBridge

## Overview
Amazon EventBridge is a serverless event bus that connects applications using events from AWS services, SaaS apps, and custom sources. It routes events to targets based on rules. EventBridge is the evolution of CloudWatch Events.

## Exam Relevance
- Event-driven architecture.
- Scheduling (cron/rate expressions).
- Cross-account and cross-region event routing.

## Key Features
- **Event Bus**: Default (AWS events), custom (your apps), and partner (SaaS).
- **Rules**: Match incoming events to targets using event patterns or schedules.
- **Targets**: Lambda, SQS, SNS, Step Functions, Kinesis, ECS, API Gateway, CodePipeline, SSM, and more.
- **Schema Registry**: Discover and store event schemas. Code bindings for Java, Python, TypeScript.
- **Archive & Replay**: Store events and replay them for debugging or reprocessing.
- **Pipes**: Point-to-point integrations with filtering and enrichment.
- **Scheduler**: Cron and rate-based scheduling (one-time or recurring).

## Pros
- True event-driven, serverless architecture.
- Scales automatically.
- Cross-account and cross-region routing.
- Rich filtering with event patterns.

## Cons
- ~0.5s latency (not real-time).
- Max 5 targets per rule.
- Event size limit: 256 KB.
- Complex pattern matching syntax.

## Pricing Model
- **Custom events**: $1 per million published.
- **AWS service events**: Free.
- **Third-party/SaaS events**: $1 per million.
- **Archive**: $0.023/GB stored.
- **Schema discovery**: Free.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| Lambda | Most common event target |
| CloudTrail | Forward API calls as events |
| Health Dashboard | React to AWS health events |
| Step Functions | Trigger workflows on events |
| SQS/SNS | Route events to queues/topics |
| S3 | S3 events via EventBridge (replaces S3 notifications) |

## Exam Tips
- **"Event-driven"** or **"react to AWS events"** or **"schedule"** = EventBridge.
- **EventBridge** is the **successor to CloudWatch Events** (same API under the hood).
- **Schedule expressions**: `rate(5 minutes)` or `cron(0 12 * * ? *)`.
- **Archive & Replay** = reprocess events after fixing a bug. Exam loves this.
- **Cross-account delivery**: Send events from one account's bus to another account's bus.
- S3 events via EventBridge offer **more filtering options** than S3 Event Notifications.
