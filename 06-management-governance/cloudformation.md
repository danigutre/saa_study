---
service: "AWS CloudFormation"
service_code: "cloudformation"
category: "Management & Governance"
aws_url: "https://docs.aws.amazon.com/cloudformation/"
exam_weight: "medium"
---

# AWS CloudFormation

## Overview
AWS CloudFormation is an Infrastructure as Code (IaC) service. You define your infrastructure in JSON or YAML templates, and CloudFormation provisions and manages the resources as a stack. Changes are handled through stack updates with change sets.

## Exam Relevance
- "Automate infrastructure deployment" = CloudFormation.
- IaC, repeatable deployments, drift detection.
- StackSets for multi-account/multi-region deployment.

## Key Features
- **Templates**: JSON/YAML files defining AWS resources.
- **Stacks**: A deployed template. All resources in a stack are managed as a unit.
- **Change Sets**: Preview changes before applying.
- **StackSets**: Deploy stacks across multiple accounts and regions.
- **Drift Detection**: Detect out-of-band changes to stack resources.
- **Rollback**: Automatic rollback on failure (configurable).
- **Nested Stacks**: Reuse common template patterns.
- **Dynamic References**: Pull values from Parameter Store / Secrets Manager.
- **DeletionPolicy**: Retain, Snapshot, or Delete resources when stack is deleted.

## Pros
- Repeatable, version-controlled infrastructure.
- Automatic dependency management.
- Rollback on failure.
- Free service — pay only for resources created.

## Cons
- Verbose templates (especially JSON).
- Limited support for conditional logic.
- Some resources have limited CloudFormation support.
- Large stacks can be slow to create/update.

## Pricing Model
- **Free**. No charge for CloudFormation itself.
- Pay only for the AWS resources provisioned.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| S3 | Store templates $gt; 51,200 bytes |
| Parameter Store | Dynamic references for configuration |
| Secrets Manager | Dynamic references for secrets |
| IAM | Execution roles control what CF can create |
| SNS | Stack event notifications |
| StackSets + Organizations | Multi-account/region deployment |

## Exam Tips
- **"Infrastructure as Code"** or **"repeatable deployments"** = CloudFormation.
- **StackSets** = deploy same infra across all accounts/regions in an Organization.
- **Change Sets** = "preview before applying" — safe way to update stacks.
- **Drift Detection** = "resources modified outside CloudFormation."
- **DeletionPolicy: Retain** = keep the resource even if the stack is deleted (e.g., S3 bucket, RDS).
- **cfn-init, cfn-signal**: Helper scripts for EC2 UserData configuration.
- **Nested Stacks** for reusing common patterns (e.g., VPC template, ALB template).
- **Cross-stack references** with Exports/Imports for sharing values between stacks.
