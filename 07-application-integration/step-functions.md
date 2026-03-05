---
service: "AWS Step Functions"
service_code: "step-functions"
category: "Application Integration"
aws_url: "https://docs.aws.amazon.com/step-functions/"
exam_weight: "medium"
---

# AWS Step Functions

## Overview
AWS Step Functions is a serverless orchestration service that coordinates multiple AWS services into workflows using visual state machines. Workflows are defined in Amazon States Language (ASL) — JSON-based.

## Exam Relevance
- Orchestrating multi-step workflows.
- Standard vs Express workflows.
- Error handling, retry, and parallel execution.

## Key Features
- **Standard Workflows**: Long-running (up to 1 year), exactly-once execution, full history.
- **Express Workflows**: Short-lived (up to 5 min), at-least-once, high throughput, lower cost.
- **States**: Task, Choice (branching), Parallel, Wait, Map (loop), Pass, Succeed, Fail.
- **Error Handling**: Built-in Retry and Catch for resilient workflows.
- **Service integrations**: Direct integration with 200+ AWS services.
- **Visual workflow editor**: Drag-and-drop in console.
- **Execution history**: Full audit trail (Standard).

## Pros
- Visual, easy-to-understand workflows.
- Built-in error handling and retry logic.
- Coordinates Lambda, ECS, SNS, SQS, DynamoDB, etc.
- Serverless — no infrastructure.

## Cons
- ASL is verbose.
- Express workflow limitations (no execution history).
- 256 KB max input/output per state.
- Cost adds up at high execution counts.

## Pricing Model
- **Standard**: $0.025 per 1,000 state transitions (first 4,000 free/month).
- **Express**: Per execution + duration ($0.00001667/GB-second).

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| Lambda | Most common task target |
| ECS/Fargate | Run container tasks in workflows |
| SNS/SQS | Messaging within workflows |
| DynamoDB | Read/write data |
| EventBridge | Trigger workflows on events |
| API Gateway | Start workflows from API calls |

## Exam Tips
- **"Orchestrate" or "coordinate multiple services"** = Step Functions.
- **Standard** = long-running, exactly-once. **Express** = high-volume, short-lived.
- **Choice state** = if/else branching. **Map state** = loop over items. **Parallel** = run states concurrently.
- Prefer Step Functions over chaining Lambda functions directly (better error handling, visibility).
- **Wait state** = pause workflow for a time — no compute cost.
