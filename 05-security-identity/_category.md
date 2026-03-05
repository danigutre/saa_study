---
category: "Security & Identity"
category_code: "05-security-identity"
---

# Security & Identity Services

Security is the **highest-weighted domain** (30%) on the SAA-C03. AWS follows a shared responsibility model: AWS secures the infrastructure, you secure what you put in it.

## Shared Responsibility Model

| AWS Responsibility            | Your Responsibility              |
|-------------------------------|----------------------------------|
| Physical data center security | IAM users, roles, policies       |
| Network infrastructure        | Security group / NACL rules      |
| Hypervisor                    | OS patching (on EC2)             |
| Managed service patching      | Data encryption                  |
| Global infrastructure         | Application-level security       |

## Services in This Category

| Service | Exam Weight | Primary Use Case |
|---------|-------------|------------------|
| [IAM](iam.md) | High | Users, roles, policies, federation |
| [Cognito](cognito.md) | Medium | User authentication for apps |
| [Organizations](organizations.md) | Medium | Multi-account management |
| [IAM Identity Center](iam-identity-center.md) | Medium | SSO across accounts |
| [KMS](kms.md) | High | Key management & encryption |
| [CloudHSM](cloudhsm.md) | Low | Hardware security modules |
| [WAF](waf.md) | Medium | Web application firewall |
| [Shield](shield.md) | Medium | DDoS protection |
| [GuardDuty](guardduty.md) | Medium | Threat detection |
| [Inspector](inspector.md) | Low | Vulnerability scanning |
| [Macie](macie.md) | Low | S3 sensitive data discovery |
| [Security Hub](security-hub.md) | Low | Centralized security findings |
| [ACM](acm.md) | Medium | SSL/TLS certificate management |
| [Secrets Manager](secrets-manager.md) | Medium | Rotate & manage secrets |
| [Parameter Store](parameter-store.md) | Medium | Configuration & secrets storage |

## Exam Tips for Security

- **IAM** is on every exam. Know policies (identity vs resource), roles, federation, and cross-account access.
- **KMS** appears whenever encryption is mentioned. Know customer-managed vs AWS-managed keys.
- **Secrets Manager** rotates secrets automatically; **Parameter Store** is simpler and cheaper.
- **WAF** + **Shield** + **CloudFront** is the DDoS protection pattern.
- **GuardDuty** = threat detection. **Inspector** = vulnerability scanning. **Macie** = S3 data classification.
