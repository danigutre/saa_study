---
service: "AWS Health Dashboard"
service_code: "health-dashboard"
category: "Management & Governance"
aws_url: "https://docs.aws.amazon.com/health/"
exam_weight: "low"
---

# AWS Health Dashboard

## Overview
The AWS Health Dashboard provides personalized information about AWS service health and how events affect your specific resources. It replaced the old "Service Health Dashboard" and "Personal Health Dashboard."

## Exam Relevance
- Awareness of AWS service events affecting your account.
- Event-driven automation with EventBridge.

## Key Features
- **Service Health**: General status of all AWS services across regions.
- **Your Account Health**: Events specific to your account (maintenance, outages, advisory).
- **EventBridge integration**: Automate responses to health events.
- **Organization Health**: Aggregate health events across all accounts.

## Pros
- Personalized, proactive notifications.
- Actionable — tells you exactly which resources are affected.
- Free.

## Cons
- Notification only — no remediation.
- Can't prevent AWS service events.

## Pricing Model
- **Free**.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| EventBridge | Trigger automation on health events |
| SNS | Notify teams of health events |
| Lambda | Automated remediation actions |
| Organizations | Org-wide health visibility |

## Exam Tips
- **"AWS service event affecting my resources"** = Health Dashboard.
- **EventBridge + Health** = "automatically respond when AWS has an event in your account."
- Know the difference: Service Health = global service status. Account Health = your specific resources.
