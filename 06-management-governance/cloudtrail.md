---
service: "AWS CloudTrail"
service_code: "cloudtrail"
category: "Management & Governance"
aws_url: "https://docs.aws.amazon.com/cloudtrail/"
exam_weight: "high"
---

# AWS CloudTrail

## Overview
AWS CloudTrail records all API calls made in your AWS account — who did what, when, and from where. It provides a complete audit trail of actions taken through the Console, CLI, SDKs, and other services. CloudTrail is essential for governance, compliance, and security forensics.

## Exam Relevance
- "Who did this?" = CloudTrail.
- Audit trail for compliance and security.
- Event types: Management Events vs Data Events vs Insights Events.

## Key Features
- **Management Events**: Control plane operations (create/delete/modify resources). Logged by default.
- **Data Events**: Data plane operations (S3 GetObject, Lambda Invoke). Not logged by default (high volume).
- **Insights Events**: Detect unusual API activity patterns.
- **Trail**: Configuration that delivers events to S3 (and optionally CloudWatch Logs).
- **Organization Trail**: One trail for all accounts in an Organization.
- **Event History**: Last 90 days of management events, free, in console.
- **CloudTrail Lake**: SQL-based query engine for trail data.
- **Log file integrity validation**: SHA-256 hash to detect tampering.

## Pros
- Complete API audit trail for every action.
- Enabled by default (90-day event history).
- Organization-wide trail for multi-account auditing.
- Log integrity validation for compliance.

## Cons
- Data Events are verbose and expensive at scale.
- 90-day limit for free event history (need a trail for longer retention).
- Delivery to S3 can have ~15-minute delay.
- CloudTrail Lake is relatively expensive.

## Pricing Model
- **Event History**: Free (90 days, management events only).
- **First trail (management events)**: Free.
- **Additional trails**: $2 per 100,000 management events.
- **Data Events**: $0.10 per 100,000 events.
- **Insights Events**: $0.35 per 100,000 events analyzed.
- **S3 storage**: Standard S3 pricing for stored logs.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| S3 | Store CloudTrail logs durably |
| CloudWatch Logs | Stream events for real-time alerting |
| EventBridge | Trigger automated responses to API calls |
| Athena | Query CloudTrail logs in S3 with SQL |
| KMS | Encrypt log files |
| Organizations | Organization-wide trail |
| Lambda | Automated remediation on specific API calls |

## Exam Tips
- **CloudTrail** = "audit", "who did what", "API call logging", "compliance."
- **CloudTrail vs CloudWatch**: Trail = API audit. Watch = metrics and performance.
- **Management Events** are free (first trail). **Data Events** (S3, Lambda) cost money.
- **Event History** gives 90 days without creating a trail. For longer retention → create a trail delivering to S3.
- **Log file integrity validation** ensures logs haven't been tampered with — important for compliance.
- **Organization Trail** = single trail covers all member accounts.
- **Athena integration** = query CloudTrail logs with SQL. Common exam scenario: "find who deleted resource X."
- **Real-time alerts**: CloudTrail → CloudWatch Logs → Metric Filter → Alarm → SNS.
- **S3 + SSE-KMS** = encrypt CloudTrail logs. Add bucket policy to prevent deletion.
