---
service: "AWS Snow Family"
service_code: "snow-family"
category: "Storage"
aws_url: "https://docs.aws.amazon.com/snowball/"
exam_weight: "medium"
---

# AWS Snow Family

## Overview
The AWS Snow Family consists of physical devices for offline data transfer and edge computing. When network transfer is impractical (petabytes of data, limited bandwidth, remote locations), Snow devices physically ship data to/from AWS.

## Exam Relevance
- "Petabytes of data", "limited bandwidth", "weeks to transfer over network."
- Know the three device types and their capacities.
- Edge computing use cases (Snowcone, Snowball Edge).

## Key Features

| Device | Storage Capacity | Compute | Use Case |
|--------|-----------------|---------|----------|
| **Snowcone** | 8 TB HDD / 14 TB SSD | 2 vCPU, 4 GB RAM | Small, portable, rugged edge + transfer |
| **Snowball Edge Storage Optimized** | 80 TB | 40 vCPU, 80 GB RAM | Large data transfers + edge compute |
| **Snowball Edge Compute Optimized** | 42 TB | 52 vCPU, 208 GB RAM, optional GPU | Heavy edge compute + storage |
| **Snowmobile** | 100 PB | None | Exabyte-scale data migration |

- All devices support encryption (KMS).
- Snowball Edge can run EC2 instances and Lambda locally.
- OpsHub GUI for device management.
- Devices are shipped to/from AWS — AWS wipes after transfer.

## Pros
- Solves the problem of moving massive data when bandwidth is insufficient.
- Encrypted in transit and at rest (tamper-resistant, KMS-managed).
- Edge computing capabilities on Snowball Edge.
- Snowmobile for truly massive migrations.

## Cons
- Physical shipping adds days to transfer time.
- Device rental and shipping costs.
- Not for real-time or continuous data transfer.
- Snowmobile requires significant logistics.

## Pricing Model
- **Device rental**: Per-job fee (includes device, shipping, 10 days of usage).
- **Extra days**: Daily charge beyond included period.
- **Data transfer**: INTO AWS from Snow device is free. OUT of AWS is charged.
- **Snowmobile**: Custom pricing based on scale.

## Throughput & Limits

| Metric | Value |
|--------|-------|
| Snowcone | 8-14 TB per device |
| Snowball Edge | 42-80 TB per device |
| Snowmobile | Up to 100 PB per truck |
| Cluster | Up to 15 Snowball Edge devices |

## Synergies

| Partner Service | Integration Description |
|-----------------|------------------------|
| S3 | Primary destination for Snow data import |
| S3 Glacier | Can import directly into Glacier |
| EC2 | Run EC2 AMIs on Snowball Edge |
| Lambda | Run Lambda functions on Snowball Edge |
| OpsHub | GUI management tool |
| DataSync | Online agent on Snowcone for network transfer |

## Exam Tips
- **Rule of thumb**: If network transfer would take > 1 week, consider Snow Family.
- **Snowcone** = smallest, most portable. Can ship or use **DataSync agent** for online transfer.
- **Snowball Edge** = most common exam answer for large offline data transfer.
- **Snowmobile** = exabyte scale. Only considered for > 10 PB.
- **All Snow devices encrypt data** with KMS keys.
- Snow devices import data to **S3**. Cannot import directly to EFS or EBS.
- **Snowball Edge** supports clustering (up to 15) for larger local storage needs.
- Edge computing: Snowball Edge can run **EC2 instances** and **Lambda functions** at the edge.
