# Exam Domain Mapping

Mapping of AWS services to SAA-C03 exam domains. Services often span multiple domains — listed under their primary domain with cross-references.

---

## Domain 1: Design Secure Architectures (30%)

### Core Services
| Service | Weight | Key Topics |
|---------|--------|------------|
| IAM | High | Policies, roles, cross-account, least privilege |
| KMS | High | Encryption at rest, key types, envelope encryption |
| S3 Security | High | Bucket policies, ACLs, Block Public Access, encryption |
| VPC Security | High | Security groups, NACLs, private subnets, VPC endpoints |
| Organizations & SCPs | Medium | Multi-account governance, preventive controls |
| IAM Identity Center | Medium | SSO, permission sets, AD integration |
| Cognito | Medium | User/Identity Pools, social federation |
| WAF | Medium | SQL injection, XSS, IP rules, rate limiting |
| Shield | Medium | DDoS protection (Standard vs Advanced) |
| GuardDuty | Medium | Threat detection, ML-based analysis |
| ACM | Medium | SSL/TLS certificates, CloudFront integration |
| Secrets Manager | Medium | Auto-rotation, RDS integration |
| Parameter Store | Medium | SecureString, hierarchical configuration |
| CloudTrail | High | API auditing, log integrity, Athena queries |
| Macie | Low | PII discovery in S3 |
| CloudHSM | Low | FIPS 140-2 Level 3, customer-managed HSM |
| Inspector | Low | Vulnerability scanning |
| Security Hub | Low | Centralized security findings |

### Key Concepts
- Principle of least privilege
- Encryption at rest and in transit
- Cross-account access patterns (IAM roles, external ID)
- VPC isolation (public/private subnets, NAT, endpoints)
- Data protection (S3 encryption, KMS key management)

---

## Domain 2: Design Resilient Architectures (26%)

### Core Services
| Service | Weight | Key Topics |
|---------|--------|------------|
| EC2 + Auto Scaling | High | ASG, launch templates, scaling policies |
| ELB (ALB, NLB) | High | Health checks, cross-zone, target groups |
| S3 | High | 11 9s durability, versioning, replication (CRR/SRR) |
| RDS | High | Multi-AZ, read replicas, automated backups |
| Aurora | High | Multi-AZ, Global Database, auto-scaling replicas |
| Route 53 | High | Health checks, failover, latency-based routing |
| DynamoDB | High | PITR, Global Tables, on-demand scaling |
| SQS | High | Decoupling, DLQ, visibility timeout |
| CloudFormation | Medium | IaC, rollback, StackSets |
| EFS | Medium | Multi-AZ, lifecycle management |
| SNS | Medium | Fan-out pattern, durability with SQS |
| Lambda | Medium | Retry behavior, DLQ, event source mapping |
| Step Functions | Medium | Orchestration, error handling, retries |
| EventBridge | Medium | Event-driven architecture, scheduling |
| AWS Backup | Low | Centralized backup, cross-region copy |
| Elastic Beanstalk | Medium | Deployment strategies |

### Key Concepts
- Multi-AZ and multi-Region design
- Decoupling (SQS, SNS, EventBridge)
- Disaster recovery strategies (backup/restore, pilot light, warm standby, active-active)
- Auto-recovery and self-healing architectures
- RPO and RTO requirements
- Data replication patterns

---

## Domain 3: Design High-Performing Architectures (24%)

### Core Services
| Service | Weight | Key Topics |
|---------|--------|------------|
| EC2 | High | Instance types, placement groups, enhanced networking |
| EBS | High | Volume types (gp3, io2, st1, sc1), IOPS vs throughput |
| S3 | High | Multipart upload, Transfer Acceleration, performance |
| CloudFront | High | Edge caching, TTL, origin types, Lambda@Edge |
| DynamoDB | High | Partition keys, GSI/LSI, DAX, capacity modes |
| ElastiCache | Medium | Redis vs Memcached, caching strategies |
| Aurora | High | Read replicas, custom endpoints, Parallel Query |
| Kinesis | High | Data Streams vs Firehose, shards, enhanced fan-out |
| Lambda | Medium | Memory/performance, provisioned concurrency |
| API Gateway | Medium | Caching, throttling, HTTP vs REST |
| Global Accelerator | Medium | Static IPs, TCP/UDP performance |
| Direct Connect | Medium | Dedicated bandwidth, DX Gateway |
| FSx | Medium | Windows (SMB), Lustre (HPC) |
| Redshift | Medium | MPP, columnar, Spectrum |
| Athena | Medium | Query S3, Parquet/ORC optimization |

### Key Concepts
- Caching strategies (CloudFront, ElastiCache, DAX, API Gateway)
- Database read optimization (read replicas, caching)
- Storage type selection based on IOPS/throughput
- Serverless scaling (Lambda, DynamoDB, Fargate)
- Edge computing (CloudFront, Lambda@Edge)
- Data format optimization (columnar, compression, partitioning)

---

## Domain 4: Design Cost-Optimized Architectures (20%)

### Core Services
| Service | Weight | Key Topics |
|---------|--------|------------|
| EC2 Pricing | High | On-Demand, Reserved, Savings Plans, Spot |
| S3 Storage Classes | High | Lifecycle policies, Intelligent-Tiering |
| Lambda | Medium | Per-invocation pricing, memory optimization |
| DynamoDB | Medium | Provisioned vs on-demand, auto scaling |
| RDS | Medium | Right-sizing, Reserved Instances, stop/start |
| EBS | Medium | gp3 vs gp2, right-sizing volumes |
| CloudWatch | Medium | Basic vs detailed monitoring, log retention |
| Trusted Advisor | Medium | Cost optimization checks |
| Data Transfer | Medium | VPC endpoints, compression, regional placement |
| Compute Savings Plans | Medium | Flexible commitment across EC2/Lambda/Fargate |
| NAT Gateway | Medium | VPC endpoints to reduce NAT costs |

### Key Concepts
- EC2 purchasing options (Reserved, Spot, Savings Plans)
- Storage tiering and lifecycle management
- Right-sizing compute and database resources
- Serverless vs provisioned cost trade-offs
- Data transfer cost optimization
- Cost monitoring and alerting (Cost Explorer, Budgets)

---

## Cross-Domain Service Mapping

| Service | D1 Secure | D2 Resilient | D3 High-Perf | D4 Cost-Opt |
|---------|-----------|-------------|-------------|------------|
| EC2 | IAM roles | ASG, Multi-AZ | Instance types | Pricing options |
| S3 | Encryption, policies | Replication, versioning | Transfer Accel | Storage classes |
| RDS | Encryption, IAM auth | Multi-AZ, backups | Read replicas | Reserved, right-size |
| DynamoDB | Encryption, IAM | Global Tables, PITR | DAX, GSI | Capacity modes |
| Lambda | IAM execution role | DLQ, retries | Provisioned concurrency | Per-invocation pricing |
| VPC | SG, NACL, endpoints | Multi-AZ subnets | Placement groups | VPC endpoints vs NAT |
| CloudFront | OAC, HTTPS, WAF | Origin failover | Edge caching | Price class |
| Route 53 | DNSSEC | Failover routing | Latency routing | Alias records (free) |
