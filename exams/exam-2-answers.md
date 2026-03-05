---
exam: "Practice Exam 2 — Answer Key"
version: "SAA-C03"
questions: 65
---

# Practice Exam 2 — Answer Key & Explanations

---

**Question 1 — Answer: B**
<!-- domain: 1-Secure | difficulty: medium | services: S3 -->
**S3 Block Public Access at the account level** overrides any bucket policy or ACL that attempts to grant public access. It's a single, centralized setting that protects all buckets — current and future.

- A) Per-bucket policies require maintenance on every bucket and can be accidentally removed.
- C) Denying PutBucketPolicy prevents all policy changes, not just public ones.
- D) VPC endpoints restrict traffic routing, not public access configuration.

---

**Question 2 — Answer: B**
<!-- domain: 2-Resilient | difficulty: medium | services: RDS -->
**RDS Multi-AZ** maintains a synchronous standby in another AZ with automatic failover (~60 seconds). It's the standard approach for production database availability.

- A) Read replicas use asynchronous replication and don't provide automatic failover to the primary.
- C) Aurora is more capable but more expensive — the question asks for most cost-effective.
- D) Snapshots don't provide automatic failover or continuous availability.

---

**Question 3 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: hard | services: DynamoDB -->
**GSI with `product_id` partition key and `timestamp` sort key** enables efficient queries by product across all users within a date range. GSIs project data into a new key structure for alternate access patterns.

- A) Full Scan is expensive and slow at scale.
- C) Changing the table's partition key breaks the existing user-centric queries.
- D) DynamoDB Streams for maintaining a separate table is operationally complex.

---

**Question 4 — Answer: C**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: EC2, Auto Scaling -->
**4 Reserved + Spot for peaks** combines RI savings for guaranteed base capacity with Spot's 90% discount for variable demand. The fault-tolerant nature makes Spot viable for peak instances.

- A) All On-Demand is most expensive.
- B) On-Demand for peaks is more expensive than Spot.
- D) All Spot risks losing base capacity during Spot interruptions.

---

**Question 5 — Answer: C**
<!-- domain: 1-Secure | difficulty: hard | services: KMS -->
**Customer Managed Keys with imported key material** lets you bring your own key material into KMS. You can delete the imported key material on demand, immediately rendering all ciphertext undecryptable.

- A) AWS Managed Keys don't allow custom key material.
- B) AWS-generated material can't be deleted independently of the key.
- D) CloudHSM gives full control but is significantly more complex and expensive.

---

**Question 6 — Answer: B**
<!-- domain: 2-Resilient | difficulty: medium | services: S3, Lambda -->
**SQS queue between S3 and Lambda** buffers events during throttling. SQS retains messages for up to 14 days. Lambda's SQS event source mapping automatically processes messages when capacity is available. No events are lost.

- A) Increasing concurrency helps but doesn't guarantee no throttling during extreme spikes.
- C) Replication doesn't address Lambda throttling.
- D) EventBridge + Step Functions adds complexity; SQS is simpler for this use case.

---

**Question 7 — Answer: C**
<!-- domain: 3-High-Performing | difficulty: medium | services: EBS -->
**Instance Store (NVMe)** provides the highest IOPS — up to millions of IOPS depending on instance type. Since the data is a temporary, rebuildable cache, the ephemeral nature of instance store is acceptable.

- A) io2 Block Express maxes at 256K IOPS — still less than NVMe instance store.
- B) gp3 maxes at 16K IOPS.
- D) EFS has network latency — much lower IOPS.

---

**Question 8 — Answer: D**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: NAT Gateway -->
**VPC endpoints for AWS services** eliminate NAT Gateway charges for S3, DynamoDB, and other AWS API traffic. Since most private subnet traffic goes to AWS services, this dramatically reduces NAT Gateway data processing costs. Gateway endpoints for S3/DynamoDB are free.

- A) Single NAT = single point of failure.
- B) One per AZ is a good practice but doesn't reduce costs if you already have that.
- C) NAT instances have lower throughput and more management overhead.

