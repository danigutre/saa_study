---
service: "Amazon CloudFront"
service_code: "cloudfront"
category: "Networking"
aws_url: "https://docs.aws.amazon.com/cloudfront/"
exam_weight: "high"
---

# Amazon CloudFront

## Overview
Amazon CloudFront is a global Content Delivery Network (CDN) that caches content at 400+ edge locations worldwide. It accelerates delivery of static and dynamic web content, APIs, and video streaming by serving from edge locations closest to users.

## Exam Relevance
- Caching static content from S3, accelerating dynamic content.
- Origin Access Control (OAC) for securing S3 origins.
- SSL/TLS with ACM certificates.
- Geo-restriction, signed URLs/cookies, and Lambda@Edge.

## Key Features
- **Edge Locations**: 400+ globally. Content cached at the edge.
- **Origins**: S3, EC2, ALB, API Gateway, custom HTTP servers.
- **Origin Access Control (OAC)**: Restrict S3 access to CloudFront only (replaces OAI).
- **Cache Behaviors**: Different caching rules per URL path pattern.
- **SSL/TLS**: Free ACM certificates. Custom domain HTTPS.
- **Geo-Restriction**: Allowlist or blocklist by country.
- **Signed URLs / Signed Cookies**: Time-limited, secure access to content.
- **Lambda@Edge**: Run Lambda at edge locations (viewer request/response, origin request/response).
- **CloudFront Functions**: Lightweight functions for simple request/response manipulation.
- **Field-Level Encryption**: Encrypt specific POST fields at the edge.
- **Real-time Logs**: Stream access logs to Kinesis Data Streams.

## Pros
- Dramatically reduces latency for global users.
- Reduces load on origin servers.
- DDoS protection (integrated with Shield Standard, works with Shield Advanced + WAF).
- Free ACM certificates for HTTPS.
- Rich caching and security features.

## Cons
- Cache invalidation has a cost ($) and propagation delay.
- Complex cache key management for dynamic content.
- Debugging cached vs non-cached behavior can be tricky.
- Regional edge caches add an additional layer of complexity.

## Pricing Model
- **Data transfer out**: Per GB (varies by region). First 1 TB/month free.
- **HTTP/HTTPS requests**: Per 10,000 requests.
- **Invalidation requests**: First 1,000/month free; $0.005 per path after.
- **Lambda@Edge**: Per request + duration.
- **CloudFront Functions**: Per million invocations.
- **Origin Shield**: Per request (optional caching layer to reduce origin load).

## Throughput & Limits

| Limit | Value |
|-------|-------|
| Edge locations | 400+ globally |
| Max file size | 30 GB (via S3 origin) |
| Cache behaviors per distribution | 25 (soft limit) |
| Invalidation paths | 3,000 in progress simultaneously |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| S3 | Most common origin. OAC for secure access |
| ALB | Origin for dynamic content |
| ACM | Free SSL/TLS certificates (must be in us-east-1) |
| WAF | Web application firewall at the edge |
| Shield | DDoS protection (Standard = free, Advanced = paid) |
| Lambda@Edge | Custom logic at edge locations |
| Route 53 | Alias record to CloudFront distribution |

## Exam Tips
- **"Reduce latency for global users"** + **"static content"** = CloudFront.
- **OAC** (Origin Access Control) = ensure S3 is only accessed via CloudFront.
- **ACM certificate must be in us-east-1** for CloudFront (even if your resources are elsewhere).
- **Signed URLs** = single file access. **Signed Cookies** = multiple file access.
- **CloudFront vs Global Accelerator**: CloudFront = caching at edge. GA = no caching, optimizes dynamic TCP/UDP traffic over AWS backbone.
- **CloudFront + S3** is the standard pattern for static website hosting with HTTPS.
- **Lambda@Edge** for complex logic (authentication, header manipulation). **CloudFront Functions** for simple tasks (URL rewrite, header add).
- **Geo-restriction** for content compliance (block/allow by country).
- **Cache Hit Ratio**: Improve by using consistent query strings, Origin Shield, and longer TTL.
- **Origin failover**: Configure an origin group with primary + secondary origins for HA.
