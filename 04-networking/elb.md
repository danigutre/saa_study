---
service: "Elastic Load Balancing"
service_code: "elb"
category: "Networking"
aws_url: "https://docs.aws.amazon.com/elasticloadbalancing/"
exam_weight: "high"
---

# Elastic Load Balancing (ELB)

## Overview
ELB distributes incoming traffic across multiple targets (EC2, containers, Lambda, IPs) in one or more AZs. There are four types: Application Load Balancer (ALB), Network Load Balancer (NLB), Gateway Load Balancer (GLB), and Classic Load Balancer (CLB, legacy).

## Exam Relevance
- Choosing the right load balancer type (ALB vs NLB vs GLB).
- Cross-zone load balancing, sticky sessions, SSL termination.
- Integration with Auto Scaling, Route 53, and WAF.

## Key Features

### ALB (Application Load Balancer — Layer 7)
- HTTP/HTTPS traffic routing.
- Path-based and host-based routing.
- Target groups: EC2 instances, containers, Lambda, IPs.
- Native HTTP/2, WebSocket support.
- WAF integration.
- Authentication (Cognito, OIDC).
- Lambda target support.

### NLB (Network Load Balancer — Layer 4)
- TCP, UDP, TLS traffic.
- Ultra-low latency (~100 microseconds).
- Static IP per AZ (Elastic IP support).
- Millions of requests per second.
- Source IP preservation.
- TLS termination.

### GLB (Gateway Load Balancer — Layer 3)
- Transparent network gateway + load balancer.
- For third-party virtual appliances (firewalls, IDS/IPS).
- GENEVE protocol encapsulation.

## ALB vs NLB vs GLB

| Feature | ALB | NLB | GLB |
|---------|-----|-----|-----|
| Layer | 7 (HTTP/HTTPS) | 4 (TCP/UDP/TLS) | 3 (IP) |
| Latency | Mid | Ultra-low | Mid |
| Static IP | No (use Global Accelerator) | Yes | No |
| Targets | EC2, IP, Lambda, containers | EC2, IP, ALB | EC2, IP |
| Routing | Path, host, header, query string | Port | N/A |
| TLS termination | Yes | Yes | No |
| WAF | Yes | No | No |
| Use case | Web apps, microservices | Gaming, IoT, financial | Network appliances |

## Pros
- Fully managed, highly available, auto-scaling.
- Health checks at target and group level.
- Cross-zone load balancing for even distribution.
- ALB: Rich routing rules (path, host, header, IP).
- NLB: Extreme performance and static IPs.

## Cons
- ALB adds latency compared to NLB.
- NLB doesn't support advanced L7 routing or WAF.
- GLB adds complexity for simple workloads.
- Cost per LCU/NLCU can add up at scale.

## Pricing Model
- **Hourly charge**: Per hour the load balancer runs.
- **LCU (ALB)**: Based on new connections, active connections, bandwidth, and rule evaluations.
- **NLCU (NLB)**: Based on new connections, active connections, and bandwidth.
- **Cross-zone data transfer**: Free for ALB; charged for NLB.

## Throughput & Limits

| Limit | Value |
|-------|-------|
| ALB targets per target group | 1,000 |
| NLB connections | Millions per second |
| ALB rules per listener | 100 |
| AZs per load balancer | Up to all AZs in region |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| Auto Scaling | Register/deregister instances automatically |
| EC2 | Primary targets for load balancing |
| ECS / EKS | ALB for dynamic port mapping; NLB for TCP services |
| Lambda | ALB can target Lambda functions |
| WAF | ALB integrates with WAF for web protection |
| ACM | SSL/TLS certificates for HTTPS listeners |
| Route 53 | Alias records pointing to ELB |
| CloudWatch | Metrics (request count, latency, 5xx errors) |
| Global Accelerator | Static IPs for ALB |

## Exam Tips
- **HTTP/HTTPS routing** = ALB. **TCP/UDP or static IP** = NLB. **Network appliances** = GLB.
- **ALB** supports **Lambda as a target** — good for serverless web apps.
- **NLB** preserves **source IP** by default. ALB uses X-Forwarded-For header.
- **Cross-zone load balancing**: ALB = enabled by default (free). NLB = disabled by default (charged if enabled).
- **Sticky sessions** (session affinity): ALB supports cookie-based (custom or app). NLB supports source IP.
- **SSL/TLS termination** at the load balancer: Offloads encryption from targets. Uses ACM certificates.
- **Connection draining** (deregistration delay): Allows in-flight requests to complete before deregistering.
- **ALB + Cognito** = built-in user authentication for web apps.
- **NLB + ALB**: You can put an NLB in front of ALB for static IPs + L7 routing.