---

**Question 9 — Answer: B**
<!-- domain: 1-Secure | difficulty: medium | services: VPC -->
**SSL/TLS connections** encrypt data in transit between the application and RDS. RDS supports SSL/TLS certificates. You can enforce SSL via the `rds.force_ssl` parameter.

- A) Encryption at rest protects stored data, not data in transit.
- C) VPN between EC2 and RDS within a VPC is unnecessary.
- D) Same security group doesn't encrypt traffic.

---

**Question 10 — Answer: B**
<!-- domain: 2-Resilient | difficulty: hard | services: Aurora, Route 53 -->
**Aurora Global Database** provides replication lag typically under 1 second (meeting RPO < 1 second) and managed failover in under 1 minute (meeting RTO < 1 minute). It's purpose-built for multi-region relational database resilience.

- A) RDS cross-region replicas have higher replication lag and manual failover.
- C) DynamoDB Global Tables provides multi-master but is NoSQL — a major architecture change from relational.
- D) Backup-based recovery has RPO of hours (data since last backup is lost).

---

**Question 11 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: medium | services: ELB -->
**Application Load Balancer** supports HTTP/2 and gRPC natively (since 2020). It operates at Layer 7 and can route gRPC traffic based on package.service/method.

- A) Classic Load Balancer doesn't support HTTP/2 or gRPC.
- C) NLB operates at Layer 4 — no gRPC routing.
- D) Gateway Load Balancer is for inline security appliances.

---

**Question 12 — Answer: B**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: S3 -->
**S3 Standard-IA** is ~45% cheaper than Standard for storage, with a retrieval fee. Accessing once/month makes the retrieval fee minimal. One Zone-IA saves more but risks data loss if the AZ fails.

- A) Standard is too expensive for infrequent access.
- C) One Zone-IA risks losing 50 TB to an AZ failure.
- D) Intelligent-Tiering charges monitoring fee per object — not needed when access pattern is known.

---

**Question 13 — Answer: B**
<!-- domain: 1-Secure | difficulty: medium | services: CloudTrail -->
**Log file integrity validation** computes SHA-256 hashes (digest files) for each log file. You can validate that log files were not modified, deleted, or forged after delivery.

- A) Versioning preserves old versions but doesn't prove integrity.
- C) Object Lock prevents deletion, not detection of tampering.
- D) KMS encryption protects confidentiality, not integrity verification.

---

**Question 14 — Answer: A**
<!-- domain: 2-Resilient | difficulty: medium | services: EC2 -->
**CloudWatch alarm with EC2 auto-recovery** automatically recovers the instance on the same host or new hardware if system status checks fail. The instance retains its ID, IP, EBS volumes, and metadata. Least operational overhead since it's a single alarm.

- B) ASG works but creates a new instance (new IP, potentially new config).
- C) Lambda is more complex to implement and maintain.
- D) Manual is not automated.

---

**Question 15 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: medium | services: Lambda, API Gateway -->
**API Gateway caching** stores responses at the gateway level, returning cached responses without invoking Lambda. For data that rarely changes, this eliminates Lambda invocation entirely, providing the fastest response.

- A) More memory helps compute-heavy functions but not static data.
- C) Provisioned concurrency reduces cold starts but Lambda still invokes.
- D) DAX helps DynamoDB reads but the question says "rarely changes" — caching at the API level is more effective.

---

**Question 16 — Answer: C**
<!-- domain: 4-Cost-Optimized | difficulty: hard | services: EC2 -->
**70 RI + 30 Spot** is optimal. Reserved covers the guaranteed base (70% savings), and Spot covers the rest (90% savings). Since task failures are tolerable, Spot interruptions are acceptable. Pure Spot (D) risks losing too many workers at once.

- A) All On-Demand is most expensive.
- B) All Spot risks losing all 100 workers.
- D) 100 RIs wastes RI savings on instances that could use cheaper Spot.

---

