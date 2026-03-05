---
service: "AWS Config"
service_code: "aws-config"
category: "Management & Governance"
aws_url: "https://docs.aws.amazon.com/config/"
exam_weight: "medium"
---

# AWS Config

## Overview
AWS Config continuously records resource configurations and evaluates them against desired settings (rules). It provides a configuration history timeline and compliance dashboard showing whether resources meet your governance standards.

## Exam Relevance
- "Is this resource compliant?" = AWS Config.
- Configuration change tracking and compliance.
- Remediation actions for non-compliant resources.

## Key Features
- **Configuration Recorder**: Records resource configurations as configuration items.
- **Config Rules**: Evaluate resource compliance (AWS-managed or custom Lambda rules).
- **Conformance Packs**: Collections of Config rules and remediation actions.
- **Remediation**: Auto-remediate non-compliant resources using SSM Automation.
- **Configuration Timeline**: Historical view of resource changes.
- **Aggregator**: Multi-account, multi-region view.
- **Organization Rules**: Deploy rules across all accounts.

## Pros
- Continuous compliance monitoring.
- Historical record of all resource configuration changes.
- 350+ AWS-managed rules.
- Automated remediation for non-compliant resources.

## Cons
- Cost per rule evaluation and configuration item recorded.
- Not real-time — evaluation can have a delay.
- Custom rules require Lambda.
- Can be expensive at scale with many rules and resources.

## Pricing Model
- **Configuration items recorded**: $0.003 per item.
- **Config rule evaluations**: $0.001 per evaluation.
- **Conformance pack evaluations**: $0.001 per evaluation.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| S3 | Store configuration snapshots |
| SNS | Notify on configuration changes |
| SSM Automation | Auto-remediate non-compliant resources |
| CloudTrail | Config uses CloudTrail for change attribution |
| Security Hub | Config powers security compliance checks |
| Organizations | Organization-wide rules and aggregation |

## Exam Tips
- **"Is resource X compliant with rule Y?"** = AWS Config.
- **"Track configuration changes over time"** = AWS Config.
- **CloudTrail** = who did it. **Config** = what changed and is it compliant.
- **Config Rules examples**: "EBS volumes must be encrypted", "S3 buckets must not be public", "Security groups must not allow 0.0.0.0/0 on port 22."
- **Auto-remediation**: Config detects non-compliance → triggers SSM Automation document → fixes it.
- **Config is NOT a preventive tool** — it detects after the fact. For prevention, use SCPs or IAM policies.
- **Aggregator** = dashboard across accounts and regions.
