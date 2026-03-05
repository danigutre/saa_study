---
service: "AWS PrivateLink"
service_code: "privatelink"
category: "Networking"
aws_url: "https://docs.aws.amazon.com/vpc/latest/privatelink/"
exam_weight: "medium"
---

# AWS PrivateLink

## Overview
AWS PrivateLink provides private connectivity between VPCs, AWS services, and on-premises networks without exposing traffic to the public internet. It creates an elastic network interface (ENI) in your VPC that serves as an entry point for traffic destined to a service.

## Exam Relevance
- Secure, private access to AWS services and third-party services.
- Differentiate from VPC peering, VPN, and internet-based access.
- VPC Interface Endpoints use PrivateLink under the hood.

## Key Features
- **Interface VPC Endpoints**: Access AWS services privately via ENI (powered by PrivateLink).
- **Endpoint Services**: Expose your own services to other VPCs/accounts via NLB + PrivateLink.
- Traffic stays on AWS network — never touches the internet.
- Cross-account and cross-VPC service access.
- DNS resolution to private IPs.

## Pros
- Traffic never leaves AWS network — maximum security.
- No NAT Gateway, internet gateway, or VPN required.
- Scalable and highly available.
- Simplifies service-to-service architecture across accounts.

## Cons
- Per-hour + per-GB cost for Interface Endpoints.
- Must create endpoints in each VPC that needs access.
- DNS configuration required (private DNS enabled by default for AWS services).
- Not available for all AWS services.

## Pricing Model
- **Interface Endpoint**: Per hour (~$0.01/hr per AZ) + per GB processed (~$0.01/GB).
- **Gateway Endpoint (S3, DynamoDB)**: Free (but these are not PrivateLink — they use route table entries).

## Throughput & Limits

| Limit | Value |
|-------|-------|
| Bandwidth | Up to 100 Gbps (scales with ENIs) |
| Interface endpoints per VPC | 50 (soft limit) |
| Endpoint services per account | 10 (soft limit) |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| VPC | Interface Endpoints live in VPC subnets |
| NLB | Required for creating your own Endpoint Service |
| S3 | Gateway Endpoint (free) or Interface Endpoint |
| CloudWatch | Access CloudWatch privately |
| KMS | Access KMS privately for encryption operations |
| SQS / SNS / STS | All support Interface Endpoints |

## Exam Tips
- **"Private access to AWS services without internet"** = PrivateLink (Interface Endpoint).
- **Gateway Endpoint** (S3, DynamoDB) = free, route table. **Interface Endpoint** = PrivateLink, ENI, costs money.
- **Expose your service to other accounts**: Create an NLB → create an Endpoint Service → other accounts create Interface Endpoints to connect.
- PrivateLink is **NOT transitive** — each consumer VPC needs its own endpoint.
- **Common pattern**: Lambda in VPC → Interface Endpoint → S3/DynamoDB/SQS (avoids NAT Gateway for AWS service calls).
- **Interface Endpoints** have **private DNS** that automatically resolves the service's public DNS to the private ENI IP.
