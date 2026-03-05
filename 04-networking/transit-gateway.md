---
service: "AWS Transit Gateway"
service_code: "transit-gateway"
category: "Networking"
aws_url: "https://docs.aws.amazon.com/vpc/latest/tgw/"
exam_weight: "medium"
---

# AWS Transit Gateway

## Overview
AWS Transit Gateway acts as a regional hub that connects VPCs, VPN connections, and Direct Connect gateways through a single central point. It simplifies network architecture by replacing complex VPC peering meshes with a hub-and-spoke model.

## Exam Relevance
- Multi-VPC and multi-account connectivity.
- Replace complex VPC peering with a scalable hub.
- Combine with Direct Connect and VPN.

## Key Features
- Hub-and-spoke model: Attach VPCs, VPNs, and Direct Connect.
- **Route tables**: Control traffic flow between attachments.
- **Peering**: Transit Gateway peering across regions.
- **Multicast**: Support for multicast traffic.
- **Equal-Cost Multi-Path (ECMP)**: Aggregate VPN bandwidth.
- Supports thousands of VPCs.
- Cross-account sharing via Resource Access Manager (RAM).

## Pros
- Simplifies multi-VPC networking dramatically.
- Transitive routing (unlike VPC peering).
- Scales to thousands of attachments.
- Centralized routing and security.

## Cons
- Per-attachment and per-GB data processing charges.
- Adds a hop (slight latency increase vs direct VPC peering).
- Regional — need peering for cross-region connectivity.
- More complex to troubleshoot than simple VPC peering.

## Pricing Model
- **Attachment fee**: Per hour per attachment (VPC, VPN, DX, peering).
- **Data processing**: Per GB of data processed through Transit Gateway.

## Throughput & Limits

| Limit | Value |
|-------|-------|
| Attachments per TGW | 5,000 |
| Routes per route table | 10,000 |
| Bandwidth per VPC attachment | Up to 50 Gbps |
| Bandwidth per VPN (ECMP) | Up to 50 Gbps aggregated |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| VPC | Attach VPCs to central hub |
| VPN | Site-to-site VPN terminates at TGW |
| Direct Connect | Transit VIF connects DX to TGW |
| RAM | Share TGW across AWS accounts |
| Network Firewall | Inspect traffic passing through TGW |

## Exam Tips
- **"Connect multiple VPCs"** + **"simplify networking"** = Transit Gateway.
- **VPC Peering** is 1-to-1, non-transitive, cheaper. **TGW** is hub-and-spoke, transitive, costlier.
- **TGW + VPN with ECMP** = aggregate VPN bandwidth (e.g., 4 tunnels = 4x bandwidth).
- **Cross-region**: Use Transit Gateway peering (not to be confused with VPC peering).
- **Shared via RAM**: One account owns, others attach their VPCs — great for Organizations.
- Choose TGW when you have **>3 VPCs** or need transitive routing.
