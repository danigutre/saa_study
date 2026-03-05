---
service: "AWS CloudHSM"
service_code: "cloudhsm"
category: "Security & Identity"
aws_url: "https://docs.aws.amazon.com/cloudhsm/"
exam_weight: "low"
---

# AWS CloudHSM

## Overview
AWS CloudHSM provides dedicated Hardware Security Modules (HSMs) in the AWS cloud. Unlike KMS (multi-tenant), CloudHSM gives you single-tenant, tamper-resistant hardware where you manage your own encryption keys. It meets FIPS 140-2 Level 3 compliance.

## Exam Relevance
- Know when CloudHSM is required vs KMS.
- Signal words: "FIPS 140-2 Level 3", "dedicated HSM", "you manage keys."

## Key Features
- Single-tenant, dedicated HSM hardware.
- FIPS 140-2 Level 3 validated.
- You manage keys (AWS cannot access your keys).
- Supports symmetric and asymmetric keys.
- Runs in VPC; supports clustering for HA.
- Integrates with KMS via Custom Key Store.

## Pros
- Full key control — AWS has no access.
- FIPS 140-2 Level 3 (KMS is Level 2).
- Supports custom applications and standards (PKCS#11, JCE, CNG).
- Tamper-evident hardware.

## Cons
- Expensive (~$1.50/hour per HSM).
- You manage key availability and backups.
- More operational overhead than KMS.
- Must run 2+ HSMs for HA (doubles cost).

## Pricing Model
- Per HSM-hour (~$1.50/hr, ~$1,100/month per HSM).
- Minimum 2 HSMs recommended for HA.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| KMS | Custom Key Store backed by CloudHSM |
| VPC | HSMs deployed in your VPC |
| Oracle TDE | Transparent Data Encryption |
| SSL/TLS offloading | Custom certificate management |

## Exam Tips
- **"FIPS 140-2 Level 3"** = CloudHSM. KMS is Level 2.
- **"You manage the keys, not AWS"** = CloudHSM.
- **"Regulatory requirement for dedicated HSM"** = CloudHSM.
- KMS Custom Key Store lets you use KMS API backed by CloudHSM.
- CloudHSM is rare on the exam — 0-1 questions. Know the differentiators from KMS.
