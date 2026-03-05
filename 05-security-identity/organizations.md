---
service: "AWS Organizations"
service_code: "organizations"
category: "Security & Identity"
aws_url: "https://docs.aws.amazon.com/organizations/"
exam_weight: "medium"
---

# AWS Organizations

## Overview
AWS Organizations lets you centrally manage multiple AWS accounts. You can group accounts into Organizational Units (OUs), apply Service Control Policies (SCPs) for guardrails, and consolidate billing for cost management.

## Exam Relevance
- Multi-account architecture and governance.
- SCPs for restricting permissions organization-wide.
- Consolidated billing and Reserved Instance sharing.

## Key Features
- **Organizational Units (OUs)**: Hierarchical grouping of accounts.
- **Service Control Policies (SCPs)**: Permission guardrails applied to OUs or accounts.
- **Consolidated Billing**: Single payer with volume discounts across all accounts.
- **Reserved Instance / Savings Plans sharing**: RI benefits shared across linked accounts.
- **Account creation**: Create new accounts via API.
- **AWS service integrations**: CloudTrail, Config, GuardDuty, Security Hub, SSO — organization-wide.

## Pros
- Centralized governance for multi-account environments.
- SCPs enforce security guardrails across all accounts.
- Consolidated billing with volume discounts.
- RI/Savings Plan sharing reduces costs.

## Cons
- SCP management complexity grows with account count.
- SCPs don't grant permissions — only restrict.
- Root account (management account) is powerful — must be tightly secured.
- Moving accounts between OUs can have unintended SCP effects.

## Pricing Model
- **Free**. No charge for AWS Organizations itself.
- Consolidated billing may unlock volume discounts.

## Throughput & Limits

| Limit | Value |
|-------|-------|
| Accounts per organization | Unlimited (soft limit starts at 10) |
| SCPs per account | 5 |
| OU nesting depth | 5 levels |
| SCP size | 5,120 characters |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| IAM (SCPs) | Organization-wide permission guardrails |
| IAM Identity Center | SSO across all accounts |
| Control Tower | Automated multi-account governance |
| CloudTrail | Organization-wide trail |
| AWS Config | Organization-wide rules |
| GuardDuty | Delegated admin for org-wide threat detection |
| RAM | Share resources across accounts |

## Exam Tips
- **SCPs DO NOT grant permissions**. They only restrict what identity policies can allow.
- **Management account** is NOT affected by SCPs — always has full access.
- **FullAWSAccess** SCP is attached by default. Removing it denies everything.
- **Deny list strategy**: Keep FullAWSAccess, add SCPs with explicit denies.
- **Allow list strategy**: Remove FullAWSAccess, only allow specific services.
- **Consolidated billing** = all accounts under one bill. Volume discounts apply automatically.
- **RI sharing**: RIs purchased in one account can benefit other linked accounts.
- **Tag policies**: Standardize tag naming across the organization.
