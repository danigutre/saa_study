---
service: "Amazon ECR"
service_code: "ecr"
category: "Containers"
aws_url: "https://docs.aws.amazon.com/ecr/"
exam_weight: "medium"
---

# Amazon ECR (Elastic Container Registry)

## Overview
Amazon ECR is a fully managed Docker container image registry. It stores, manages, and deploys container images. ECR integrates with ECS, EKS, and Lambda for seamless container workflows.

## Exam Relevance
- Container image storage and management.
- Image scanning for vulnerabilities.
- Cross-region/cross-account replication.

## Key Features
- **Private repositories**: IAM-controlled access.
- **Public repositories**: ECR Public Gallery.
- **Image scanning**: Basic (CVE database) or Enhanced (Amazon Inspector — continuous).
- **Lifecycle policies**: Auto-clean old/untagged images.
- **Cross-region replication**: Replicate images across regions.
- **Cross-account access**: Share images via repository policies.
- **Immutable tags**: Prevent image tag overwriting.
- **Encryption**: AES-256 or KMS at rest.

## Pros
- Fully managed, highly available.
- Deep integration with ECS/EKS.
- Image scanning for security.
- Lifecycle policies reduce storage costs.

## Cons
- AWS-centric (less portable than Docker Hub).
- Enhanced scanning requires Inspector.
- Private repository limits per region.

## Pricing Model
- **Storage**: $0.10/GB/month.
- **Data transfer**: Free for pulls from same region. Standard rates for cross-region.
- **Free tier**: 500 MB/month storage for private, 50 GB/month for public.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| ECS | Pull images for task definitions |
| EKS | Pull images for pod specs |
| Fargate | Pull images for serverless containers |
| Lambda | Container image-based functions |
| CodeBuild | Build and push images |
| Inspector | Enhanced vulnerability scanning |

## Exam Tips
- **"Store Docker images"** = ECR.
- **Lifecycle policies** = auto-delete old images (save cost).
- **Image scanning**: Basic = on push. Enhanced (Inspector) = continuous.
- ECR integrates natively with **ECS, EKS, Fargate, and Lambda**.
- **Cross-region replication** for multi-region container deployments.