**Question 17 — Answer: B**
<!-- domain: 1-Secure | difficulty: medium | services: IAM -->
**IAM role attached to EC2** provides temporary credentials automatically via the instance metadata service. Credentials rotate automatically. No secrets to manage.

- A/C) Access keys are long-lived and can be compromised.
- D) Root credentials should never be used for applications.

---

**Question 18 — Answer: B**
<!-- domain: 2-Resilient | difficulty: medium | services: S3 -->
**S3 Same-Region Replication (SRR)** replicates objects to another bucket in the same region (can be cross-account). It preserves metadata, encryption, and ownership.

- A) CRR is for cross-region, not same-region.
- C) Batch Operations is one-time, not continuous.
- D) DataSync is for external data sources.

---

**Question 19 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: medium | services: CloudFront -->
**Forward only the session cookie** ensures CloudFront caches different versions per session, and a short TTL prevents stale data. This balances edge caching with personalization.

- A) Forwarding all headers effectively disables caching (every request is unique).
- C) Disabling caching adds load to the origin.
- D) Lambda@Edge is overkill for cookie-based caching.

---

**Question 20 — Answer: A**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: Elastic Beanstalk -->
**Single-instance environment** removes the load balancer cost (~$16/month) and runs on one instance. This is appropriate for development environments that don't need high availability.

- B) Scaling to zero means the environment URL is unavailable — not always desirable.
- C) Spot for EB is possible but single-instance is simpler for dev.
- D) Worker environments are for background processing, not dev cost savings.

---

**Question 21 — Answer: B**
<!-- domain: 1-Secure | difficulty: hard | services: Organizations, SCP -->
**FullAWSAccess + deny SCP** is the recommended "deny list" strategy. Keep the default allow-all, then explicitly deny specific dangerous actions (like disabling CloudTrail).

- A) "Allow list" strategy is more restrictive and harder to maintain.
- C) IAM policies can be overridden by account admins.
- D) Config is detective, not preventive.

---

**Question 22 — Answer: C**
<!-- domain: 2-Resilient | difficulty: medium | services: DynamoDB -->
**Pre-warm the table** by gradually increasing traffic before the expected spike. DynamoDB on-demand mode has a "previous peak" mechanism — it can instantly handle up to 2x the previous peak. If the spike is 10x, you need to gradually ramp up.

- A) Provisioned mode with auto scaling has the same ramp-up limitation.
- B) DAX helps with reads but doesn't prevent write throttling.
- D) DynamoDB limits are automatic — you can't manually set them in on-demand.

---

**Question 23 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: hard | services: Kinesis, Lambda -->
**Kinesis Data Streams with enhanced fan-out** handles 10,000 events/sec (using appropriate shard count). Enhanced fan-out provides dedicated 2 MB/s per consumer shard. Lambda processes records with sub-second latency.

- A) SQS doesn't support ordered real-time streaming at this scale.
- C) SNS is pub/sub, not suitable for high-throughput streaming.
- D) Firehose delivers to S3/Redshift, not DynamoDB directly, and has minimum 60-second buffer.

---

**Question 24 — Answer: B**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: CloudWatch -->
**Remove unused custom metrics** at the source. If the application is publishing metrics nobody views, stop publishing them. This is the most direct cost reduction.

- A) Resolution changes save money but don't address unused metrics.
- C) Third-party solutions also cost money.
- D) Aggregation is complex and may lose granularity.

---

**Question 25 — Answer: B**
<!-- domain: 1-Secure | difficulty: medium | services: VPC, NACLs -->
**New (custom) NACLs deny all traffic by default** — both inbound and outbound. Unlike the default NACL (which allows all), custom NACLs start with deny-all rules. You must add explicit allow rules.

- A) NACLs are stateless, not stateful (that's security groups).
- C) Security groups don't override NACLs — both must allow traffic.
- D) Route tables affect routing, not packet filtering.

---

