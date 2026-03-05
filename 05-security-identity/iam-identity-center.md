---
service: "AWS IAM Identity Center"
service_code: "iam-identity-center"
category: "Security & Identity"
aws_url: "https://docs.aws.amazon.com/singlesignon/"
exam_weight: "medium"
---

# AWS IAM Identity Center (formerly AWS SSO)

## Overview
IAM Identity Center provides single sign-on (SSO) access to multiple AWS accounts and business applications. It integrates with AWS Organizations to provide centralized access management and can federate with external identity providers (Active Directory, Okta, Azure AD).

## Exam Relevance
- SSO across multiple AWS accounts.
- Federation with corporate identity providers.
- Successor to AWS SSO (name changed).

## Key Features
- SSO portal for accessing multiple AWS accounts.
- Permission Sets: Predefined sets of permissions assigned to users/groups per account.
- Built-in identity store or external IdP (Active Directory, SAML 2.0).
- Integration with AWS Organizations.
- Supports business applications (Salesforce, Office 365, etc.).
- Temporary credentials — no permanent access keys.

## Pros
- Single login for all AWS accounts and apps.
- Centralized permission management.
- Eliminates per-account IAM user creation.
- Temporary credential rotation is automatic.

## Cons
- Requires AWS Organizations.
- Limited customization compared to custom federation.
- Initial IdP integration setup can be complex.

## Pricing Model
- **Free**. No additional charge.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| Organizations | Required. Provides multi-account structure |
| Active Directory (AWS Managed AD) | Corporate identity federation |
| External IdPs (Okta, Azure AD) | SAML 2.0 federation |
| CloudTrail | Audit SSO logins |

## Exam Tips
- **"SSO across AWS accounts"** = IAM Identity Center.
- **Permission Sets** define what a user can do in each account (maps to IAM roles behind the scenes).
- IAM Identity Center is the **recommended way** to manage human access to multiple AWS accounts.
- Uses **temporary credentials** — more secure than creating IAM users in each account.
- Replaces manual "assume role" workflows for multi-account access.
