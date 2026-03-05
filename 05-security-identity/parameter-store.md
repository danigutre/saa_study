---
service: "AWS Systems Manager Parameter Store"
service_code: "parameter-store"
category: "Security & Identity"
aws_url: "https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html"
exam_weight: "medium"
---

# AWS Systems Manager Parameter Store

## Overview
Parameter Store provides secure, hierarchical storage for configuration data and secrets. It's a feature of AWS Systems Manager. Parameters can be plaintext (String, StringList) or encrypted (SecureString using KMS).

## Exam Relevance
- Configuration management and simple secret storage.
- Compare with Secrets Manager (rotation).
- Hierarchical parameter organization.

## Key Features
- **Parameter types**: String, StringList, SecureString (KMS-encrypted).
- **Hierarchical organization**: `/app/prod/db/password` — use paths for grouping.
- **Standard tier**: 10,000 parameters, 4 KB max size, free.
- **Advanced tier**: 100,000 parameters, 8 KB max size, $0.05/parameter/month.
- **Parameter policies** (Advanced): Expiration, notification before expiry.
- **Versioning**: Track parameter changes over time.
- **Integration with CloudFormation**: Dynamic references.
- **No built-in rotation** (use Lambda + EventBridge for manual rotation).

## Pros
- Free for Standard tier.
- Simple API for storing configs and secrets.
- Hierarchical organization with path-based access control.
- Versioning built-in.

## Cons
- No automatic rotation (must implement manually).
- 4 KB limit per parameter (Standard tier).
- Throughput limit: 40 TPS standard, 1,000 TPS with higher throughput.
- Less feature-rich than Secrets Manager for secrets.

## Pricing Model
- **Standard tier**: Free (up to 10,000 parameters).
- **Advanced tier**: $0.05/parameter/month.
- **Higher throughput**: Additional cost.
- **API calls**: Free for Standard.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| EC2 | Configuration for instances via SSM Agent |
| Lambda | Store configuration and secrets |
| ECS | Inject parameters into containers |
| CloudFormation | Dynamic references to parameters |
| KMS | SecureString encryption |
| Systems Manager | Part of Systems Manager suite |

## Exam Tips
- **Secrets Manager** when you need **rotation**. **Parameter Store** when you need **cheap, simple config storage**.
- **SecureString** = encrypted with KMS. Other types are plaintext.
- **Hierarchical organization** enables IAM policies like: "allow access to `/app/prod/*` but not `/app/staging/*`."
- **Standard tier = free** — this is the answer when the question emphasizes cost-effectiveness for configuration.
- **CloudFormation** can resolve Parameter Store values dynamically: `{{resolve:ssm:parameter-name}}`.
- For the exam: If the question mentions **rotation** → Secrets Manager. If it mentions **configuration** or **cost** → Parameter Store.