**Question 26 — Answer: B**
<!-- domain: 2-Resilient | difficulty: medium | services: ECS, Fargate -->
**ECS Service with desired count > 1** ensures multiple tasks run. If one task fails, the service scheduler launches a replacement while other tasks continue serving traffic. Health checks detect and replace unhealthy tasks.

- A) More resources don't fix bugs.
- C) EC2 vs Fargate doesn't affect application availability.
- D) DLQ is for messaging, not container health.

---

**Question 27 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: medium | services: S3 -->
**Randomize the object key prefix** distributes requests across S3's internal partitions. Although S3 can handle 5,500+ PUT/sec per prefix now, extremely high request rates on a single prefix can still cause throttling. Adding a random prefix (or using hash-based prefixes) spreads the load.

- A) Transfer Acceleration speeds uploads by routing through edge locations, doesn't fix 503 errors.
- C) S3 rate limits are automatic and can't be manually increased.
- D) Multipart upload is for large objects, not high request rates.

---

**Question 28 — Answer: B**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: EFS -->
**EFS Lifecycle Management** automatically transitions files not accessed within a policy period (7, 14, 30, 60, or 90 days) to the Infrequent Access tier, which costs ~87% less than Standard.

- A) Migrating to S3 breaks POSIX file system access.
- C) Deleting files may violate data retention requirements.
- D) One Zone is cheaper but reduces availability.

---

**Question 29 — Answer: A**
<!-- domain: 1-Secure | difficulty: medium | services: EC2, SSM -->
**SSM Session Manager** provides browser or CLI-based shell access without SSH keys, without opening port 22, and without a bastion host. Sessions are logged to S3/CloudWatch for auditing.

- B) EC2 Instance Connect still uses SSH (port 22 must be open).
- C) RDP is for Windows and uses port 3389.
- D) VPN + bastion still requires SSH keys and open ports.

---

**Question 30 — Answer: B**
<!-- domain: 2-Resilient | difficulty: hard | services: CloudFormation -->
**Continue update rollback** retries the rollback. If specific resources can't roll back (e.g., resource deleted outside CF), you can skip them. This recovers the stack without destroying it.

- A) Deleting the stack causes data loss and downtime.
- C) Manual fixes don't align with IaC and may cause drift.
- D) A new stack doesn't recover data from the existing resources.

---

**Question 31 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: medium | services: RDS -->
**RDS read replicas** offload read traffic from the primary. The application routes reads to replicas and writes to the primary. With 90% reads, this dramatically reduces primary CPU.

- A) Larger instance is more expensive and doesn't scale horizontally.
- C) Multi-AZ standby does NOT serve read traffic — it's for failover only.
- D) More IOPS doesn't help with CPU-bound read queries.

---

**Question 32 — Answer: B**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: Data Transfer -->
**Single VPC with subnet isolation** eliminates cross-VPC data transfer charges. Within a VPC, traffic between subnets in the same AZ is free. Using security groups and NACLs provides tier isolation.

- A) Transit Gateway still incurs data transfer charges.
- C) Different region doesn't reduce cross-VPC costs.
- D) PrivateLink has per-hour and per-GB charges.

---

**Question 33 — Answer: B**
<!-- domain: 1-Secure | difficulty: medium | services: S3, KMS -->
**Bucket policy with condition** on `s3:x-amz-server-side-encryption-aws-kms-key-id` ensures only objects encrypted with the specific KMS key can be uploaded. A condition on `kms:Decrypt` with the key ARN controls who can read.

- A) SSE-S3 uses AWS-managed keys — no specific key enforcement.
- C) Default encryption only sets the fallback — doesn't enforce the specific key.
- D) Client-side encryption can't be enforced via bucket policies.

---

**Question 34 — Answer: D**
<!-- domain: 2-Resilient | difficulty: medium | services: Lambda -->
**Both B and C** — handle known errors in code (parse validation, delete malformed messages gracefully) AND configure a DLQ as a safety net for unexpected failures. This is defense in depth.

