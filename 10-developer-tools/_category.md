---
category: "Developer Tools"
category_code: "10-developer-tools"
---

# Developer Tools

CI/CD and debugging services. The SAA-C03 touches on these lightly — know the basics and when to use each.

## Services in This Category

| Service | Exam Weight | Primary Use Case |
|---------|-------------|------------------|
| [CodePipeline](codepipeline.md) | Low | CI/CD pipeline orchestration |
| [CodeBuild](codebuild.md) | Low | Build & test code |
| [CodeDeploy](codedeploy.md) | Low | Automated deployments |
| [X-Ray](xray.md) | Low | Distributed tracing & debugging |

## Exam Tips

- **CodePipeline** orchestrates the full CI/CD workflow (source → build → deploy).
- **CodeDeploy** supports in-place and blue/green deployments to EC2, Lambda, and ECS.
- **X-Ray** when the question asks about tracing requests across microservices.
