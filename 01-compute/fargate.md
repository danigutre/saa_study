---
service: "AWS Fargate"
service_code: "fargate"
category: "Compute"
aws_url: "https://docs.aws.amazon.com/AmazonECS/latest/userguide/what-is-fargate.html"
exam_weight: "medium"
---

# AWS Fargate

## Overview
AWS Fargate is a serverless compute engine for containers. It works with both ECS and EKS, removing the need to provision, configure, or scale EC2 instances for your containers. You define CPU and memory per task/pod and Fargate handles the rest.

## Exam Relevance
- The go-to answer for "run containers without managing servers."
- Questions about reducing operational overhead for container workloads.
- Cost comparison with EC2-based container deployments.

## Key Features
- No EC2 instances to manage — fully serverless.
- Per-task resource allocation (vCPU + memory).
- Each task gets its own ENI (network isolation by default).
- Integrated with ECS and EKS.
- Platform versions manage the underlying runtime updates.

## Pros
- Zero infrastructure management for containers.
- Strong isolation — each task runs in its own micro-VM.
- Scales to zero — no idle compute cost.
- Automatic patching and security updates.

## Cons
- More expensive per vCPU/GB than equivalent EC2 instances for sustained workloads.
- No GPU support (as of exam scope).
- Limited to 4 vCPU / 30 GB RAM per task.
- No access to the underlying host (no SSH, no daemon sets in EKS).
- No support for persistent volumes via EBS (EFS supported).

## Pricing Model
- **vCPU**: Per-second billing based on allocated vCPU.
- **Memory**: Per-second billing based on allocated GB.
- **Ephemeral storage**: 20 GB free; additional up to 200 GB billed per GB.
- No minimum charge. Pay only while the task is running.

## Throughput & Limits

| Limit | Value |
|-------|-------|
| Max vCPU per task | 4 |
| Max memory per task | 30 GB |
| Max ephemeral storage | 200 GB |
| ENI per task | 1 (awsvpc mode) |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| ECS | Primary orchestrator for Fargate tasks |
| EKS | Fargate profiles for Kubernetes pods |
| ALB | Load balance across Fargate tasks |
| ECR | Pull container images |
| EFS | Persistent shared storage for Fargate tasks |
| CloudWatch | Logs and metrics per task |

## Exam Tips
- **"Containers without managing servers"** = Fargate.
- **Fargate vs EC2 launch type**: Fargate = simpler, EC2 = cheaper at scale, more control.
- **EFS** is the only persistent storage option for Fargate (no EBS attachment).
- Each Fargate task gets its own ENI — important for security group isolation.
- **No daemon sets** in EKS on Fargate — if the scenario needs them, use EC2 nodes.
- Fargate works for both ECS and EKS — the question will specify which orchestrator.
