---
service: "Amazon MQ"
service_code: "amazon-mq"
category: "Application Integration"
aws_url: "https://docs.aws.amazon.com/amazon-mq/"
exam_weight: "low"
---

# Amazon MQ

## Overview
Amazon MQ is a managed message broker service for Apache ActiveMQ and RabbitMQ. It's designed for migrating existing applications that use standard messaging protocols (AMQP, STOMP, MQTT, OpenWire) to the cloud without rewriting code.

## Exam Relevance
- Migration of existing message broker applications.
- When SQS/SNS won't work (protocol compatibility).

## Key Features
- **Engines**: Apache ActiveMQ Classic and RabbitMQ.
- **Protocols**: AMQP 1.0, STOMP, MQTT, OpenWire, WebSocket.
- **Active/Standby**: Multi-AZ deployment for high availability.
- **Runs on dedicated EC2 instances** (not serverless like SQS/SNS).

## Pros
- Protocol compatibility with on-premises brokers.
- Minimal code changes for migration.
- Managed — patching, backups handled by AWS.

## Cons
- Not serverless — provisioned capacity, broker instances.
- Lower throughput than SQS/SNS.
- More expensive than SQS/SNS.
- More operational complexity.

## Pricing Model
- **Instance hours**: Per broker instance (e.g., mq.m5.large).
- **Storage**: Per GB/month.
- **Data transfer**: Standard rates.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| VPC | Broker runs inside a VPC |
| EFS | Shared storage (ActiveMQ) |
| CloudWatch | Broker metrics and alarms |

## Exam Tips
- **"Migrate existing message broker"** or **"MQTT/AMQP/STOMP"** = Amazon MQ.
- **New cloud-native app** → Use SQS/SNS. **Migrating existing app** with messaging protocols → Amazon MQ.
- Amazon MQ is **not serverless** — it runs on provisioned broker instances.
- For the exam: if the question mentions industry-standard protocols or lift-and-shift messaging, it's Amazon MQ.