- A) Longer timeout doesn't fix malformed message handling.
- B alone) DLQ catches failures but still wastes retries on known-bad messages.
- C alone) Code handling misses unexpected failure modes.

---

**Question 35 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: hard | services: ElastiCache -->
**ElastiCache for Redis (cluster mode, Multi-AZ)** provides: persistence (AOF/RDB), automatic failover (Multi-AZ), sub-millisecond latency, and rich data structures (sorted sets, hashes, lists).

- A) Memcached doesn't support persistence, failover, or complex data structures.
- C) DAX is DynamoDB-specific, not a general-purpose cache.
- D) RDS doesn't provide sub-millisecond latency for cache use cases.

---

**Question 36 — Answer: C**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: Lambda -->
**Both cost the same**. Lambda charges per GB-second. 512 MB × 10s = 5,120 MB-seconds. 1,024 MB × 5s = 5,120 MB-seconds. Identical compute cost. However, 1,024 MB is actually slightly better because fewer invocation seconds means better user experience at the same price.

- A/B) The GB-second calculation produces the same cost.
- D) The calculation is deterministic with the given information.

---

**Question 37 — Answer: B**
<!-- domain: 1-Secure | difficulty: medium | services: CloudFront, S3 -->
**Origin Access Control (OAC)** gives CloudFront a special identity. The S3 bucket policy allows only the CloudFront distribution's OAC to access objects. Direct S3 URLs are blocked.

- A) Blocking all access also blocks CloudFront.
- C) Pre-signed URLs don't prevent direct S3 access to non-pre-signed URLs.
- D) Block Public Access prevents public access but doesn't restrict to CloudFront only.

---

**Question 38 — Answer: D**
<!-- domain: 2-Resilient | difficulty: medium | services: Elastic Beanstalk -->
**Blue/Green with environment swap** creates a complete new environment (Green), deploys the new version, tests it, then swaps the CNAME to the new environment. Zero downtime, instant rollback (swap back).

- A) All at once causes downtime during deployment.
- B) Rolling has partial downtime during update.
- C) Immutable creates new instances within the same environment — slower, harder to roll back than full Blue/Green.

---

**Question 39 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: medium | services: VPC -->
**AWS PrivateLink (VPC Endpoint Services)** allows account A to consume APIs in account B over the AWS private network. No internet exposure, no VPC peering (which shares the entire VPC).

- A) VPC Peering exposes all resources — broader than needed.
- C) Transit Gateway also exposes broader network access.
- D) VPN adds latency and complexity.

---

**Question 40 — Answer: B**
<!-- domain: 4-Cost-Optimized | difficulty: hard | services: Redshift -->
**Pause and resume** stops billing for compute during idle periods. Resume brings the cluster back in minutes with all data intact. Ideal for predictable idle periods.

- A) Serverless auto-scales but charges per RPU — may or may not be cheaper.
- C) Smaller nodes reduce performance during business hours.
- D) Concurrency scaling adds cost, doesn't reduce idle-time cost.

---

**Question 41 — Answer: B**
<!-- domain: 1-Secure | difficulty: hard | services: IAM, S3 -->
**`s3:GetObject` on `arn:aws:s3:::*/*` with explicit deny on `s3:DeleteObject`** covers all current and future buckets. The wildcard ensures future buckets are included. The explicit deny overrides any other allow statements.

- A) Listing 50 ARNs requires updates for every new bucket.
- C) `s3:*` gives excessive permissions (delete, put, etc.).
- D) Separate policies don't scale.

---

**Question 42 — Answer: A**
<!-- domain: 2-Resilient | difficulty: medium | services: Auto Scaling, ELB -->
**Health check grace period too short** means ASG checks health before the instance is fully bootstrapped. The instance appears unhealthy (app hasn't started yet), gets terminated, a new one launches, and the cycle repeats.

- B) Cooldown period affects scaling timing, not health checks.
- C) Target tracking threshold affects when scaling happens, not health check timing.
- D) Instance type size affects performance, not health check passing.

---

