# Service Comparison Tables

Quick-reference tables comparing commonly confused or related services on the SAA-C03 exam.

---

## Storage Comparison

| Feature | S3 | EBS | EFS | FSx Windows | FSx Lustre | Instance Store |
|---------|-----|-----|-----|-------------|------------|----------------|
| **Type** | Object | Block | File (NFS) | File (SMB) | File (POSIX) | Block |
| **Access** | HTTP API | Single EC2 (io1/io2 Multi-Attach) | Multi-EC2, Multi-AZ | Multi-EC2, Multi-AZ | Multi-EC2 | Single EC2 |
| **Persistence** | Durable (11 9s) | Durable (AZ) | Durable (Regional) | Durable | Durable | Ephemeral |
| **Max Size** | Unlimited | 64 TiB | Petabytes | 64 TiB | Petabytes | Instance-dependent |
| **Latency** | ~100ms | <1ms | ~ms | <1ms | <1ms | <0.1ms |
| **IOPS** | N/A | Up to 256K (io2 BE) | ~35K | ~2M+ | ~millions | Millions |
| **Use Case** | Objects, backups, data lake | Databases, boot volumes | Shared content, CMS | Windows workloads, AD | HPC, ML training | Temp cache, scratch |
| **Pricing** | Per GB stored + requests | Per GB provisioned | Per GB used | Per GB provisioned | Per GB provisioned | Included with instance |

---

## S3 Storage Classes

| Class | Availability | Min Duration | Retrieval Fee | Retrieval Time | Use Case |
|-------|-------------|-------------|---------------|----------------|----------|
| **Standard** | 99.99% | None | None | Instant | Frequently accessed |
| **Intelligent-Tiering** | 99.9% | None | None | Instant | Unknown/changing access |
| **Standard-IA** | 99.9% | 30 days | Per GB | Instant | Infrequent, needs fast access |
| **One Zone-IA** | 99.5% | 30 days | Per GB | Instant | Non-critical infrequent |
| **Glacier Instant** | 99.9% | 90 days | Per GB | Instant (ms) | Archive, needs instant access |
| **Glacier Flexible** | 99.99% | 90 days | Per GB | 1 min–12 hrs | Archive, hours acceptable |
| **Glacier Deep Archive** | 99.99% | 180 days | Per GB | 12–48 hrs | Long-term archive |

---

## Database Comparison

| Feature | RDS | Aurora | DynamoDB | ElastiCache | Redshift | Neptune |
|---------|-----|--------|----------|-------------|----------|---------|
| **Type** | Relational | Relational | NoSQL (Key-Value/Document) | Cache | Data Warehouse | Graph |
| **Engines** | MySQL, PostgreSQL, Oracle, SQL Server, MariaDB | MySQL, PostgreSQL | Proprietary | Redis, Memcached | PostgreSQL-based | Gremlin, SPARQL |
| **Serverless** | No | Yes (v2) | Yes (On-Demand) | No | Yes | Yes |
| **Max Storage** | 64 TiB | 128 TiB | Unlimited | ~12.3 TiB (Redis) | 128 TB per node | Unlimited |
| **Read Latency** | ms | ms | Single-digit ms (μs with DAX) | Sub-ms | Seconds (complex queries) | ms |
| **Read Replicas** | 5 | 15 | Global Tables | Cluster mode | Leader + compute nodes | 15 |
| **Multi-AZ** | Yes (standby) | Yes (built-in) | Automatic | Yes (Redis) | Multi-AZ snapshots | Yes |
| **Global** | Cross-region replicas | Global Database | Global Tables | Global Datastore | No native | No native |
| **Use Case** | Traditional OLTP | High-performance OLTP | High-scale NoSQL | Session, caching | Analytics, BI | Social, fraud, knowledge |

---

## Compute Comparison

| Feature | EC2 | Lambda | ECS/Fargate | EKS | Elastic Beanstalk |
|---------|-----|--------|-------------|-----|-------------------|
| **Model** | IaaS (full control) | FaaS (event-driven) | CaaS (containers) | CaaS (Kubernetes) | PaaS (managed) |
| **Scaling** | ASG | Auto (1000 concurrent) | App Auto Scaling | HPA/Cluster Autoscaler | ASG |
| **Max Runtime** | Unlimited | 15 min | Unlimited | Unlimited | Unlimited |
| **State** | Stateful | Stateless | Depends | Depends | Depends |
| **Pricing** | Per second/hour | Per invocation + duration | Per vCPU + memory (Fargate) | EC2 + $0.10/hr per cluster | No extra (pay for resources) |
| **Ops Overhead** | High | Very Low | Medium | High | Low |
| **Best For** | Full control, legacy | Event-driven, short tasks | Microservices | K8s ecosystem | Quick deployment |

---

## Load Balancer Comparison

