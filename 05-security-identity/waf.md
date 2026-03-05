---
service: "AWS WAF"
service_code: "waf"
category: "Security & Identity"
aws_url: "https://docs.aws.amazon.com/waf/"
exam_weight: "medium"
---

# AWS WAF

## Overview
AWS WAF (Web Application Firewall) protects web applications from common exploits like SQL injection, XSS, and bot attacks. It lets you define rules to allow, block, or count HTTP/HTTPS requests based on conditions.

## Exam Relevance
- Protecting web apps from Layer 7 attacks.
- Integration with ALB, CloudFront, and API Gateway.
- Often combined with Shield for DDoS protection.

## Key Features
- **Web ACLs**: Collections of rules applied to resources.
- **Rules**: Match conditions — IP, geo, string match, regex, SQL injection, XSS.
- **Rate-based rules**: Block IPs exceeding a request threshold.
- **Managed Rule Groups**: Pre-built rules from AWS and AWS Marketplace.
- **Bot Control**: Identify and manage bot traffic.
- **Logging**: Full request logs to S3, CloudWatch Logs, or Kinesis Firehose.

## Pros
- Protects against OWASP Top 10 web vulnerabilities.
- Managed rules reduce configuration burden.
- Rate-based rules for basic DDoS mitigation.
- Pay per rule and per million requests.

## Cons
- Only works with ALB, CloudFront, API Gateway, and AppSync (not NLB or EC2 directly).
- Complex rules can be difficult to manage and test.
- Managed rules cost extra per rule group.

## Pricing Model
- **Web ACL**: $5/month.
- **Rule**: $1/month per rule.
- **Requests**: $0.60 per million requests.
- **Managed Rule Groups**: Varies by provider.
- **Bot Control**: Additional per-request pricing.

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| CloudFront | WAF at the edge for global protection |
| ALB | WAF on Application Load Balancer |
| API Gateway | WAF on REST APIs |
| Shield | Combined DDoS + WAF protection |
| Firewall Manager | Centrally manage WAF across accounts |

## Exam Tips
- **"SQL injection"** or **"XSS"** or **"web application protection"** = WAF.
- **WAF works with**: ALB, CloudFront, API Gateway, AppSync. NOT NLB, NOT EC2 directly.
- **Rate-based rules** = "block IPs that send too many requests" (basic DDoS or brute force).
- **CloudFront + WAF + Shield** = the triple protection pattern.
- **Firewall Manager** deploys WAF rules across multiple accounts in an Organization.
- WAF is **Layer 7** only — for Layer 3/4 protection, use Shield.
