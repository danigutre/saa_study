---
service: "AWS Site-to-Site VPN"
service_code: "vpn"
category: "Networking"
aws_url: "https://docs.aws.amazon.com/vpn/"
exam_weight: "medium"
---

# AWS Site-to-Site VPN

## Overview
AWS Site-to-Site VPN creates an encrypted IPsec tunnel between your on-premises network and AWS VPC over the public internet. It provides a quick, cost-effective way to extend your network to AWS without dedicated hardware.

## Exam Relevance
- Compare with Direct Connect (dedicated, not encrypted, slower setup).
- VPN as backup for Direct Connect.
- VPN with Transit Gateway for multi-VPC connectivity.

## Key Features
- **IPsec encrypted tunnels** (2 tunnels per connection for redundancy).
- **Virtual Private Gateway (VGW)**: AWS-side VPN termination on a VPC.
- **Customer Gateway (CGW)**: Your on-premises VPN device.
- **Transit Gateway VPN**: Terminate VPN on TGW for multi-VPC access.
- **Accelerated VPN**: Uses Global Accelerator for faster internet path.
- **CloudHub**: Hub-and-spoke VPN between multiple sites through a VGW.

## Pros
- Quick to set up (minutes to hours, vs weeks for Direct Connect).
- Encrypted by default (IPsec).
- Cost-effective for moderate bandwidth needs.
- Works over existing internet connection.

## Cons
- Performance depends on internet quality (variable latency).
- Max bandwidth ~1.25 Gbps per VPN tunnel.
- Public internet path — less consistent than Direct Connect.
- Two tunnels can be complex to manage on-premises.

## Pricing Model
- **VPN connection fee**: Per hour per connection (~$0.05/hr).
- **Data transfer out**: Standard AWS rates.
- **Accelerated VPN**: Additional Global Accelerator charges.

## Throughput & Limits

| Limit | Value |
|-------|-------|
| Bandwidth per tunnel | ~1.25 Gbps |
| Tunnels per connection | 2 (active/active or active/passive) |
| VPN connections per VGW | 10 |
| ECMP with TGW | Yes (aggregate multiple VPN tunnels) |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| VPC | VGW attaches to VPC for VPN termination |
| Transit Gateway | Terminate VPN at TGW for multi-VPC |
| Direct Connect | VPN over DX for encrypted dedicated link |
| CloudHub | Connect multiple sites through VGW |
| Global Accelerator | Accelerated VPN for better performance |

## Exam Tips
- **"Quick connectivity to AWS"** + **"encrypted"** = VPN.
- **VPN vs Direct Connect**: VPN = minutes to set up, encrypted, internet. DX = weeks, not encrypted, dedicated.
- **VPN as DX backup**: Common HA pattern — DX primary, VPN failover.
- **Transit Gateway + ECMP**: Aggregate multiple VPN tunnels for higher bandwidth.
- **Accelerated VPN**: Route VPN over AWS backbone (via Global Accelerator) for better performance.
- **CloudHub**: Multiple on-premises sites connect through a single VGW — communication between sites goes through AWS.
