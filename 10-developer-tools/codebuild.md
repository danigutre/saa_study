---
service: "AWS CodeBuild"
service_code: "codebuild"
category: "Developer Tools"
aws_url: "https://docs.aws.amazon.com/codebuild/"
exam_weight: "low"
---

# AWS CodeBuild

## Overview
AWS CodeBuild is a fully managed build service that compiles source code, runs tests, and produces deployable artifacts. No build servers to manage — fully serverless.

## Exam Relevance
- Managed build service in CI/CD pipelines.
- buildspec.yml for build instructions.

## Key Features
- **Serverless**: No build servers to provision.
- **buildspec.yml**: YAML file defining build commands, environment, artifacts.
- **Docker**: Builds run in Docker containers (custom or AWS-managed images).
- **Caching**: S3 or local caching to speed up builds.
- **VPC access**: Build inside a VPC for private resource access.
- **Concurrent builds**: Scales automatically.

## Pros
- Fully managed, no servers.
- Pay only for build time.
- Highly customizable with Docker.
- Scales automatically.

## Cons
- Build minutes can be expensive at scale.
- Debugging build failures requires reading logs.
- Cold start for first build.

## Pricing Model
- **Per build minute**: $0.005–$0.20/min depending on compute type.
- **Free tier**: 100 build minutes of general1.small/month.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| CodePipeline | Build stage |
| S3 | Source and artifact storage |
| ECR | Pull/push Docker images |
| CloudWatch | Build logs and metrics |
| Secrets Manager | Inject secrets into builds |

## Exam Tips
- **"Compile code" or "run tests" or "build artifacts"** = CodeBuild.
- **buildspec.yml** defines the build phases: install, pre_build, build, post_build.
- CodeBuild = **build/test**. CodeDeploy = **deploy**. CodePipeline = **orchestrate**.
