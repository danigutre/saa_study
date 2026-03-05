---
service: "Amazon Inspector"
service_code: "inspector"
category: "Security & Identity"
aws_url: "https://docs.aws.amazon.com/inspector/"
exam_weight: "low"
---

# Amazon Inspector

## Overview
Amazon Inspector automatically assesses workloads for software vulnerabilities and unintended network exposure. It scans EC2 instances, container images in ECR, and Lambda functions for known CVEs and network reachability issues.

## Exam Relevance
- Vulnerability scanning for EC2, ECR, and Lambda.
- Differentiate from GuardDuty (threat detection) and Macie (data discovery).

## Key Features
- Automated, continuous scanning.
- Scans EC2 instances (via SSM Agent), ECR container images, and Lambda functions.
- CVE-based vulnerability findings with severity scores.
- Network reachability analysis.
- Integration with Security Hub and EventBridge.

## Pros
- Automated — no manual assessments needed.
- Continuously scans new deployments and updated CVEs.
- Covers EC2, containers, and Lambda in one service.

## Cons
- Requires SSM Agent on EC2 for vulnerability scanning.
- Only detects known CVEs — no zero-day detection.
- Can generate many findings, requiring triage.

## Pricing Model
- Per EC2 instance scanned per month.
- Per container image scanned.
- Per Lambda function scanned.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| EC2 (SSM Agent) | Vulnerability scanning |
| ECR | Container image scanning |
| Lambda | Function code scanning |
| Security Hub | Centralize findings |
| EventBridge | Automated remediation workflows |

## Exam Tips
- **"Vulnerability scanning"** or **"CVE detection"** = Inspector.
- Inspector scans for **known vulnerabilities** (CVEs) and **network exposure**.
- **GuardDuty** = who is attacking. **Inspector** = what is vulnerable.
- Requires **SSM Agent** on EC2 instances for software vulnerability scanning.
