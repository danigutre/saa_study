---
service: "AWS Elastic Beanstalk"
service_code: "elastic-beanstalk"
category: "Compute"
aws_url: "https://docs.aws.amazon.com/elasticbeanstalk/"
exam_weight: "medium"
---

# AWS Elastic Beanstalk

## Overview
Elastic Beanstalk is a Platform-as-a-Service (PaaS) that deploys and manages web applications. You upload your code, and Beanstalk automatically handles provisioning (EC2, ELB, Auto Scaling, RDS), deployment, scaling, and monitoring. You retain full access to the underlying resources.

## Exam Relevance
- "Just deploy code" or "developer wants to deploy without infrastructure knowledge."
- Compare with direct EC2 (more control) and Lambda (fully serverless).
- Deployment strategies are a common exam topic.

## Key Features
- Supports Java, .NET, PHP, Node.js, Python, Ruby, Go, Docker.
- Automatically provisions EC2, ELB, Auto Scaling, security groups, and optionally RDS.
- Multiple deployment policies: All-at-once, Rolling, Rolling with additional batch, Immutable, Blue/Green.
- Environment tiers: Web Server (HTTP) and Worker (SQS-based background processing).
- `.ebextensions` for custom configuration.
- Managed platform updates.

## Deployment Policies

| Policy | Downtime | Speed | Rollback | Cost |
|--------|----------|-------|----------|------|
| All at once | Yes | Fastest | Re-deploy | No extra |
| Rolling | Partial | Medium | Manual | No extra |
| Rolling + batch | No | Medium | Manual | +1 batch |
| Immutable | No | Slow | Terminate new | +double capacity |
| Blue/Green | No | Medium | Swap URL | +full duplicate |

## Pros
- Fastest path from code to running application.
- Still gives access to underlying resources (not a black box).
- No additional charge — pay only for the provisioned AWS resources.
- Supports Docker containers.

## Cons
- Less control than raw CloudFormation or Terraform.
- Not suitable for complex multi-service architectures.
- Limited customization compared to direct EC2 configuration.
- RDS coupled to Beanstalk environment is destroyed if environment is terminated.

## Pricing Model
- **No additional charge** for Elastic Beanstalk itself.
- You pay for the underlying resources: EC2, ELB, EBS, RDS, etc.
- Cost depends on the architecture Beanstalk provisions.

## Throughput & Limits
- Scales based on underlying EC2 Auto Scaling configuration.
- Same limits as the resources it provisions.
- Application version limit: 1,000 per application (configurable lifecycle policy).

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| EC2 | Underlying compute instances |
| ELB | Load balancing for web tier |
| Auto Scaling | Automatic scaling policies |
| RDS | Optional managed database |
| S3 | Stores application versions |
| CloudWatch | Monitoring and health checks |
| CloudFormation | Beanstalk creates CF stacks under the hood |

## Exam Tips
- **"Developer wants to deploy code, not manage infrastructure"** = Elastic Beanstalk.
- **RDS decoupling**: For production, create RDS separately outside Beanstalk to avoid deletion.
- **Immutable deployment**: Safest option — creates new instances, swaps, and terminates old.
- **Blue/Green**: Requires DNS swap (Route 53 or Beanstalk URL swap), maintains two environments.
- **Worker tier**: Processes messages from SQS. Good for background jobs.
- Beanstalk uses **CloudFormation** under the hood — sometimes the answer is "just use CloudFormation."
- **Docker support**: Single-container or multi-container (ECS under the hood).
