---
service: "AWS CodeDeploy"
service_code: "codedeploy"
category: "Developer Tools"
aws_url: "https://docs.aws.amazon.com/codedeploy/"
exam_weight: "low"
---

# AWS CodeDeploy

## Overview
AWS CodeDeploy automates application deployments to EC2 instances, on-premises servers, Lambda functions, and ECS services. It supports multiple deployment strategies to minimize downtime.

## Exam Relevance
- Deployment strategies: in-place, blue/green, canary, linear.
- appspec.yml for deployment instructions.

## Key Features
- **Deployment types**: In-place (rolling) and Blue/Green.
- **Compute platforms**: EC2/on-premises, Lambda, ECS.
- **appspec.yml**: Defines deployment steps (hooks, files, permissions).
- **Hooks**: Lifecycle events (BeforeInstall, AfterInstall, ApplicationStart, ValidateService).
- **Rollback**: Automatic rollback on failure.
- **Lambda deployments**: Canary (% traffic), Linear (incremental), All-at-once.

## Pros
- Multiple deployment strategies.
- Automatic rollback on failure.
- Works with EC2 and on-premises.
- Free for EC2 deployments.

## Cons
- Requires CodeDeploy Agent on EC2/on-prem instances.
- appspec.yml can be complex.
- Limited to supported compute platforms.

## Pricing Model
- **EC2/on-prem**: Free (no charge for CodeDeploy itself).
- **Lambda/ECS**: $0.02 per deployment.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| CodePipeline | Deploy stage |
| EC2 | Target for deployments |
| ECS | Blue/green container deployments |
| Lambda | Canary/linear function deployments |
| Auto Scaling | Deploy to new ASG instances |
| S3 | Revision (artifact) storage |

## Exam Tips
- **"Blue/green deployment"** = CodeDeploy (for EC2, ECS, Lambda).
- **Lambda deployment preferences**: Canary10Percent5Minutes, Linear10PercentEvery1Minute, AllAtOnce.
- **In-place**: Update existing instances. **Blue/Green**: Spin up new instances, switch traffic.
- **appspec.yml** = deployment configuration (like buildspec.yml is for builds).
- CodeDeploy Agent must be running on EC2/on-prem targets.
