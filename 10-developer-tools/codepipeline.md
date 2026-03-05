---
service: "AWS CodePipeline"
service_code: "codepipeline"
category: "Developer Tools"
aws_url: "https://docs.aws.amazon.com/codepipeline/"
exam_weight: "low"
---

# AWS CodePipeline

## Overview
AWS CodePipeline is a fully managed CI/CD service that automates build, test, and deploy pipelines. It orchestrates the flow from source (CodeCommit, GitHub, S3) through build (CodeBuild) to deploy (CodeDeploy, CloudFormation, ECS, Elastic Beanstalk).

## Exam Relevance
- CI/CD pipeline automation.
- Deployment strategies (blue/green, rolling).
- Integration with other AWS developer tools.

## Key Features
- **Stages**: Source → Build → Test → Deploy (customizable).
- **Actions**: Each stage has actions (CodeBuild, CodeDeploy, Lambda, manual approval, etc.).
- **Triggers**: Commit, schedule, or manual.
- **Manual approval**: Gate before production deployment.
- **Cross-account/region**: Deploy to multiple accounts/regions.

## Pros
- Fully managed CI/CD orchestration.
- Deep integration with AWS services.
- Free tier: 1 active pipeline free.

## Cons
- AWS-centric — less flexible than Jenkins or GitHub Actions.
- No built-in build/test capabilities (delegates to CodeBuild).

## Pricing Model
- **$1/pipeline/month** (first pipeline free).

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| CodeBuild | Build and test stages |
| CodeDeploy | Deployment stage |
| CloudFormation | Infrastructure deployment |
| S3 | Artifact store |
| Lambda | Custom actions in pipeline |

## Exam Tips
- **"Automate deployment pipeline" or "CI/CD"** = CodePipeline.
- CodePipeline **orchestrates** — it doesn't build or deploy itself (uses CodeBuild, CodeDeploy).
- **Manual approval** action = require human sign-off before production.
