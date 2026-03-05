---
service: "AWS Direct Connect"
service_code: "direct-connect"
category: "Networking"
aws_url: "https://docs.aws.amazon.com/directconnect/"
exam_weight: "medium"
---

# AWS Direct Connect

## Overview
AWS Direct Connect provides a dedicated private network connection from your on-premises data center to AWS. It bypasses the public internet, providing consistent low latency, higher bandwidth, and potentially lower data transfer costs.

## Exam Relevance
- Hybrid cloud connectivity.
- Compare with VPN (encrypted, uses internet, quick to set up).
- Direct Connect + VPN for encrypted dedicated link.

## Key Features
- Dedicated connections: 1 Gbps or 10 Gbps.
- Hosted connections: 50 Mbps to 10 Gbps (via partner).
- **Virtual Interfaces (VIFs)**:
  - Public VIF: Access all AWS public services.
  - Private VIF: Access VPC via private IP.
  - Transit VIF: Access VPCs via Transit Gateway.
- **Direct Connect Gateway**: Connect to VPCs in multiple regions through a single DX connection.
- **Link Aggregation Groups (LAG)**: Bundle multiple connections for redundancy.
- **MACsec encryption**: Layer 2 encryption on dedicated connections.

## Pros
- Consistent performance (not subject to internet variability).
- Higher bandwidth (up to 100 Gbps with LAG).
- Reduced data transfer costs (lower rates than internet).
- Private connectivity — traffic doesn't traverse public internet.

## Cons
- **Long setup time**: Weeks to months for physical installation.
- **No built-in encryption**: Use VPN over DX for encryption (or MACsec).
- **No redundancy by default**: Single point of failure. Must order second connection for HA.
- **High cost**: Port fee + data transfer + partner colocation fees.

## Pricing Model
- **Port hours**: Per hour based on speed and location.
- **Data transfer out**: Per GB (lower rates than internet transfer).
- **Data transfer in**: Free.
- **Hosted connections**: Through partner pricing.

## Throughput & Limits

| Limit | Value |
|-------|-------|
| Dedicated connection | 1 Gbps or 10 Gbps |
| Hosted connection | 50 Mbps to 10 Gbps |
| LAG maximum | 4 connections |
| Max throughput (LAG) | 40 Gbps (4 x 10 Gbps) |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| VPC | Private VIF to access VPC resources |
| Transit Gateway | Transit VIF for multi-VPC access |
| VPN | Encrypt traffic over Direct Connect |
| Direct Connect Gateway | Multi-region connectivity |
| S3 | Access via Public VIF for large data transfers |

## Exam Tips
- **"Dedicated connection"** or **"consistent latency"** or **"high bandwidth to AWS"** = Direct Connect.
- **VPN** = quick to set up, encrypted, uses internet. **DX** = weeks to set up, not encrypted by default, dedicated line.
- **DX + VPN** = encrypted private connection (for compliance requiring encryption in transit).
- **Resilience**: Single DX = single point of failure. For HA, use 2 DX connections at different locations.
- **Direct Connect Gateway** enables access to VPCs in multiple regions from a single DX.
- **Transit VIF + Transit Gateway** is the scalable pattern for DX to many VPCs.
- **Failover pattern**: DX as primary, VPN as backup (different paths for resilience).
