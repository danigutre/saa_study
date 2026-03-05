---
service: "Amazon Route 53"
service_code: "route-53"
category: "Networking"
aws_url: "https://docs.aws.amazon.com/route53/"
exam_weight: "high"
---

# Amazon Route 53

## Overview
Amazon Route 53 is a highly available, scalable DNS web service. It performs domain registration, DNS routing, and health checking. It's named after TCP/UDP port 53 (DNS). Route 53 offers 100% availability SLA.

## Exam Relevance
- DNS routing policies for HA, performance, and disaster recovery.
- Health checks and failover.
- Alias records vs CNAME.
- Frequently combined with ELB, CloudFront, and S3.

## Key Features
- **Hosted Zones**: Public (internet-facing) and Private (VPC-only).
- **Record Types**: A, AAAA, CNAME, MX, NS, TXT, SRV, Alias.
- **Alias Records**: AWS-specific; map to AWS resources (ELB, CloudFront, S3, etc.) without charge for queries and at the zone apex.
- **Health Checks**: Monitor endpoints, other health checks, or CloudWatch alarms.

### Routing Policies

| Policy | Description | Use Case |
|--------|-------------|----------|
| **Simple** | Single resource, no health check | Basic single-server |
| **Weighted** | Split traffic by percentage | A/B testing, gradual migration |
| **Latency-based** | Route to lowest-latency region | Global applications |
| **Failover** | Active-passive with health checks | Disaster recovery |
| **Geolocation** | Route by user's geographic location | Content localization, compliance |
| **Geoproximity** | Route by geographic proximity (with bias) | Shift traffic between regions |
| **Multi-value answer** | Return multiple healthy IPs | Simple load balancing (not ELB replacement) |

## Pros
- 100% availability SLA.
- Rich routing policies for complex architectures.
- Alias records are free and work at zone apex.
- Integrated health checks with automatic failover.

## Cons
- DNS TTL means changes aren't instant.
- No built-in DDoS protection (use Shield).
- Pricing per hosted zone + per million queries.
- Geolocation requires explicit configuration for every region/country.

## Pricing Model
- **Hosted zones**: $0.50/month per zone.
- **Queries**: $0.40 per million (standard); $0.60 per million (latency-based).
- **Alias queries to AWS resources**: Free.
- **Health checks**: $0.50–$2.00/month per check.
- **Domain registration**: Per domain/year (varies by TLD).

## Throughput & Limits

| Limit | Value |
|-------|-------|
| Hosted zones per account | 500 (soft limit) |
| Records per hosted zone | 10,000 (soft limit) |
| Health checks per account | 200 (soft limit) |
| DNS query timeout | Typically < 100 ms |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| ELB | Alias records to ALB/NLB endpoints |
| CloudFront | Alias to CloudFront distributions |
| S3 | Alias to S3 static website endpoints |
| EC2 | A records to Elastic IPs |
| API Gateway | Alias to custom domain APIs |
| Health Checks | Failover to standby when primary is unhealthy |

## Exam Tips
- **Alias vs CNAME**: Alias works at zone apex (e.g., example.com), is free, and is AWS-specific. CNAME cannot be at zone apex.
- **Failover routing** = active-passive DR. Primary responds unless health check fails → failover to secondary.
- **Latency-based routing** = route users to the fastest region. NOT geolocation.
- **Geolocation** = route by user's country/continent. **Geoproximity** = route by closest region + bias.
- **Weighted routing** = gradual migration (e.g., 90% old, 10% new).
- **Multi-value answer** ≠ load balancer. It returns multiple IPs with health checks — client chooses.
- **Private Hosted Zones** = DNS resolution within VPCs only (not internet).
- **Health checks** can monitor: endpoint (IP/domain), other health checks (calculated), CloudWatch alarm.
- Route 53 is a **global service** — not tied to a region.