**Question 43 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: medium | services: Direct Connect -->
**Direct Connect Gateway** connects one Direct Connect connection to multiple VPCs across different regions. A single physical connection serves all three regions.

- A) Separate connections per region is expensive and unnecessary.
- C) VPN over internet defeats the purpose of Direct Connect.
- D) Transit Gateway + VPC peering is more complex than DX Gateway.

---

**Question 44 — Answer: B**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: RDS -->
**Rightsize to db.r5.xlarge** (4 vCPU, 32 GB). At 15% CPU of 16 vCPU = ~2.4 vCPU used. At 20% of 128 GB = ~25 GB used. A db.r5.xlarge (4 vCPU, 32 GB) provides sufficient capacity with significant cost savings (~75% reduction).

- A) Paying for unused capacity is wasteful.
- C) Aurora Serverless is a different engine and may require code changes.
- D) ElastiCache helps performance but doesn't reduce the RDS instance cost.

---

**Question 45 — Answer: B**
<!-- domain: 1-Secure | difficulty: medium | services: Cognito -->
**Cognito User Pools + Identity Pools** is the purpose-built solution. User Pools handle registration and social identity federation. Identity Pools exchange User Pool tokens for temporary AWS credentials (STS) scoped to S3 access.

- A) IAM users for mobile users don't scale and are insecure.
- C) SAML is for enterprise federation, not social sign-in.
- D) API Gateway authorizers handle API access, not direct S3 uploads.

---

**Question 46 — Answer: B**
<!-- domain: 2-Resilient | difficulty: hard | services: EBS -->
**Freeze I/O, then snapshot** ensures consistency. EBS snapshots are point-in-time, but for databases, you should freeze the file system (or use a DB-native snapshot/flush) to ensure all data is written to disk before the EBS snapshot captures the state.

- A) EBS snapshots are crash-consistent, not application-consistent by default.
- C) Read replica for backups works for RDS but the question is about EC2-hosted databases.
- D) Stopping the instance causes downtime.

---

**Question 47 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: medium | services: API Gateway -->
**HTTP API with account-level throttle increase** — HTTP APIs are faster and cheaper than REST APIs. The default account limit is 10,000 RPS; request an increase from AWS to handle 100,000 RPS. Lambda concurrency also needs to be increased.

- A) REST API default throttle is 10,000 RPS and costs more than HTTP API.
- C) Lambda concurrency alone won't help if API Gateway throttles.
- D) Multiple stages don't increase throughput.

---

**Question 48 — Answer: C**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: S3, Glacier -->
**S3 Glacier Deep Archive** is the cheapest storage class (~$0.00099/GB/month). With retrieval expected only once in 5 years, the 12-hour retrieval time is acceptable for a legal audit.

- A) Standard-IA is ~18x more expensive.
- B) Glacier Flexible is ~3x more expensive than Deep Archive.
- D) One Zone-IA risks data loss and is more expensive than Deep Archive.

---

**Question 49 — Answer: C**
<!-- domain: 1-Secure | difficulty: medium | services: VPC -->
**Gateway Load Balancer** transparently inserts third-party network appliances (firewalls, IDS/IPS) into the traffic path using GENEVE encapsulation. It's purpose-built for inline security inspection.

- A/B) ALB/NLB are for distributing application traffic, not inline security inspection.
- D) Classic LB is legacy and doesn't support inline appliances.

---

**Question 50 — Answer: B**
<!-- domain: 2-Resilient | difficulty: medium | services: DynamoDB -->
**DynamoDB Global Tables** provides multi-region, active-active (read/write in any region), single-digit ms latency, and automatic conflict resolution (last writer wins).

- A) Aurora Global Database has a single write region — not active-active writes.
- C) RDS cross-region replicas are read-only in secondary regions.
- D) ElastiCache Global Datastore is a cache, not a primary database.

---

**Question 51 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: medium | services: Snow Family -->
**Snowball Edge** can transfer 80 TB in one device. At 100 Mbps, transferring 80 TB online would take ~74 days. Snowball ships in ~1 week for delivery + upload, well within the 2-week deadline.

