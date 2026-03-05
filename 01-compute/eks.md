---
service: "Amazon Elastic Kubernetes Service"
service_code: "eks"
category: "Compute"
aws_url: "https://docs.aws.amazon.com/eks/"
exam_weight: "medium"
---

# Amazon EKS

## Overview
Amazon EKS is a managed Kubernetes control plane on AWS. It runs upstream Kubernetes, so your workloads are portable across any Kubernetes environment. EKS manages the control plane (API server, etcd) while you manage or outsource (via Fargate) the worker nodes.

## Exam Relevance
- Know when to choose EKS over ECS.
- Understand that EKS = Kubernetes = portability / existing K8s expertise.
- Questions may mention Kubernetes, Helm, or kubectl as signal words.

## Key Features
- Managed Kubernetes control plane (HA across 3 AZs).
- Worker nodes: EC2 (self-managed or managed node groups) or Fargate.
- Kubernetes RBAC integrated with IAM.
- Supports Kubernetes ecosystem tools (Helm, Istio, etc.).
- EKS Anywhere for on-premises Kubernetes.

## Pros
- Open-source, portable Kubernetes — not locked into AWS.
- Rich ecosystem of community tools and extensions.
- Managed control plane eliminates etcd management burden.
- Supports Fargate for serverless pods.

## Cons
- **$0.10/hour** ($73/month) for the control plane alone — more expensive than ECS (free control plane).
- Steeper learning curve than ECS.
- More operational complexity (node management, Kubernetes upgrades).

## Pricing Model
- **Control plane**: $0.10/hour (~$73/month) per cluster.
- **Worker nodes**: EC2 instance pricing or Fargate pricing.
- **Add-ons**: Some managed add-ons have additional costs.

## Throughput & Limits
- Up to 5,000 nodes per cluster.
- Up to 150,000 pods per cluster.
- Fargate: same limits as ECS Fargate tasks.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| Fargate | Serverless Kubernetes pods |
| ECR | Private container image registry |
| ALB | AWS Load Balancer Controller for Ingress |
| IAM | IAM Roles for Service Accounts (IRSA) |
| CloudWatch | Container Insights for monitoring |
| App Mesh | Service mesh sidecar injection |

## Exam Tips
- Choose **EKS** when the scenario mentions: Kubernetes, existing K8s workloads, multi-cloud, portability.
- Choose **ECS** when the scenario wants: simplicity, AWS-native, no K8s expertise.
- **EKS + Fargate** = serverless Kubernetes (no node management).
- **IRSA** (IAM Roles for Service Accounts) = fine-grained IAM for individual pods.
- Control plane costs make EKS more expensive for small workloads.
