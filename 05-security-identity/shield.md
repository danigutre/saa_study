---
service: "AWS Shield"
service_code: "shield"
category: "Security & Identity"
aws_url: "https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html"
exam_weight: "medium"
---

# AWS Shield

## Overview
AWS Shield provides DDoS (Distributed Denial of Service) protection. It comes in two tiers: **Shield Standard** (free, automatic) and **Shield Advanced** (paid, enhanced protections and support).

## Exam Relevance
- DDoS protection for web applications.
- Shield Standard vs Advanced differences.
- Combined with WAF and CloudFront for comprehensive protection.

## Key Features

### Shield Standard (Free)
- Automatically enabled for all AWS accounts.
- Protects against most common Layer 3/4 DDoS attacks.
- Applies to CloudFront, Route 53, and ELB.

### Shield Advanced ($3,000/month)
- Enhanced DDoS protection for EC2, ELB, CloudFront, Route 53, Global Accelerator.
- 24/7 access to AWS DDoS Response Team (DRT).
- Cost protection — credits for DDoS-related scaling costs.
- Advanced detection and mitigation.
- Health-based detection for more responsive mitigation.
- WAF included (no extra WAF charges).

## Pros
- Standard tier is free and automatic.
- Advanced provides financial and technical support during attacks.
- Integrated with AWS infrastructure — no additional setup for Standard.

## Cons
- Standard only covers Layer 3/4.
- Advanced is expensive ($3,000/month + data transfer).
- Advanced requires 1-year commitment.

## Pricing Model
- **Standard**: Free.
- **Advanced**: $3,000/month + data transfer out fees.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| CloudFront | DDoS protection at the edge |
| Route 53 | DNS-level DDoS protection |
| ELB | Load balancer DDoS protection |
| WAF | Layer 7 protection (included with Advanced) |
| Global Accelerator | DDoS protection for anycast IPs |

## Exam Tips
- **Shield Standard** = free, automatic, Layer 3/4 protection. Always enabled.
- **Shield Advanced** = $3,000/month, Layer 3/4/7, DRT access, cost protection.
- **"DDoS protection"** with budget constraints = Shield Standard (free).
- **"24/7 DDoS response team"** = Shield Advanced.
- **"Cost protection during DDoS"** = Shield Advanced (AWS credits scaling costs).
- Shield Advanced **includes WAF** at no extra charge on protected resources.
