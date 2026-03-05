---
service: "AWS Systems Manager"
service_code: "systems-manager"
category: "Management & Governance"
aws_url: "https://docs.aws.amazon.com/systems-manager/"
exam_weight: "medium"
---

# AWS Systems Manager (SSM)

## Overview
AWS Systems Manager provides operational management tools for EC2 instances and on-premises servers. It's a suite of capabilities including Run Command, Patch Manager, Session Manager, Parameter Store, and more. Requires the SSM Agent (pre-installed on Amazon Linux and Windows AMIs).

## Exam Relevance
- Patch management and operational automation.
- Session Manager as a bastion host replacement.
- Parameter Store (covered separately in Security).
- Run Command for remote execution.

## Key Features
- **Run Command**: Execute scripts/commands on managed instances remotely (no SSH needed).
- **Patch Manager**: Automate OS and application patching.
- **Session Manager**: Browser-based shell access — no SSH keys, no bastion host, no open ports.
- **Parameter Store**: Hierarchical config/secret storage (see Security section).
- **State Manager**: Maintain desired state configuration.
- **Automation**: Runbooks for automated workflows (start/stop instances, create AMIs).
- **Inventory**: Collect metadata about instances (OS, apps, network config).
- **OpsCenter**: Centralized operational issue tracking.
- **Maintenance Windows**: Schedule patching and automation during defined windows.

## Pros
- Replaces bastion hosts (Session Manager).
- No SSH keys needed — uses IAM for access.
- Centralized patch management with compliance reporting.
- Free for most capabilities on EC2 instances.

## Cons
- Requires SSM Agent (must be installed and running).
- On-premises servers need hybrid activation.
- Complex feature set — many overlapping capabilities.

## Pricing Model
- **Most features**: Free for EC2 instances (Run Command, Patch Manager, Session Manager, Inventory).
- **Advanced Parameter Store**: $0.05/parameter/month.
- **OpsCenter OpsItems**: Per OpsItem created.
- **On-premises management**: Per advanced instance activated.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| EC2 | Primary managed target (via SSM Agent) |
| IAM | Controls who can run commands / sessions |
| CloudWatch | Logs and metrics from SSM activities |
| S3 | Output logs from Run Command / Session Manager |
| EventBridge | Trigger automation runbooks |
| Config | SSM Automation for auto-remediation |
| KMS | Parameter Store SecureString encryption |

## Exam Tips
- **"Patch management"** = SSM Patch Manager.
- **"Remote access without SSH/bastion"** = SSM Session Manager.
- **"Run a script on 100 instances"** = SSM Run Command.
- **Session Manager** logs sessions to S3/CloudWatch — full audit trail.
- **Patch Manager** uses **patch baselines** to define which patches to apply and **maintenance windows** for scheduling.
- SSM Agent is **pre-installed** on Amazon Linux 2, Ubuntu, and Windows Server AMIs.
- Instance must have **IAM role** with `AmazonSSMManagedInstanceCore` policy for SSM to work.
