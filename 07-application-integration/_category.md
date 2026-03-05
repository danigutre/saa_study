---
category: "Application Integration"
category_code: "07-application-integration"
---

# Application Integration Services

These services decouple application components, enabling asynchronous communication, event-driven architectures, and workflow orchestration.

## Services in This Category

| Service | Exam Weight | Primary Use Case |
|---------|-------------|------------------|
| [SQS](sqs.md) | High | Message queuing |
| [SNS](sns.md) | High | Pub/sub notifications |
| [Step Functions](step-functions.md) | Medium | Workflow orchestration |
| [EventBridge](eventbridge.md) | Medium | Event bus for event-driven architectures |
| [Amazon MQ](amazon-mq.md) | Low | Managed message broker (ActiveMQ/RabbitMQ) |

## Key Pattern: Decoupling

The exam loves asking about decoupling components. The pattern is:

```
Producer → SQS Queue → Consumer (Auto Scaling Group)
```

This lets the producer and consumer scale independently and handles traffic spikes gracefully.

## Exam Tips

- **SQS** = point-to-point. **SNS** = fan-out (one message to many subscribers).
- **SQS + SNS** (fanout pattern) = SNS topic pushes to multiple SQS queues.
- **Step Functions** when you need to orchestrate multiple Lambda functions or services.
- **EventBridge** when you need rules to route events from AWS services or custom apps.
- **Amazon MQ** only when migrating existing apps that use JMS, AMQP, MQTT — otherwise prefer SQS/SNS.
