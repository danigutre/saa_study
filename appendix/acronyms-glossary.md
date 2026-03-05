# Acronyms & Glossary

A quick-reference glossary for the SAA-C03 exam.

---

## AWS Service Acronyms

| Acronym | Full Name |
|---------|-----------|
| ACM | AWS Certificate Manager |
| ALB | Application Load Balancer |
| AMI | Amazon Machine Image |
| ASG | Auto Scaling Group |
| CDN | Content Delivery Network |
| CLB | Classic Load Balancer |
| DAX | DynamoDB Accelerator |
| DMS | Database Migration Service |
| DX | Direct Connect |
| EBS | Elastic Block Store |
| EC2 | Elastic Compute Cloud |
| ECR | Elastic Container Registry |
| ECS | Elastic Container Service |
| EFS | Elastic File System |
| EKS | Elastic Kubernetes Service |
| ELB | Elastic Load Balancing |
| EMR | Elastic MapReduce |
| ENI | Elastic Network Interface |
| FSx | Amazon FSx (File System) |
| GLB | Gateway Load Balancer |
| GSI | Global Secondary Index |
| IAM | Identity and Access Management |
| IGW | Internet Gateway |
| KMS | Key Management Service |
| LSI | Local Secondary Index |
| MGN | Application Migration Service |
| MQ | Amazon MQ (Message Queue) |
| NACL | Network Access Control List |
| NAT | Network Address Translation |
| NLB | Network Load Balancer |
| OAC | Origin Access Control |
| OAI | Origin Access Identity (legacy, replaced by OAC) |
| PITR | Point-in-Time Recovery |
| RDS | Relational Database Service |
| RI | Reserved Instance |
| S3 | Simple Storage Service |
| SCT | Schema Conversion Tool |
| SCP | Service Control Policy |
| SG | Security Group |
| SNS | Simple Notification Service |
| SQS | Simple Queue Service |
| SSM | Systems Manager |
| SSO | Single Sign-On (now IAM Identity Center) |
| STS | Security Token Service |
| TGW | Transit Gateway |
| VPC | Virtual Private Cloud |
| VPN | Virtual Private Network |
| WAF | Web Application Firewall |

---

## General Terms

| Term | Definition |
|------|-----------|
| **Availability Zone (AZ)** | Isolated data center within a Region. Multiple AZs per Region. |
| **Region** | Geographic area with multiple AZs (e.g., us-east-1). |
| **Edge Location** | CloudFront cache points (400+ worldwide). |
| **Fault Tolerance** | Ability to continue operating despite component failures. |
| **High Availability (HA)** | Minimizing downtime, typically 99.9%+ uptime. |
| **RPO** | Recovery Point Objective — max acceptable data loss (time). |
| **RTO** | Recovery Time Objective — max acceptable downtime. |
| **IOPS** | Input/Output Operations Per Second. |
| **Throughput** | Amount of data transferred per time unit (MB/s, GB/s). |
| **Latency** | Time delay between request and response. |
| **Eventual Consistency** | Data will become consistent across replicas over time. |
| **Strong Consistency** | Read always returns the most recent write. |
| **CIDR** | Classless Inter-Domain Routing — IP address range notation (e.g., 10.0.0.0/16). |
| **Stateless** | Application doesn't store session data locally. |
| **Stateful** | Application maintains session state. |
| **Lift and Shift** | Migration strategy: move as-is without changes (Rehost). |
| **Serverless** | No infrastructure to manage; pay per use. |
| **IaC** | Infrastructure as Code (CloudFormation, Terraform). |
| **ETL** | Extract, Transform, Load — data processing pipeline. |
| **OLTP** | Online Transaction Processing (RDS, Aurora, DynamoDB). |
| **OLAP** | Online Analytical Processing (Redshift, Athena). |
| **MPP** | Massively Parallel Processing (Redshift). |
| **CDN** | Content Delivery Network (CloudFront). |
| **FIPS 140-2** | Federal Information Processing Standard for cryptographic modules. |
| **TLS/SSL** | Transport Layer Security / Secure Sockets Layer — encryption in transit. |
| **SSE** | Server-Side Encryption. |
| **CSE** | Client-Side Encryption. |
| **SAML** | Security Assertion Markup Language — federation protocol. |
| **OIDC** | OpenID Connect — identity layer on OAuth 2.0. |
| **MFA** | Multi-Factor Authentication. |
| **DDoS** | Distributed Denial of Service attack. |
| **PII** | Personally Identifiable Information. |
| **PHI** | Protected Health Information. |
| **SLA** | Service Level Agreement. |

---

## Disaster Recovery Strategies (Fastest Recovery → Cheapest)

| Strategy | RTO | RPO | Cost | Description |
|----------|-----|-----|------|-------------|
| **Multi-Site Active-Active** | ~0 | ~0 | $$$$ | Full production in multiple regions |
| **Warm Standby** | Minutes | Seconds | $$$ | Scaled-down copy running in DR region |
| **Pilot Light** | 10s of minutes | Minutes | $$ | Core components running, scale up on failover |
| **Backup & Restore** | Hours | Hours | $ | Restore from backups in DR region |

---

## S3 Object Naming

| Feature | Syntax / Example |
|---------|-----------------|
| Bucket name | `my-bucket` (globally unique, 3–63 chars, lowercase) |
| Object key | `folder/subfolder/file.txt` (up to 1,024 bytes) |
| ARN | `arn:aws:s3:::my-bucket/folder/*` |
| S3 URI | `s3://my-bucket/folder/file.txt` |
| HTTPS URL | `https://my-bucket.s3.amazonaws.com/file.txt` |

---

## Key Port Numbers

| Port | Protocol/Service |
|------|-----------------|
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |
| 3306 | MySQL/Aurora |
| 5432 | PostgreSQL |
| 1433 | Microsoft SQL Server |
| 1521 | Oracle |
| 6379 | Redis |
| 11211 | Memcached |
| 27017 | MongoDB/DocumentDB |

---

## Common Exam Number Limits

| Limit | Value |
|-------|-------|
| S3 object max size | 5 TB |
| S3 single PUT max | 5 GB |
| S3 multipart threshold | 100 MB recommended, required >5 GB |
| EBS max size (gp3/io2) | 16 TiB |
| EBS gp3 max IOPS | 16,000 |
| EBS io2 Block Express max IOPS | 256,000 |
| RDS max storage | 64 TiB |
| Aurora max storage | 128 TiB |
| Lambda max timeout | 15 minutes |
| Lambda max memory | 10,240 MB |
| Lambda deployment package | 250 MB (unzipped) |
| SQS message size | 256 KB |
| SQS retention | 14 days max |
| SNS message size | 256 KB |
| Kinesis record size | 1 MB |
| Kinesis shard: in | 1 MB/s or 1,000 records/s |
| Kinesis shard: out | 2 MB/s |
| DynamoDB item size | 400 KB |
| CloudFormation template max (S3) | 1 MB |
| VPC max CIDRs per VPC | 5 (expandable) |
| Security group rules | 60 inbound + 60 outbound (default) |
| NACLs per VPC | 200 |
| Route 53 health check interval | 10s or 30s |