| Feature | ALB | NLB | GLB | CLB (Legacy) |
|---------|-----|-----|-----|-------------|
| **Layer** | 7 (HTTP/HTTPS) | 4 (TCP/UDP/TLS) | 3 (IP packets) | 4 & 7 |
| **Protocols** | HTTP, HTTPS, gRPC, HTTP/2, WebSocket | TCP, UDP, TLS | GENEVE | HTTP, HTTPS, TCP |
| **Routing** | Path, host, header, query string | Port-based | Transparent | Basic |
| **Performance** | Good | Ultra-low latency, millions RPS | Transparent | Moderate |
| **Static IP** | No (use Global Accelerator) | Yes | N/A | No |
| **SSL Termination** | Yes | Yes (TLS) | No | Yes |
| **Use Case** | Web apps, microservices | Gaming, IoT, extreme perf | Inline firewalls/appliances | Legacy applications |

---

## Messaging Comparison

| Feature | SQS Standard | SQS FIFO | SNS | EventBridge | Kinesis Data Streams | Kinesis Firehose |
|---------|-------------|----------|-----|-------------|---------------------|-----------------|
| **Pattern** | Queue (pull) | Queue (pull) | Pub/Sub (push) | Event bus (push) | Stream (pull/push) | Delivery stream |
| **Ordering** | Best effort | Strict FIFO | None | None | Per shard | None |
| **Delivery** | At-least-once | Exactly-once | At-least-once | At-least-once | At-least-once | At-least-once |
| **Retention** | 14 days max | 14 days max | None (instant) | Archive optional | 365 days max | None (delivery) |
| **Throughput** | Unlimited | 300/3K msg/s | Unlimited (std) | Auto-scale | Per shard (1 MB/s) | Auto-scale |
| **Consumers** | 1 (competing) | 1 (competing) | Many (fan-out) | Many (rules) | Many (parallel) | 1 (destination) |
| **Replay** | No | No | No | Yes (archive) | Yes | No |
| **Best For** | Decoupling | Ordered processing | Notifications | Event-driven arch | Real-time streaming | Data delivery to S3/Redshift |

---

## Security Services Comparison

| Service | What It Does | Type | Key Trigger |
|---------|-------------|------|-------------|
| **IAM** | Identity & access management | Preventive | "Who can do what" |
| **Organizations + SCPs** | Multi-account governance | Preventive | "Prevent across all accounts" |
| **KMS** | Key management & encryption | Preventive | "Encrypt data" |
| **CloudHSM** | Hardware security modules | Preventive | "Own HSM, FIPS 140-2 L3" |
| **WAF** | Web application firewall | Preventive | "SQL injection, XSS, IP block" |
| **Shield** | DDoS protection | Preventive | "DDoS attack" |
| **GuardDuty** | Threat detection | Detective | "Anomaly, crypto mining" |
| **Inspector** | Vulnerability scanning | Detective | "CVE, software vulnerabilities" |
| **Macie** | PII/sensitive data discovery | Detective | "Find PII in S3" |
| **Config** | Resource compliance | Detective | "Is resource compliant" |
| **CloudTrail** | API audit trail | Detective | "Who did what" |
| **Security Hub** | Centralized security view | Aggregator | "Single pane of glass" |
| **Secrets Manager** | Secret storage & rotation | Preventive | "Auto-rotate credentials" |
| **ACM** | SSL/TLS certificates | Preventive | "HTTPS, TLS certificate" |
| **Cognito** | App user authentication | Preventive | "User sign-up, social login" |

---

## Migration Services Comparison

| Scenario | Service | Notes |
|----------|---------|-------|
| Database migration (same engine) | DMS | Direct migration, no schema conversion |
| Database migration (different engine) | SCT + DMS | SCT converts schema, DMS migrates data |
| Server rehosting (lift & shift) | MGN (Application Migration Service) | Replicate servers to EC2 |
| Large data transfer (online) | DataSync | Over network, agent on-premises |
| Large data transfer (offline) | Snow Family | Physical device, 8-80+ TB |
| File transfer protocol (SFTP) | Transfer Family | Keep existing SFTP workflows |
| Track migration progress | Migration Hub | Dashboard across tools |
| Discover on-premises servers | Application Discovery Service | Agent or agentless |

---

## Connectivity Comparison

| Scenario | Service | Key Characteristic |
|----------|---------|-------------------|
| VPC-to-VPC (same region) | VPC Peering | Free (same AZ), non-transitive |
| VPC-to-VPC (many VPCs) | Transit Gateway | Hub-and-spoke, transitive |
| On-prem to AWS (quick, encrypted) | Site-to-Site VPN | Over internet, IPSec |
| On-prem to AWS (dedicated, consistent) | Direct Connect | Physical connection, 1-100 Gbps |
| DX to multiple regions | Direct Connect Gateway | One DX, many VPCs/regions |
| Private access to AWS services | VPC Endpoints | Gateway (S3/DynamoDB) or Interface |
| Expose service across accounts | PrivateLink | Provider/consumer model |
| Global performance (TCP/UDP) | Global Accelerator | Anycast IPs, AWS network |
| Global performance (HTTP) | CloudFront | CDN, edge caching |
