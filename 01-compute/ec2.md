---
service: "Amazon Elastic Compute Cloud"
service_code: "ec2"
category: "Compute"
aws_url: "https://docs.aws.amazon.com/ec2/"
exam_weight: "high"
---

# Amazon EC2

## Overview
Amazon EC2 provides resizable virtual servers (instances) in the cloud. You choose the instance type, OS, storage, and networking configuration. EC2 is the most fundamental compute service in AWS and the backbone of most architectures on the exam.

## Exam Relevance
- Appears in all 4 exam domains.
- Questions focus on choosing the right instance type, purchasing option, placement group, and storage.
- Often combined with Auto Scaling, ELB, and EBS.

## Key Features
- Wide range of instance families (General Purpose, Compute Optimized, Memory Optimized, Storage Optimized, Accelerated Computing).
- Multiple purchasing options: On-Demand, Reserved, Savings Plans, Spot, Dedicated Hosts, Dedicated Instances.
- Placement groups: Cluster (low latency), Spread (high availability), Partition (large distributed workloads).
- User data scripts for bootstrap automation.
- Instance metadata service (IMDS) at 169.254.169.254.
- Elastic Network Interfaces (ENIs) for multiple IPs and network segmentation.
- Hibernate support — saves RAM to EBS and resumes.

## Instance Families (Mnemonic: "FIGHT DR MC PXZ")

| Family | Code | Optimized For | Example Use Case |
|--------|------|---------------|------------------|
| General Purpose | t3, m5, m6i | Balanced | Web servers, small DBs |
| Compute Optimized | c5, c6i | CPU | Batch processing, ML inference |
| Memory Optimized | r5, r6i, x1 | RAM | In-memory DBs, real-time analytics |
| Storage Optimized | i3, d2, h1 | Disk I/O | Data warehousing, log processing |
| Accelerated Computing | p4, g5, inf1 | GPU/FPGA | ML training, video encoding |

## Purchasing Options

| Option | Discount | Commitment | Best For |
|--------|----------|------------|----------|
| On-Demand | 0% | None | Unpredictable, short-term workloads |
| Reserved (1yr/3yr) | Up to 72% | 1 or 3 years | Steady-state, predictable workloads |
| Savings Plans | Up to 72% | $/hr commitment | Flexible across instance types |
| Spot | Up to 90% | None (can be interrupted) | Fault-tolerant, flexible workloads |
| Dedicated Host | Varies | Per-host billing | Licensing compliance (BYOL) |
| Dedicated Instance | Varies | Instance-level isolation | Compliance, no shared hardware |

## Pros
- Maximum control over OS, networking, and storage.
- Widest selection of instance types for any workload.
- Mature ecosystem with extensive tooling.
- Supports both Linux and Windows.

## Cons
- You manage patching, scaling, and availability (vs serverless).
- Idle instances still cost money.
- Capacity planning required (or use Auto Scaling).

## Pricing Model
- **On-Demand**: Per-second billing (Linux) or per-hour (Windows). No upfront cost.
- **Reserved**: Upfront (all, partial, or no upfront) + reduced hourly rate.
- **Spot**: Variable pricing based on supply/demand. Up to 90% off On-Demand.
- Data transfer: Free inbound; outbound charged per GB.
- EBS volumes billed separately.

## Throughput & Limits
- Network bandwidth depends on instance type (up to 100 Gbps on large instances).
- EBS-optimized instances provide dedicated throughput to EBS.
- Default limit: 20 On-Demand instances per region (soft limit, can be increased).
- Placement groups can enhance network performance (10 Gbps single-flow in Cluster).

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| Auto Scaling | Automatically scale EC2 fleet based on demand |
| ELB | Distribute traffic across EC2 instances |
| EBS | Block storage volumes attached to EC2 |
| Systems Manager | Patch, manage, and run commands on instances |
| CloudWatch | Monitor CPU, network, disk metrics; trigger alarms |
| IAM | Instance profiles provide role-based access |
| VPC | EC2 instances run inside VPC subnets |

## Exam Tips
- **Spot Instances** = "cost-effective" + "fault-tolerant" + "can handle interruptions."
- **Reserved/Savings Plans** = "steady-state" + "predictable" + "cost savings."
- **Dedicated Hosts** = "bring your own license" or "per-socket/per-core licensing."
- **Placement Groups**: Cluster = HPC, Spread = max 7 per AZ for HA, Partition = Hadoop/Kafka.
- **User data** runs only at first boot by default. Use cloud-init for every boot.
- **Instance Store** = ephemeral. Data lost on stop/terminate. Use for temp/cache/scratch.
- **Hibernate** = saves RAM to EBS root volume (must be encrypted, must be enabled at launch).
- T3/T3a instances use **CPU credits** — know the difference between standard and unlimited mode.
