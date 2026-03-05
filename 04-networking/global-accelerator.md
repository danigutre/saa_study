---
service: "AWS Global Accelerator"
service_code: "global-accelerator"
category: "Networking"
aws_url: "https://docs.aws.amazon.com/global-accelerator/"
exam_weight: "medium"
---

# AWS Global Accelerator

## Overview
AWS Global Accelerator routes traffic through the AWS global network (backbone) instead of the public internet. It provides two static anycast IPs that act as a fixed entry point to your application. Traffic enters the nearest AWS edge location and travels over the fast AWS backbone to your endpoints.

## Exam Relevance
- Improve performance for global TCP/UDP applications.
- Differentiate from CloudFront (caching) vs Global Accelerator (network optimization).
- Health-based failover across regions.

## Key Features
- **Static anycast IPs**: Two IPs that work globally. No DNS changes needed for failover.
- **Endpoint groups**: Per-region grouping of endpoints (EC2, ALB, NLB, Elastic IPs).
- **Health checks**: Automatic failover to healthy endpoints in seconds.
- **Traffic dials**: Control % of traffic to each endpoint group.
- **Client affinity**: Route same client to same endpoint.
- Uses **AWS global backbone** — avoids internet hops.

## Pros
- Consistent, predictable global performance.
- Static IPs simplify DNS and whitelisting.
- Instant regional failover based on health checks.
- Works for any TCP/UDP application (not just HTTP).

## Cons
- Does NOT cache content (use CloudFront for caching).
- More expensive than standard internet routing.
- Overkill for single-region applications.

## Pricing Model
- **Fixed fee**: Per accelerator per hour.
- **Data transfer premium**: Per GB (DT Premium charge on top of standard).

## Throughput & Limits
- Supports millions of requests per second.
- Two static anycast IPs per accelerator.
- Up to 10 endpoint groups (one per region).

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| ALB | Endpoint target for HTTP/HTTPS |
| NLB | Endpoint target for TCP/UDP |
| EC2 | Endpoint target via Elastic IP |
| Route 53 | Can work together but GA handles failover independently |
| Shield Advanced | DDoS protection for GA static IPs |

## Exam Tips
- **CloudFront** = caching at edge (HTTP/HTTPS). **Global Accelerator** = network optimization (TCP/UDP, no caching).
- **"Static IPs"** + **"global performance"** = Global Accelerator.
- **"Non-HTTP/HTTPS traffic"** (gaming, VoIP, IoT) = Global Accelerator (CloudFront is HTTP only).
- **Blue/Green deployments**: Use traffic dials to shift traffic between regions (e.g., 0% old, 100% new).
- **Failover**: If an endpoint fails health check, GA reroutes to next healthy endpoint in seconds.
- GA provides static IPs — useful for firewall whitelisting (vs ALB which has changing IPs).
