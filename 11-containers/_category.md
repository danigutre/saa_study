---
category: "Containers"
category_code: "11-containers"
---

# Container Services

Container orchestration (ECS, EKS) and serverless containers (Fargate) are covered in the Compute category. This section covers container-specific supporting services.

## Services in This Category

| Service | Exam Weight | Primary Use Case |
|---------|-------------|------------------|
| [ECR](ecr.md) | Low | Docker container image registry |

## Exam Tips

- **ECR** stores Docker images. Integrates natively with ECS, EKS, and Fargate.
- Know that ECR supports image scanning for vulnerabilities.
- ECR images can be replicated cross-region and cross-account.
