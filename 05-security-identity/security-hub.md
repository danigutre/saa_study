---
service: "AWS Security Hub"
service_code: "security-hub"
category: "Security & Identity"
aws_url: "https://docs.aws.amazon.com/securityhub/"
exam_weight: "low"
---

# AWS Security Hub

## Overview
AWS Security Hub provides a comprehensive view of your security posture by aggregating findings from GuardDuty, Inspector, Macie, Firewall Manager, and third-party tools. It runs automated compliance checks against standards like CIS and PCI DSS.

## Exam Relevance
- Centralized security findings dashboard.
- Compliance checks (CIS AWS Foundations Benchmark).

## Key Features
- Aggregates findings from multiple security services.
- Automated compliance checks (CIS, PCI DSS, AWS Foundational Security Best Practices).
- Custom insights and finding filters.
- Cross-account aggregation via Organizations.
- Integration with EventBridge for automated remediation.

## Pros
- Single-pane-of-glass for all security findings.
- Automated compliance scoring.
- Cross-account and cross-region aggregation.

## Cons
- Requires enabling the source services (GuardDuty, Inspector, etc.).
- Finding volume can be overwhelming without proper filtering.
- Pricing based on finding count.

## Pricing Model
- Per finding ingested and compliance check.
- First 10,000 findings/month free.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| GuardDuty | Sends threat findings to Security Hub |
| Inspector | Sends vulnerability findings |
| Macie | Sends sensitive data findings |
| Config | Powers compliance checks |
| EventBridge | Automated remediation |
| Organizations | Org-wide aggregation |

## Exam Tips
- **"Centralized security findings"** or **"compliance dashboard"** = Security Hub.
- Security Hub is the **aggregator** — it doesn't generate its own findings (mostly).
- Must **enable** source services (GuardDuty, Inspector, etc.) separately.
- **AWS Config** must be enabled for Security Hub compliance checks to work.
