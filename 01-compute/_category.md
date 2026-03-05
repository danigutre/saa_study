---
category: "Compute"
category_code: "01-compute"
---

# Compute Services

AWS compute services provide processing power for workloads ranging from simple web servers to complex machine learning pipelines. For the SAA-C03 exam, compute is foundational — nearly every scenario involves choosing the right compute model.

## Key Decision: Servers vs Serverless

| Factor               | Server-based (EC2)         | Serverless (Lambda/Fargate) |
|----------------------|----------------------------|-----------------------------|
| Control              | Full OS access             | No OS access                |
| Scaling              | Auto Scaling Groups        | Automatic                   |
| Billing              | Per-hour/second            | Per-invocation/second       |
| Maintenance          | You patch & manage         | AWS manages                 |
| Best for             | Long-running, stateful     | Event-driven, stateless     |

## Services in This Category

| Service | Exam Weight | Primary Use Case |
|---------|-------------|------------------|
| [EC2](ec2.md) | High | General-purpose virtual servers |
| [Lambda](lambda.md) | High | Event-driven serverless functions |
| [ECS](ecs.md) | Medium | Docker container orchestration |
| [EKS](eks.md) | Medium | Managed Kubernetes |
| [Fargate](fargate.md) | Medium | Serverless containers |
| [Elastic Beanstalk](elastic-beanstalk.md) | Medium | PaaS for web apps |
| [Auto Scaling](auto-scaling.md) | High | Automatic capacity adjustment |
| [AWS Batch](aws-batch.md) | Low | Batch computing jobs |

## Exam Tips for Compute

- **EC2 + Auto Scaling + ELB** is the classic HA pattern — know it cold.
- **Lambda** is the go-to answer for "least operational overhead" and event-driven scenarios.
- **Fargate** is the answer when they want containers without managing servers.
- **Elastic Beanstalk** when they want to "just deploy code" without infrastructure decisions.
- Know the difference between **horizontal scaling** (more instances) and **vertical scaling** (bigger instance).
