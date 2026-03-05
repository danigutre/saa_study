---
service: "AWS Trusted Advisor"
service_code: "trusted-advisor"
category: "Management & Governance"
aws_url: "https://docs.aws.amazon.com/awssupport/latest/user/trusted-advisor.html"
exam_weight: "medium"
---

# AWS Trusted Advisor

## Overview
AWS Trusted Advisor provides real-time guidance to help you follow AWS best practices. It inspects your environment and recommends improvements across five categories: cost optimization, performance, security, fault tolerance, and service limits.

## Exam Relevance
- Best-practice recommendations.
- Free checks vs full checks (Business/Enterprise support).
- Cost optimization and security checks.

## Key Features

### Five Pillars
1. **Cost Optimization**: Idle instances, underutilized resources, unused EIPs.
2. **Performance**: Over-provisioned EBS, high-utilization instances.
3. **Security**: Open security groups, MFA on root, public S3 buckets, IAM use.
4. **Fault Tolerance**: EBS snapshots, Multi-AZ RDS, ASG health.
5. **Service Limits**: Usage vs limits for services.

### Free Checks (all support plans)
- S3 bucket permissions.
- Security groups — unrestricted ports.
- IAM use.
- MFA on root account.
- EBS public snapshots.
- RDS public snapshots.
- Service limits.

### Full Checks (Business/Enterprise support)
- All checks across 5 categories.
- EventBridge integration for automated actions.
- Programmatic API access.
- Weekly email summary.

## Pros
- Actionable best-practice recommendations.
- Free tier covers critical security checks.
- Easy to consume — visual dashboard.

## Cons
- Full checks require Business/Enterprise support plan.
- Recommendations are generic — not always applicable.
- Cannot remediate directly (advisory only).

## Pricing Model
- **Free checks**: Available to all accounts.
- **Full checks**: Require Business ($100/month min) or Enterprise ($15,000/month min) support.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| EventBridge | Trigger automation on Trusted Advisor checks |
| SNS | Notifications for check status changes |
| Organizations | Account-level recommendations |

## Exam Tips
- **"Best practice recommendations"** or **"optimize costs"** or **"check security"** = Trusted Advisor.
- **Free checks** focus on security and service limits.
- **Full checks** require **Business or Enterprise** support plan.
- **Two commonly tested free checks**: Open security groups (0.0.0.0/0) and MFA on root.
- Trusted Advisor is **advisory only** — it doesn't fix anything automatically.
- **Service Limits check** = see how close you are to hitting AWS service quotas.
