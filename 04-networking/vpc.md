---
service: "Amazon Virtual Private Cloud"
service_code: "vpc"
category: "Networking"
aws_url: "https://docs.aws.amazon.com/vpc/"
exam_weight: "high"
---

# Amazon VPC

## Overview
A VPC is a logically isolated virtual network within AWS where you launch resources. You control IP addressing, subnets, route tables, gateways, and security. Every AWS account comes with a default VPC in each region, but production environments use custom VPCs.

## Exam Relevance
- Foundational to almost every architecture question.
- Subnets (public/private), route tables, NAT, security groups, NACLs, VPC peering, endpoints.
- Heavily tested in the Security domain (30%).

## Key Features
- **CIDR blocks**: Define IP range (e.g., 10.0.0.0/16). Supports IPv4 and IPv6.
- **Subnets**: Subdivide VPC across AZs. Public (IGW route) or private (no IGW route).
- **Internet Gateway (IGW)**: Enables internet access for public subnets.
- **NAT Gateway**: Enables outbound internet for private subnets (managed, AZ-specific).
- **NAT Instance**: Self-managed EC2 for NAT (legacy, cheaper, less recommended).
- **Route Tables**: Control traffic routing per subnet.
- **Security Groups**: Stateful firewall at the instance/ENI level. Allow rules only.
- **Network ACLs (NACLs)**: Stateless firewall at the subnet level. Allow and deny rules.
- **VPC Peering**: 1-to-1 connection between two VPCs (no transitive routing).
- **VPC Endpoints**:
  - **Gateway Endpoint**: Free. For S3 and DynamoDB. Route table entry.
  - **Interface Endpoint (PrivateLink)**: ENI in your subnet. For most other services. Costs money.
- **Flow Logs**: Capture IP traffic metadata to CloudWatch Logs, S3, or Kinesis Firehose.
- **VPC Sharing (RAM)**: Share subnets across accounts using Resource Access Manager.

## Security Groups vs NACLs

| Feature | Security Group | NACL |
|---------|---------------|------|
| Level | Instance/ENI | Subnet |
| Stateful | Yes (return traffic auto-allowed) | No (must explicitly allow return) |
| Rules | Allow only | Allow and Deny |
| Evaluation | All rules evaluated | Rules evaluated in order (lowest number first) |
| Default | Deny all inbound, allow all outbound | Allow all inbound and outbound |

## Pros
- Complete network isolation and control.
- Granular security with SGs and NACLs.
- VPC endpoints keep traffic private (no internet traversal).
- Flow Logs for network monitoring and forensics.

## Cons
- Complex to design for multi-tier, multi-account architectures.
- NAT Gateway costs can add up (~$0.045/hr + data processing).
- VPC peering doesn't scale well (no transitive) — use Transit Gateway.
- IPv6 support varies by service.

## Pricing Model
- **VPC itself**: Free.
- **NAT Gateway**: Per hour + per GB processed.
- **Interface Endpoints**: Per hour + per GB processed.
- **Gateway Endpoints**: Free.
- **VPC Peering**: Free (data transfer costs apply).
- **Flow Logs**: CloudWatch Logs or S3 storage costs.

## Throughput & Limits

| Limit | Value |
|-------|-------|
| VPCs per region | 5 (soft limit) |
| Subnets per VPC | 200 |
| Security groups per VPC | 2,500 |
| Rules per security group | 60 inbound + 60 outbound |
| NACLs per VPC | 200 |
| Route tables per VPC | 200 |
| IGW per VPC | 1 |
| NAT Gateways per AZ | 5 |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| EC2 | All instances run in VPC subnets |
| ELB | Load balancers deployed in VPC subnets |
| RDS | Database instances in private subnets |
| Lambda | VPC-attached functions access private resources |
| Transit Gateway | Hub-and-spoke multi-VPC connectivity |
| Direct Connect | Private connection from on-premises to VPC |
| PrivateLink | Interface Endpoints for private service access |
| CloudWatch | Flow Logs destination |

## Exam Tips
- **Public subnet** = route table has 0.0.0.0/0 → IGW. **Private subnet** = no such route.
- **NAT Gateway** must be in a **public subnet** with an Elastic IP. Private subnet routes 0.0.0.0/0 → NAT GW.
- **NAT Gateway** is AZ-specific. For HA, deploy one per AZ.
- **Security Groups are stateful**: If you allow inbound port 80, the response is automatically allowed out.
- **NACLs are stateless**: Must explicitly allow both inbound and outbound (including ephemeral ports).
- **VPC Peering** is NOT transitive: A↔B and B↔C does NOT mean A↔C. Use Transit Gateway.
- **Gateway Endpoint (S3, DynamoDB)** = free, route table based. **Interface Endpoint** = ENI, costs money.
- **Bastion Host**: EC2 in public subnet to SSH into private instances. Alternative: Systems Manager Session Manager (no bastion needed).
- **VPC Flow Logs** capture metadata only (source/dest IP, ports, action). Not packet contents.
- **DNS in VPC**: Enable DNS resolution + DNS hostnames for Route 53 private hosted zones.
