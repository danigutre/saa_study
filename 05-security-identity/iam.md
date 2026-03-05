---
service: "AWS Identity and Access Management"
service_code: "iam"
category: "Security & Identity"
aws_url: "https://docs.aws.amazon.com/iam/"
exam_weight: "high"
---

# AWS IAM

## Overview
IAM controls who can do what in your AWS account. It manages users, groups, roles, and policies to provide fine-grained access control to AWS services and resources. IAM is a global service — not tied to a region.

## Exam Relevance
- Highest-tested security topic. Expect 5+ questions directly on IAM.
- Policies (identity-based, resource-based, SCPs), roles, federation, cross-account access.
- Appears in every domain: security, resilience, performance, and cost questions all touch IAM.

## Key Features
- **Users**: Individual identities with long-term credentials.
- **Groups**: Collections of users (for policy management).
- **Roles**: Temporary credentials assumed by users, services, or external identities.
- **Policies**: JSON documents defining permissions (Effect, Action, Resource, Condition).
- **Identity-based policies**: Attached to users, groups, or roles.
- **Resource-based policies**: Attached to resources (S3 bucket policy, SQS policy, etc.).
- **Service Control Policies (SCPs)**: Organization-level guardrails (don't grant, only restrict).
- **Permission Boundaries**: Cap maximum permissions for users/roles.
- **MFA**: Multi-factor authentication for console and API access.
- **Instance Profiles**: Deliver role credentials to EC2 instances.
- **Federation**: SAML 2.0, Web Identity (Cognito), and custom identity broker.
- **Access Analyzer**: Identify resources shared with external entities.

## Policy Evaluation Logic
1. **Explicit Deny** → Deny (always wins).
2. **SCP** → If not allowed, deny.
3. **Resource-based policy** → If allow, check permission boundary.
4. **Permission Boundary** → If not allowed, deny.
5. **Identity-based policy** → If allow, allow. Otherwise, implicit deny.

## Pros
- Granular, fine-grained access control.
- Free service — no additional cost.
- Supports least-privilege with powerful policy language.
- Role-based temporary credentials eliminate long-term key management.

## Cons
- Complex policy language with multiple evaluation layers.
- Debugging "Access Denied" can be challenging.
- Eventual consistency (policy changes may take seconds to propagate).
- Service limits on policy size and entities.

## Pricing Model
- **Free**. No charge for IAM users, groups, roles, or policies.

## Throughput & Limits

| Limit | Value |
|-------|-------|
| Users per account | 5,000 |
| Groups per account | 300 |
| Roles per account | 1,000 |
| Managed policies per account | 1,500 |
| Policy size (managed) | 6,144 characters |
| Inline policy size | 2,048 characters |
| Session duration (role) | 1–12 hours |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| Organizations (SCPs) | Account-level permission guardrails |
| Identity Center | SSO for multi-account access |
| Cognito | Federate external identities |
| STS | Issue temporary credentials for roles |
| CloudTrail | Audit all IAM API calls |
| Access Analyzer | Find overly-permissive policies |
| EC2 | Instance profiles for role-based access |
| Lambda | Execution role defines function permissions |

## Exam Tips
- **Roles > Users** for service-to-service access. Never embed credentials in code.
- **Cross-account access**: Create a role in Account B, allow Account A to assume it.
- **EC2 Instance Profile** = the mechanism that delivers an IAM role to an EC2 instance.
- **SCP** does NOT grant permissions — it sets the maximum allowed. Must pair with identity policies.
- **Permission Boundaries** = maximum permissions a user/role CAN have.
- **Explicit Deny always wins** over any Allow.
- **Resource-based policy** allows cross-account access WITHOUT assuming a role (e.g., S3 bucket policy).
- **AWS STS** (Security Token Service) issues temporary credentials: `AssumeRole`, `AssumeRoleWithSAML`, `AssumeRoleWithWebIdentity`, `GetSessionToken`.
- **MFA Delete** on S3: Requires MFA to delete objects/versions.
- **IAM Credentials Report**: Account-level report of all users and credential status.
- **IAM Access Advisor**: Shows last-accessed services per user/role — use to refine least-privilege.
- **Conditions**: IP restrictions (`aws:SourceIp`), MFA required (`aws:MultiFactorAuthPresent`), tag-based.
