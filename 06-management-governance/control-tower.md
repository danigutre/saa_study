---
service: "AWS Control Tower"
service_code: "control-tower"
category: "Management & Governance"
aws_url: "https://docs.aws.amazon.com/controltower/"
exam_weight: "low"
---

# AWS Control Tower

## Overview
AWS Control Tower provides an automated, managed way to set up and govern a secure, multi-account AWS environment based on best practices. It builds on Organizations, SCPs, Config, and CloudTrail to create a "landing zone."

## Exam Relevance
- Automated multi-account governance.
- Guardrails (preventive and detective).
- Landing zone concept.

## Key Features
- **Landing Zone**: Pre-configured multi-account environment with best practices.
- **Account Factory**: Automated account provisioning (configurable templates).
- **Guardrails**: Preventive (SCPs) and Detective (Config rules).
- Built on AWS Organizations, Config, CloudTrail, and IAM Identity Center.
- Dashboard for compliance visibility.

## Pros
- Fastest way to set up multi-account governance.
- Pre-built guardrails based on AWS best practices.
- Automated account creation with Account Factory.

## Cons
- Opinionated — may conflict with existing configurations.
- Limited customization for complex organizations.
- Can be difficult to retrofit onto existing accounts.

## Pricing Model
- **No additional charge** for Control Tower itself.
- Pay for Config rules, CloudTrail logs, and other underlying services.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| Organizations | Multi-account structure |
| Config | Detective guardrails |
| SCPs | Preventive guardrails |
| IAM Identity Center | SSO for provisioned accounts |
| CloudTrail | Organization-wide audit trail |
| Service Catalog | Account Factory templates |

## Exam Tips
- **"Automated multi-account setup"** or **"landing zone"** = Control Tower.
- **Guardrails**: Preventive = SCPs (block actions). Detective = Config rules (detect violations).
- Control Tower does NOT replace Organizations — it **builds on top of it**.
- **Account Factory** = automated, standardized account creation.