- A/C/D) All require internet transfer at 100 Mbps — 80 TB would take ~74 days, far exceeding 2 weeks.

---

**Question 52 — Answer: B**
<!-- domain: 4-Cost-Optimized | difficulty: hard | services: EC2, Auto Scaling -->
**Scheduled + target tracking** combines the best of both. Scheduled scaling pre-scales for the known daily peak (12–2 PM), and target tracking handles unexpected viral traffic by dynamically adding/removing capacity.

- A) Target tracking alone reacts but doesn't pre-scale for known peaks (brief degradation).
- C) Step scaling is reactive and requires more configuration.
- D) Manual scaling doesn't handle unexpected traffic.

---

**Question 53 — Answer: B**
<!-- domain: 1-Secure | difficulty: hard | services: S3, Organizations -->
**S3 Object Lock in Compliance mode** prevents ANY user — including the root account — from deleting or overwriting objects until the retention period expires. This is the only option that prevents even administrators from deleting.

- A) MFA Delete requires MFA but root account can still delete.
- C) Governance mode can be bypassed by users with special permissions.
- D) Bucket policies can be changed by administrators.

---

**Question 54 — Answer: B**
<!-- domain: 2-Resilient | difficulty: medium | services: EventBridge, Lambda -->
**EventBridge schedule + Lambda** is serverless, reliable, and cost-effective. EventBridge triggers at 2 AM, Lambda runs for 10 minutes (within the 15-min limit), and writes to DynamoDB. No infrastructure to manage.

- A) EC2 cron requires a running instance 24/7 for a 10-minute daily job.
- C) ECS scheduled task is more complex to set up.
- D) Step Functions with Wait state requires a running execution 24/7.

---

**Question 55 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: medium | services: DynamoDB -->
**Redesign the partition key** to distribute writes more evenly. Hot partition keys cause throttling even with sufficient overall capacity. Use a composite key or add a random suffix to spread writes.

- A) More capacity is wasted on cold partitions — hot partitions still throttle.
- C) Auto scaling increases total capacity, doesn't fix hot partitions.
- D) On-demand mode still throttles on hot partitions.

---

**Question 56 — Answer: B**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: VPC Endpoints -->
**VPC Gateway Endpoints for S3 and DynamoDB** route traffic directly to these services through the AWS private network. Gateway endpoints are free (no hourly or data processing charges). This eliminates NAT Gateway data processing costs for S3/DynamoDB traffic.

- A) NAT Gateway doesn't have "instances" — it auto-scales.
- C) VPC Peering doesn't help with S3/DynamoDB access.
- D) Compression reduces data volume but still uses NAT Gateway.

---

**Question 57 — Answer: B**
<!-- domain: 1-Secure | difficulty: medium | services: Shield -->
**AWS Shield Advanced** provides 24/7 DDoS Response Team (DRT) access, advanced DDoS protection, real-time metrics, and cost protection against DDoS-related scaling charges.

- A) Shield Standard provides basic L3/L4 protection — no DRT or cost protection.
- C) WAF protects against Layer 7 attacks but no DRT or DDoS cost protection.
- D) GuardDuty is threat detection, not DDoS protection.

---

**Question 58 — Answer: B**
<!-- domain: 2-Resilient | difficulty: medium | services: SNS -->
**SQS subscription acts as a buffer**. SQS durably stores messages for up to 14 days. Even if the HTTPS endpoint is down, the SQS queue retains the messages. A separate consumer processes from SQS with retries.

- A) Extended retry only delays but eventually gives up.
- C) FIFO topics help with ordering, not durability to unavailable endpoints.
- D) SNS archiving is limited in scope.

---

**Question 59 — Answer: A**
<!-- domain: 3-High-Performing | difficulty: hard | services: Aurora -->
**Aurora read replicas with custom endpoint** isolates reporting traffic to dedicated replicas. A custom reader endpoint sends all reporting queries to specific replicas, leaving the primary for OLTP writes.

