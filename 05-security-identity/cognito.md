---
service: "Amazon Cognito"
service_code: "cognito"
category: "Security & Identity"
aws_url: "https://docs.aws.amazon.com/cognito/"
exam_weight: "medium"
---

# Amazon Cognito

## Overview
Amazon Cognito provides user authentication and authorization for web and mobile applications. It has two components: **User Pools** (authentication — sign-up/sign-in) and **Identity Pools** (authorization — temporary AWS credentials for accessing services).

## Exam Relevance
- Authentication for web/mobile apps.
- User Pools vs Identity Pools.
- Integration with API Gateway and ALB.
- Social and enterprise federation.

## Key Features

### User Pools (Authentication)
- Managed user directory for sign-up and sign-in.
- Built-in hosted UI.
- MFA support.
- Social identity providers (Google, Facebook, Apple).
- Enterprise SAML 2.0 and OIDC federation.
- Lambda triggers for customizing flows.
- JWT tokens (ID, access, refresh).

### Identity Pools (Authorization)
- Exchange user pool tokens (or social tokens) for temporary AWS credentials.
- Supports authenticated and unauthenticated (guest) access.
- Fine-grained IAM role mapping.

## Pros
- Fully managed user authentication — no need to build auth.
- Scales to millions of users.
- Built-in federation with social and enterprise IdPs.
- Integrates natively with API Gateway and ALB.

## Cons
- Customization is limited compared to building your own auth.
- Complex pricing at scale.
- Lambda trigger cold starts can add latency.
- Feature differences between User Pools and Identity Pools can be confusing.

## Pricing Model
- **User Pools**: Free tier — 50,000 MAUs. Then per-MAU pricing (~$0.0055/MAU).
- **Identity Pools**: Free tier — 50,000 MAUs. Then per-MAU.
- **SAML/OIDC federation**: Higher per-MAU cost (~$0.015/MAU).
- **Advanced security** (adaptive auth): Additional per-MAU cost.

## Throughput & Limits
- Scales to millions of users.
- API rate limits per user pool (soft limits, can be increased).

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| API Gateway | Cognito Authorizer for API authentication |
| ALB | Built-in Cognito authentication action |
| Lambda | Triggers for custom auth flows |
| S3 | Identity Pools provide scoped access to S3 |
| DynamoDB | Identity Pools provide scoped access to DynamoDB |

## Exam Tips
- **User Pools** = "user sign-up, sign-in" = authentication (who are you?).
- **Identity Pools** = "temporary AWS credentials" = authorization (what can you do?).
- **API Gateway + Cognito** = managed authentication for REST APIs.
- **ALB + Cognito** = authenticate users before reaching the application.
- **Social federation**: User logs in with Google/Facebook → Cognito → temporary AWS creds.
- **User Pools issue JWTs** (not IAM credentials). Identity Pools issue IAM credentials.
- If the question says "mobile app needs direct access to S3/DynamoDB" → Identity Pools.
