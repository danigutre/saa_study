---
service: "Amazon Elastic Container Service"
service_code: "ecs"
category: "Compute"
aws_url: "https://docs.aws.amazon.com/ecs/"
exam_weight: "medium"
---

# Amazon ECS

## Overview
Amazon ECS is a fully managed container orchestration service that runs Docker containers on AWS. You define tasks (containers), services (long-running tasks), and clusters (infrastructure). ECS supports two launch types: EC2 (you manage the instances) and Fargate (serverless).

## Exam Relevance
- Questions about containerized workloads and choosing between ECS and EKS.
- Often paired with Fargate for "serverless containers" scenarios.
- Appears in performance, cost, and operational overhead contexts.

## Key Features
- Task Definitions: JSON blueprints for containers (image, CPU, memory, ports, volumes).
- Services: Maintain desired count of running tasks with load balancer integration.
- EC2 launch type: You manage the EC2 instances in the cluster.
- Fargate launch type: AWS manages the underlying infrastructure.
- Tight integration with ALB for dynamic port mapping.
- Service Auto Scaling based on CloudWatch metrics.
- Task IAM roles for per-container permissions.

## Pros
- Deep AWS integration (ALB, CloudWatch, IAM, VPC, Secrets Manager).
- Simpler than Kubernetes for AWS-centric workloads.
- No control plane cost (unlike EKS).
- Supports both EC2 and Fargate launch types.

## Cons
- AWS-proprietary — not portable to other clouds (unlike Kubernetes).
- Fewer community tools compared to Kubernetes ecosystem.
- Complex networking with awsvpc mode.

## Pricing Model
- **EC2 launch type**: Pay for the underlying EC2 instances + EBS.
- **Fargate launch type**: Pay per vCPU and GB of memory per second (no EC2 cost).
- No additional charge for ECS itself (the control plane is free).

## Throughput & Limits
- Up to 5,000 tasks per service.
- Up to 10,000 tasks per cluster.
- Fargate: 4 vCPU / 30 GB RAM max per task.
- EC2 launch type: limited by EC2 instance capacity.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| Fargate | Serverless compute for ECS tasks |
| ALB | Dynamic port mapping for container services |
| ECR | Pull container images from private registry |
| CloudWatch | Container logs via awslogs driver; metrics & alarms |
| IAM | Task roles for fine-grained container permissions |
| Secrets Manager | Inject secrets into containers at runtime |
| App Mesh | Service mesh for microservices communication |

## Exam Tips
- **ECS vs EKS**: ECS = simpler, AWS-native. EKS = Kubernetes, portable, more complex.
- **ECS + Fargate** = "containers without managing servers" = serverless containers.
- **ECS + EC2** = more control, potentially cheaper for steady-state workloads.
- **Task IAM Role** = permissions for the container. **Execution Role** = permissions for ECS agent (pull images, write logs).
- **awsvpc** network mode: each task gets its own ENI (mandatory for Fargate).
- **Dynamic port mapping** with ALB allows multiple tasks on the same host.