- B) Larger primary doesn't isolate workloads.
- C) Parallel Query optimizes individual queries, doesn't isolate workloads.
- D) Serverless auto-scales but doesn't separate OLTP from analytical workloads.

---

**Question 60 — Answer: B**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: Trusted Advisor, Cost Explorer -->
**AWS Cost Explorer** provides spending visualization, trend analysis, cost forecasting, and RI/Savings Plans purchase recommendations — all in one tool.

- A) Trusted Advisor provides cost recommendations but lacks trend analysis and forecasting.
- C) Budgets sets alerts but doesn't analyze trends or make RI recommendations.
- D) CloudWatch Billing Alarms notifies on thresholds, no analytics.

---

**Question 61 — Answer: A**
<!-- domain: 1-Secure | difficulty: medium | services: IAM -->
**IAM policy with `aws:MultiFactorAuthPresent` condition** denies all actions unless the user has authenticated with MFA. Applied as a customer-managed policy or permission boundary, it enforces MFA for every API call.

- B) There's no account-level "force MFA" setting in IAM.
- C) SCPs apply to member accounts in an Organization, not within a single account.
- D) Lambda-based enforcement is reactive, not preventive.

---

**Question 62 — Answer: B**
<!-- domain: 2-Resilient | difficulty: medium | services: Storage Gateway -->
**Volume Gateway (Cached Volumes)** stores primary data in S3 and caches frequently accessed data locally. This provides low-latency access for active data while durably storing everything in AWS.

- A) File Gateway stores files as S3 objects — doesn't present as a block device/volume.
- C) Stored Volumes keep all data locally (gateway uploads snapshots) — doesn't reduce on-prem storage.
- D) Tape Gateway is for tape backup replacement, not application data.

---

**Question 63 — Answer: A**
<!-- domain: 3-High-Performing | difficulty: medium | services: Route 53 -->
**Latency-based with weighted alias targets** provides automatic regional routing by latency. Weighted records under each latency record allow traffic shifting during deployments (e.g., 90% old / 10% new).

- B) Geolocation doesn't allow weighted traffic shifting.
- C) Simple routing can't direct to nearest region.
- D) Failover only sends traffic to secondary when primary is unhealthy.

---

**Question 64 — Answer: B**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: DMS -->
**SCT + DMS with CDC** is the correct approach for heterogeneous migration (Oracle → PostgreSQL). SCT converts the schema and stored procedures. DMS with CDC performs continuous replication, allowing a minimal-downtime cutover.

- A) Full load only has downtime during the migration.
- C) pg_dump doesn't work with Oracle and requires full downtime.
- D) Aurora doesn't have Oracle compatibility mode.

---

**Question 65 — Answer: B**
<!-- domain: 2-Resilient | difficulty: medium | services: Backup, Organizations -->
**AWS Backup with Organization-level policies + Backup Vault Lock** provides centralized, enforced backup governance. Organization policies apply backup plans across all 30 accounts. Vault Lock prevents backup deletion by anyone, including account admins.

- A) Manual setup in each account is error-prone and account owners can modify plans.
- C) CloudFormation scripts aren't purpose-built for backup management.
- D) RDS automated snapshots don't cover EBS and can be modified by account owners.

---

## Score Interpretation

| Score Range | Assessment |
|-------------|------------|
| 58-65 (89-100%) | Exam ready — review any missed topics |
| 48-57 (74-88%) | Good foundation — focus on weak domains |
| 39-47 (60-73%) | More study needed — review service notes |
| Below 39 (<60%) | Significant gaps — revisit all domains |

## Domain Distribution

| Domain | Questions | Weight |
|--------|-----------|--------|
| 1 - Secure Architectures | 16 | 25% |
| 2 - Resilient Architectures | 17 | 26% |
| 3 - High-Performing Architectures | 16 | 25% |
| 4 - Cost-Optimized Architectures | 16 | 25% |
