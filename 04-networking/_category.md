---
category: "Networking"
category_code: "04-networking"
---

# Networking Services

Networking underpins every AWS architecture. The exam tests your ability to design secure, performant, and cost-effective network topologies.

## Key Concepts

- **VPC** is the foundation — every resource lives in a VPC.
- **Public subnet** = has a route to an Internet Gateway. **Private subnet** = no direct internet route.
- **Security Groups** = stateful, instance-level. **NACLs** = stateless, subnet-level.

## Services in This Category

| Service | Exam Weight | Primary Use Case |
|---------|-------------|------------------|
| [VPC](vpc.md) | High | Virtual private network in AWS |
| [ELB](elb.md) | High | Load balancing across targets |
| [Route 53](route-53.md) | High | DNS and traffic routing |
| [CloudFront](cloudfront.md) | High | CDN / edge caching |
| [API Gateway](api-gateway.md) | Medium | Managed REST/WebSocket APIs |
| [Direct Connect](direct-connect.md) | Medium | Dedicated network to AWS |
| [Transit Gateway](transit-gateway.md) | Medium | Hub-and-spoke VPC connectivity |
| [Global Accelerator](global-accelerator.md) | Medium | Global traffic optimization |
| [VPN](vpn.md) | Medium | Encrypted tunnel to AWS |
| [PrivateLink](privatelink.md) | Medium | Private access to services |

## Exam Tips for Networking

- Know the difference between **ALB** (Layer 7, HTTP/HTTPS) vs **NLB** (Layer 4, TCP/UDP) vs **GLB** (Layer 3, appliances).
- **CloudFront** for caching static content; **Global Accelerator** for dynamic traffic over AWS backbone.
- **Direct Connect** = consistent, high-bandwidth; **VPN** = encrypted, quick to set up, uses internet.
- **Transit Gateway** simplifies multi-VPC / multi-account topologies.
- **PrivateLink** keeps traffic off the public internet between services.
