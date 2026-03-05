---
service: "AWS Certificate Manager"
service_code: "acm"
category: "Security & Identity"
aws_url: "https://docs.aws.amazon.com/acm/"
exam_weight: "medium"
---

# AWS Certificate Manager (ACM)

## Overview
ACM provisions, manages, and deploys SSL/TLS certificates for AWS services. Public certificates are free. ACM handles automatic renewal, eliminating manual certificate management.

## Exam Relevance
- HTTPS for ALB, CloudFront, API Gateway.
- Public vs private certificates.
- Certificate must be in the right region.

## Key Features
- **Public certificates**: Free, auto-renewed, domain-validated.
- **Private CA**: Create a private certificate authority (paid).
- Automatic renewal for ACM-issued certificates.
- Deployed to ALB, NLB, CloudFront, API Gateway, Elastic Beanstalk.
- Cannot be exported (for ACM-issued public certs).
- DNS or email validation for domain ownership.

## Pros
- Public certificates are completely free.
- Automatic renewal — no certificate expiry incidents.
- Simple deployment to AWS services.
- DNS validation is fully automated with Route 53.

## Cons
- ACM-issued public certs cannot be used on EC2 directly (use the cert on ALB/NLB instead).
- Private CA is expensive ($400/month).
- CloudFront certificates must be in **us-east-1**.
- Cannot export ACM public certificates.

## Pricing Model
- **Public certificates**: Free.
- **Private CA**: $400/month per CA.
- **Private certificates**: Per certificate issued.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| ALB | HTTPS listener with ACM certificate |
| CloudFront | HTTPS for CDN (must be us-east-1) |
| API Gateway | Custom domain HTTPS |
| Route 53 | DNS validation for certificates |
| NLB | TLS termination |

## Exam Tips
- **ACM public certificates are free** and auto-renewed.
- **CloudFront** requires certificates in **us-east-1** (N. Virginia).
- **ALB/NLB** certificates must be in the **same region** as the load balancer.
- **DNS validation** is preferred over email (can be automated with Route 53).
- Cannot install ACM certs directly on EC2 — must terminate TLS at ALB/NLB/CloudFront.
- **To use a certificate on EC2**: Import a third-party cert into ACM or manage it on the instance directly.
