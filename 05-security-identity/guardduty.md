---
service: "Amazon GuardDuty"
service_code: "guardduty"
category: "Security & Identity"
aws_url: "https://docs.aws.amazon.com/guardduty/"
exam_weight: "medium"
---

# Amazon GuardDuty

## Overview
Amazon GuardDuty is an intelligent threat detection service that continuously monitors your AWS environment for malicious activity and unauthorized behavior. It analyzes CloudTrail logs, VPC Flow Logs, and DNS logs using machine learning.

## Exam Relevance
- Threat detection and security monitoring.
- Differentiate from Inspector (vulnerability scanning), Macie (data discovery), and Security Hub (aggregation).

## Key Features
- **Automated threat detection** using ML, anomaly detection, and threat intelligence.
- **Data sources**: CloudTrail Management Events, CloudTrail S3 Data Events, VPC Flow Logs, DNS Logs, EKS Audit Logs, RDS Login Activity, Lambda Network Activity.
- **Findings** categorized by severity (Low, Medium, High).
- **Organization-wide** deployment via delegated administrator.
- **Malware protection**: Scan EBS volumes for malware.
- **Integration with EventBridge** for automated remediation.

## Pros
- No infrastructure to deploy — one-click enable.
- Continuously learns normal behavior and detects anomalies.
- Organization-wide visibility.
- 30-day free trial.

## Cons
- Can generate false positives.
- No prevention — detection only (must integrate with other services for remediation).
- Cost scales with data volume analyzed.

## Pricing Model
- Per million CloudTrail events analyzed.
- Per GB of VPC Flow Logs and DNS Logs analyzed.
- 30-day free trial.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| EventBridge | Trigger automated remediation on findings |
| Lambda | Automated response actions |
| Security Hub | Aggregate findings centrally |
| SNS | Notify security team of findings |
| Organizations | Org-wide GuardDuty management |
| CloudTrail | Primary data source |

## Exam Tips
- **"Threat detection"** or **"detect malicious activity"** = GuardDuty.
- **"Cryptocurrency mining detection"** = GuardDuty.
- GuardDuty **detects**, but doesn't **prevent**. For prevention, combine with Lambda/EventBridge for remediation (e.g., modify security group, disable access key).
- **GuardDuty vs Inspector**: GuardDuty = threat detection (looking for bad actors). Inspector = vulnerability scanning (looking for weaknesses).
- **GuardDuty vs Macie**: GuardDuty = threats. Macie = sensitive data in S3.
- Enable in **all regions** — threats can come from any region.
