---
exam: "Practice Exam 1 — Answer Key"
version: "SAA-C03"
questions: 65
---

# Practice Exam 1 — Answer Key & Explanations

---

**Question 1 — Answer: B**
<!-- domain: 1-Secure | difficulty: medium | services: IAM -->
**Cross-account IAM role with external ID** is the most secure approach for third-party access. The auditing firm assumes the role from their own AWS account. External ID prevents the "confused deputy" problem. The role is scoped to read-only S3 permissions and can be revoked instantly.

- A) IAM user credentials can be leaked and are long-lived. Not recommended for third parties.
- C) Making buckets public is a severe security risk.
- D) Root credentials should never be shared.

---

**Question 2 — Answer: B, C**
<!-- domain: 2-Resilient | difficulty: medium | services: EC2, Auto Scaling, ELB -->
**Auto Scaling across AZs (B)** ensures instances are replaced if an AZ fails and handles traffic spikes. **Cross-zone load balancing (C)** distributes traffic evenly across all instances regardless of AZ.

- A) NLB is for Layer 4 — doesn't help with AZ resilience.
- D) Single AZ = single point of failure.
- E) Fixed instance count defeats Auto Scaling.

---

**Question 3 — Answer: C**
<!-- domain: 3-High-Performing | difficulty: medium | services: S3 -->
**S3 Intelligent-Tiering** automatically moves objects between frequent and infrequent access tiers based on actual usage patterns. No retrieval fees. Ideal for unpredictable access patterns.

- A) Standard is most expensive for infrequently accessed data.
- B) Standard-IA charges retrieval fees — bad for unpredictable access.
- D) Glacier Instant Retrieval is for known infrequent access, not variable patterns.

---

**Question 4 — Answer: C**
<!-- domain: 4-Cost-Optimized | difficulty: easy | services: EC2 -->
**Spot Instances** provide up to 90% savings vs On-Demand. Ideal for interruptible, non-critical workloads like batch processing.

- A) Most expensive option.
- B) Reserved gives ~30-72% savings, but overkill if interruptions are acceptable.
- D) Dedicated Hosts are the most expensive option.

---

**Question 5 — Answer: B**
<!-- domain: 1-Secure | difficulty: medium | services: KMS, S3 -->
**SSE-KMS** provides encryption with keys you control in KMS, plus audit trail via CloudTrail for every key usage. This meets both requirements: control over keys and usage auditing.

- A) SSE-S3 uses AWS-managed keys — no control or audit of key usage.
- C) SSE-C doesn't log key usage in CloudTrail (you manage keys entirely).
- D) On-premises HSM is operationally complex and not needed for S3 encryption audit.

---

**Question 6 — Answer: B**
<!-- domain: 2-Resilient | difficulty: hard | services: RDS, Aurora -->
**Aurora Global Database** provides sub-second cross-region replication and fast failover (<1 minute). It supports up to 5 secondary regions with 16 read replicas each. Purpose-built for global applications.

- A) RDS read replicas across regions have higher replication lag and manual failover.
- C) Cross-region replicas with Route 53 have slower failover and more data loss.
- D) DynamoDB Global Tables is NoSQL — not a direct replacement for MySQL.

---

**Question 7 — Answer: C**
<!-- domain: 3-High-Performing | difficulty: medium | services: CloudFront, S3 -->
**CloudFront CDN** caches content at 400+ edge locations worldwide. Users in Asia and Europe get served from nearby edges instead of making round-trips to us-east-1.

- A) Transfer Acceleration speeds uploads, not downloads to end users.
- B) Multiple buckets add complexity and cost without caching benefits.
- D) Global Accelerator optimizes TCP connections but doesn't cache content.

---

**Question 8 — Answer: C**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: Lambda, EC2 -->
**Lambda** charges per-request and per-duration. At 50 requests/day × 2 seconds = 100 seconds/day of compute. This costs pennies compared to a t3.medium running 24/7 (~$30/month).

- A/B) Even a smaller or reserved EC2 still runs 24/7 for minimal usage.
- D) Spot instances can be interrupted and still run 24/7.

---

**Question 9 — Answer: B**
<!-- domain: 1-Secure | difficulty: medium | services: VPC -->
**NAT Gateway** in a public subnet allows private subnet instances to initiate outbound internet connections (for updates) while blocking all inbound connections from the internet.

- A) Internet Gateway alone requires a public IP on the instance.
- C) VPC Endpoint only works for AWS services, not general internet.
- D) Elastic IP makes the instance publicly addressable.

---

**Question 10 — Answer: B**
<!-- domain: 2-Resilient | difficulty: hard | services: SQS, Lambda -->
**SQS queue with DLQ** decouples the upload from processing. If Lambda fails, the message returns to the queue for retry. After max retries, it goes to a DLQ for investigation. No images are lost.

- A) Longer timeout doesn't address transient errors or message persistence.
- C) Alarms notify but don't prevent data loss.
- D) Higher concurrency doesn't help with failures.

---

**Question 11 — Answer: C**
<!-- domain: 3-High-Performing | difficulty: medium | services: DynamoDB -->
**DynamoDB** provides single-digit millisecond latency at any scale for key-value data. It handles millions of requests per second with consistent performance.

- A/B) RDS/Aurora have higher latency for simple key-value lookups.
- D) ElastiCache is a cache, not a primary data store. DynamoDB better fits as the session store itself.

---

**Question 12 — Answer: B**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: S3, Glacier -->
**S3 Standard → S3 Glacier Flexible Retrieval** via lifecycle policy. Standard for the first 30 days (active use), then Glacier for long-term retention at ~$0.0036/GB/month. Retrieval within 3-5 hours meets the 12-hour requirement.

- A) S3 Standard for 7 years is most expensive.
- C) Standard-IA is more expensive than Glacier for long-term storage.
- D) Deep Archive has 12-hour retrieval (Standard), cutting it close, and no Standard tier for first 30 days.

---

**Question 13 — Answer: B**
<!-- domain: 1-Secure | difficulty: hard | services: Cognito, ALB -->
**Cognito User Pools** supports user registration, sign-in, and social identity federation (Google, Facebook) natively. ALB has built-in Cognito integration for authentication — no custom code needed.

- A) Custom authentication is operationally complex and not "most efficient."
- C) IAM users are for AWS access, not application end-users.
- D) SAML with AD doesn't provide social identity federation.

---

**Question 14 — Answer: C**
<!-- domain: 2-Resilient | difficulty: medium | services: Route 53 -->
**Latency-based routing with health checks** routes users to the region with lowest latency. If a region fails health checks, Route 53 automatically routes to the healthy region.

- A) Simple routing picks one record randomly — no health-aware failover.
- B) Weighted routing distributes by percentage, not proximity.
- D) Geolocation routes by location, not latency — doesn't optimize for performance.

---

**Question 15 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: medium | services: EBS -->
**io2 Block Express** supports up to 256,000 IOPS and 4,000 MB/s throughput. It's the only option that handles 64,000 IOPS. gp3 maxes out at 16,000 IOPS.

- A) gp3 maxes at 16,000 IOPS — insufficient.
- C) st1 is HDD, max 500 IOPS — wrong use case.
- D) Instance Store doesn't survive instance failure.

---

**Question 16 — Answer: B**
<!-- domain: 4-Cost-Optimized | difficulty: easy | services: Trusted Advisor -->
**AWS Trusted Advisor** includes cost optimization checks that identify idle and underutilized EC2 instances, unreserved instances, and other cost-saving opportunities.

- A) Config tracks compliance, not cost optimization.
- C) Inspector scans for vulnerabilities.
- D) CloudTrail audits API calls.

---

**Question 17 — Answer: B**
<!-- domain: 1-Secure | difficulty: medium | services: CloudTrail, Athena -->
**Athena** can query CloudTrail logs in S3 with SQL. Event History only covers 90 days and is limited in filtering. With Athena, you can write precise queries to find the exact DeleteBucket API call and the IAM user who made it.

- A) Event History works for recent events but is cumbersome for complex searches.
- C) CloudWatch Logs may not have CloudTrail events unless configured.
- D) S3 access logs show S3 API requests, not specifically who deleted the bucket with IAM attribution.

---

**Question 18 — Answer: A**
<!-- domain: 2-Resilient | difficulty: hard | services: S3, replication -->
**S3 Cross-Region Replication** with a separate KMS key in the destination region. You must specify a destination KMS key because the source key is region-specific. CRR handles encryption seamlessly.

- B) DataSync is scheduled batch — not continuous replication.
- C) Same-Region Replication doesn't help with cross-region DR.
- D) Lambda function is operationally complex and error-prone.

---

**Question 19 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: medium | services: ElastiCache -->
**ElastiCache** (Redis or Memcached) caches frequently read data in memory, providing sub-millisecond reads and offloading the database. Perfect for data that changes infrequently.

- A) Read replicas help but still hit the database.
- C) Larger instance = more expensive, doesn't address the root cause.
- D) Multi-AZ is for availability, not performance.

---

**Question 20 — Answer: B**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: EC2, Reserved Instances -->
**3-year Reserved Instances with All Upfront** provide the maximum discount (~72% vs On-Demand). Since the workload is stable, predictable, and committed for 3 years, this is optimal.

- A) On-Demand is most expensive.
- C) Spot instances can be interrupted — not suitable for 24/7 production.
- D) 1-year Savings Plan saves less than 3-year RI with All Upfront.

---

**Question 21 — Answer: B, D**
<!-- domain: 1-Secure | difficulty: medium | services: WAF, Shield, CloudFront -->
**AWS WAF (B)** protects against SQL injection and other Layer 7 attacks with custom rules. **Shield Advanced (D)** provides enhanced DDoS protection with 24/7 DRT (DDoS Response Team) and cost protection.

- A) Shield Standard protects against L3/L4 DDoS but is basic.
- C) Security groups can't block specific attack patterns like SQL injection.
- E) GuardDuty detects threats but doesn't block them.

---

**Question 22 — Answer: B**
<!-- domain: 2-Resilient | difficulty: medium | services: EFS -->
**Amazon EFS** is POSIX-compliant shared file storage accessible from multiple AZs simultaneously. It scales automatically (no capacity management).

- A) EBS Multi-Attach works within ONE AZ only, and only io1/io2.
- C) S3 is object storage, not POSIX-compliant.
- D) FSx for Windows is SMB, not POSIX.

---

**Question 23 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: hard | services: API Gateway, Lambda, DynamoDB -->
**DynamoDB Accelerator (DAX)** is an in-memory cache purpose-built for DynamoDB. It provides microsecond response times for cached reads, meeting the sub-10ms requirement for frequently accessed data.

- A) More capacity doesn't improve latency — DynamoDB is already single-digit ms.
- C) Provisioned concurrency reduces Lambda cold starts, not DynamoDB latency.
- D) API Gateway caching works but DAX is more effective for DynamoDB-specific caching.

---

**Question 24 — Answer: A**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: RDS -->
**Stopping RDS during off-hours** saves ~58% (running 10h/day × 5 days = 50h vs 168h/week). A Lambda function with EventBridge schedule automates the start/stop. No application changes needed.

- B) Aurora Serverless is a different engine — requires application changes.
- C) DynamoDB = NoSQL, major change.
- D) Smaller instance reduces but doesn't eliminate 24/7 cost.

---

**Question 25 — Answer: B**
<!-- domain: 1-Secure | difficulty: medium | services: VPC, PrivateLink -->
**VPC Gateway Endpoint for S3** routes S3 traffic through the AWS private network — no internet, no NAT Gateway, no cost for the endpoint itself.

- A) NAT Gateway works but traffic goes through the internet and costs more.
- C) VPN is for connecting to on-premises, not for S3 access.
- D) Internet Gateway exposes instances publicly.

---

**Question 26 — Answer: B**
<!-- domain: 2-Resilient | difficulty: medium | services: Auto Scaling -->
**Warm pool** keeps pre-initialized instances ready to launch. During replacement, a warm pool instance (already booted and configured) can be launched much faster than creating a new instance from scratch.

- A) Longer health check grace period hides the problem, doesn't solve warmup time.
- C) More min capacity wastes resources during normal operations.
- D) Scale-in protection is unrelated to instance warmup.

---

**Question 27 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: medium | services: Kinesis -->
**Kinesis Data Streams** supports real-time ingestion at high throughput with configurable retention up to 365 days (7-day retention is supported). Multiple consumers can read the same stream.

- A) SQS doesn't support replay or long retention — messages are deleted after processing.
- C) Firehose is near-real-time and doesn't support 7-day retention/replay.
- D) SNS is pub/sub — no retention or replay.

---

**Question 28 — Answer: A**
<!-- domain: 4-Cost-Optimized | difficulty: hard | services: S3, lifecycle -->
**Standard → Standard-IA (day 30) → Glacier Flexible (day 90) → Delete (day 365)** optimizes costs for each phase. Standard for frequent access, IA for occasional, Glacier for archival. Note: transition to IA requires minimum 30-day wait, not 7 days.

- B) Intelligent-Tiering has a monthly monitoring fee per object — expensive at 500 TB.
- C) One Zone-IA risks data loss; Deep Archive at day 30 may still have occasional access.
- D) Keeping everything in Standard is most expensive.

---

**Question 29 — Answer: B**
<!-- domain: 1-Secure | difficulty: medium | services: Organizations, SCP -->
**SCP on the Organization root** is a centralized, preventive control that applies to all accounts. It overrides IAM policies — even account admins can't bypass it.

- A) IAM policies per account don't scale and can be modified by account admins.
- C) Config rules are detective (detect after the fact), not preventive.
- D) VPCs don't restrict which regions you can use.

---

**Question 30 — Answer: A, C**
<!-- domain: 2-Resilient | difficulty: medium | services: DynamoDB -->
**PITR (A)** enables continuous backups with 35-day restore window (1-second granularity). **Deletion protection (C)** prevents accidental table deletion via console or API.

- B) Streams enable change capture, not backup/recovery.
- D) Global Tables provide multi-region availability, not deletion protection.
- E) On-demand capacity is unrelated to backup.

---

**Question 31 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: medium | services: Lambda -->
**Provisioned concurrency** keeps function instances warm (pre-initialized with VPC connections and DB pools). Eliminates cold starts entirely for the configured concurrency level.

- A) More memory helps runtime speed but not cold start.
- C) Smaller package reduces download time but VPC and DB init are the main cold start sources.
- D) Lambda@Edge is for CloudFront — different use case.

---

**Question 32 — Answer: B**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: EBS -->
**gp3** provides 3,000 IOPS and 125 MB/s throughput as a baseline regardless of volume size (unlike gp2 which is tied to size). gp3 is ~20% cheaper than gp2 for the same performance, and you can independently configure IOPS/throughput.

- A) io2 is more expensive — unnecessary for general workloads.
- C) st1 is HDD — wrong for general compute.
- D) Multi-Attach is unrelated to cost optimization.

---

**Question 33 — Answer: C**
<!-- domain: 1-Secure | difficulty: hard | services: Secrets Manager, Parameter Store -->
**Secrets Manager** supports built-in automatic rotation for RDS, Redshift, and DocumentDB credentials. Lambda rotation functions can handle custom rotation. This is the only option that provides automatic 30-day rotation.

- A) Environment variables are not secure or rotatable.
- B) Parameter Store stores secrets but doesn't have built-in automatic rotation.
- D) S3 file is operationally complex and not automatically rotatable.

---

**Question 34 — Answer: B**
<!-- domain: 2-Resilient | difficulty: medium | services: CloudFormation -->
**CloudFormation rollback** reverts the stack to its previous state. You can trigger a rollback manually or it occurs automatically if an update fails. This is the fastest, safest way to revert.

- A) Deleting and recreating causes downtime and data loss.
- C) Manual changes are error-prone and don't align with IaC practices.
- D) S3 backup doesn't contain stack state.

---

**Question 35 — Answer: A, B**
<!-- domain: 3-High-Performing | difficulty: medium | services: S3, Transfer Acceleration -->
**S3 Transfer Acceleration (A)** uses CloudFront edge locations to speed up cross-continent uploads. **Multipart Upload (B)** breaks large files into parts for parallel upload — faster and resumable for 10+ GB files.

- C) CRR replicates between buckets — doesn't speed uploads.
- D) CloudFront is for downloads, not uploads.
- E) Object Lock is for immutability, not performance.

---

**Question 36 — Answer: B**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: CloudWatch -->
**Basic monitoring (5-minute)** is free and sufficient for hourly checks. Detailed monitoring (1-minute, $0.30/metric/month × 500 instances) is wasteful when metrics are checked hourly.

- A) Disabling monitoring entirely removes valuable insight.
- C) Third-party tools also cost money.
- D) Dashboard count isn't the main cost driver.

---

**Question 37 — Answer: A, B**
<!-- domain: 1-Secure | difficulty: medium | services: IAM, S3 -->
**S3 default encryption at account level (A)** ensures all new buckets are encrypted automatically. **AWS Config rule (B)** detects existing buckets that are not encrypted and flags them for remediation.

- C) WAF is for web application attacks, not encryption.
- D) KMS key rotation is about key management, not bucket encryption enforcement.
- E) Block Public Access is about access, not encryption.

---

**Question 38 — Answer: B**
<!-- domain: 2-Resilient | difficulty: hard | services: Aurora -->
**Aurora Multi-AZ with read replicas** provides 99.99% SLA. Aurora automatically failovers to a read replica in another AZ within ~30 seconds. The replica is promoted to primary seamlessly.

- A) Single instance doesn't provide 99.99% SLA.
- C) Global Database is for multi-region — overkill for single-region 99.99%.
- D) RDS Proxy improves connection management, not database availability.

---

**Question 39 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: medium | services: ECS, Fargate -->
**ECS on Fargate with Application Auto Scaling** provides serverless container execution. No EC2 instance management. Auto Scaling adjusts task count based on metrics (CPU, request count, etc.).

- A) EC2 requires capacity management.
- C) EKS on EC2 = more operational overhead.
- D) Lambda has execution time limits and may not suit all microservice patterns.

---

**Question 40 — Answer: B**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: Data Transfer -->
**Compress data and cache locally (B)** directly reduces the volume of data transferred cross-region. Data transfer out to another region costs $0.02/GB, so reducing volume is most effective.

- A) VPC Peering doesn't reduce data transfer costs (same per-GB pricing).
- C) Direct Connect reduces internet transfer cost but not inter-region transfer.
- D) S3 doesn't reduce cross-region transfer costs.

---

**Question 41 — Answer: B**
<!-- domain: 1-Secure | difficulty: medium | services: GuardDuty -->
**Amazon GuardDuty** uses ML to detect threats across VPC Flow Logs, CloudTrail, DNS logs, and S3 data events. It specifically detects crypto mining, unusual API activity, and S3 data exfiltration.

- A) Config checks compliance rules, not threat detection.
- C) CloudTrail records events but doesn't analyze for threats.
- D) Inspector scans for vulnerabilities, not runtime threats.

---

**Question 42 — Answer: B**
<!-- domain: 2-Resilient | difficulty: medium | services: S3 -->
**S3 Versioning with MFA Delete** keeps all versions of objects. Even if deleted, the object version still exists (a delete marker is added). MFA Delete requires MFA to permanently delete versions, preventing unauthorized deletions.

- A) CRR copies objects but doesn't prevent deletion at source.
- C) Object Lock in Governance mode prevents deletion but may be too restrictive.
- D) Lifecycle policies automate transitions, not deletion protection.

---

**Question 43 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: hard | services: Direct Connect -->
**Direct Connect with VPN overlay** provides consistent, low-latency 10 Gbps throughput (Direct Connect) with encryption (VPN over the DX connection using IPSec).

- A) VPN alone goes over the public internet — inconsistent latency, limited to ~1.25 Gbps.
- C) Multiple VPNs can aggregate bandwidth but still use internet.
- D) Direct Connect alone provides consistent connection but is NOT encrypted by default.

---

**Question 44 — Answer: B**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: Lambda -->
**Lambda Power Tuning** (AWS open-source tool) tests your function at various memory settings and finds the optimal cost/performance balance. The function may run faster at a lower memory setting, saving money.

- A) Increasing memory may increase cost without proportional benefit.
- C) EC2 migration adds operational overhead and may not save at scale.
- D) Reducing timeout doesn't save money — Lambda charges for actual duration.

---

**Question 45 — Answer: B**
<!-- domain: 1-Secure | difficulty: medium | services: ACM, CloudFront -->
**ACM certificate in us-east-1** is required for CloudFront distributions (CloudFront is a global service that uses us-east-1 for certificate management). The certificate is free and auto-renews.

- A) Self-signed certificates cause browser warnings.
- C) Default CloudFront certificate uses *.cloudfront.net, not your custom domain.
- D) S3 doesn't support HTTPS on custom domains directly.

---

**Question 46 — Answer: A**
<!-- domain: 2-Resilient | difficulty: medium | services: ELB -->
**Dedicated health endpoint returning 200** is the correct fix. ALB expects a 200-299 response for healthy status. A 302 redirect is treated as unhealthy. Create `/health` that returns 200 OK.

- B) Longer timeout doesn't fix the wrong status code.
- C) Disabling health checks prevents Auto Scaling from replacing unhealthy instances.
- D) NLB doesn't solve the health check issue.

---

**Question 47 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: medium | services: VPC -->
**Cluster Placement Group** places instances on the same underlying hardware rack, providing the lowest latency and highest throughput for inter-instance communication. Built for HPC.

- A) Same VPC doesn't guarantee proximity.
- C) Spread Placement Group distributes instances across hardware — opposite of what's needed.
- D) Enhanced Networking helps but Cluster Placement Group is the more impactful optimization.

---

**Question 48 — Answer: A**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: DynamoDB -->
**Provisioned with auto scaling** adjusts capacity based on traffic patterns. Since the workload varies from 500–8,000, auto scaling provisions just enough capacity. On-demand charges per request and is more expensive when there's somewhat predictable utilization patterns — auto scaling on provisioned is more cost-effective.

- B) On-demand is simpler but more expensive for workloads with known patterns.
- C) Over-provisioning wastes money.
- D) Reserved capacity requires 1-year commitment and fixed capacity.

---

**Question 49 — Answer: B**
<!-- domain: 1-Secure | difficulty: hard | services: IAM Identity Center, Organizations -->
**IAM Identity Center (formerly SSO)** provides centralized SSO for all Organization accounts. It integrates directly with Active Directory as an identity source. Permission sets define access per account.

- A) 500 users × 20 accounts = 10,000 IAM users to manage. Not scalable.
- C) SAML in each account is operational overhead.
- D) Cognito is for application users, not AWS console/CLI access.

---

**Question 50 — Answer: B**
<!-- domain: 2-Resilient | difficulty: medium | services: Backup -->
**AWS Backup** provides centralized, policy-based backup management across EC2, RDS, DynamoDB, EFS, and S3. Backup plans define retention (90 days) and cross-region copy rules.

- A) Individual scripts are error-prone and operationally complex.
- C) CloudFormation recreates infrastructure, not data.
- D) S3 CRR only handles S3, not other services.

---

**Question 51 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: medium | services: CloudFront, Lambda@Edge -->
**Lambda@Edge** runs code at CloudFront edge locations, processing the image close to the user. This provides the lowest latency by eliminating round-trips to the origin for image transformation.

- A) Origin-side resizing adds latency (every request goes to origin).
- C) Pre-generating all sizes is wasteful (many device/size combinations).
- D) EC2 fleet adds infrastructure management and latency.

---

**Question 52 — Answer: B**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: Storage Gateway -->
**File Gateway** provides an on-premises NFS/SMB mount point with S3 as the backing store. Frequently accessed files are cached locally for low-latency access; the rest is in S3 at much lower cost than on-premises storage.

- A) DataSync migrates all data — no local cache for low-latency access.
- C) FSx runs in AWS, not on-premises.
- D) Snowball is for one-time migration, no ongoing access.

---

**Question 53 — Answer: C**
<!-- domain: 1-Secure | difficulty: medium | services: VPC, Security Groups, NACLs -->
**AWS WAF with IP set rule** on the ALB is the most efficient approach. WAF can block specific IPs at the application layer. Note: Security groups don't support deny rules (A is wrong). NACLs on ALB subnet work (B) but WAF provides better visibility and management.

- A) Security groups only have allow rules — cannot deny specific IPs.
- B) NACLs work but are harder to manage at scale.
- D) Route tables cannot block specific IPs.

---

**Question 54 — Answer: B**
<!-- domain: 2-Resilient | difficulty: hard | services: Transit Gateway -->
**Transit Gateway** is a hub that connects all VPCs and on-premises networks through a single gateway. Attach all 15 VPCs + Direct Connect Gateway for a scalable, centralized networking architecture.

- A) Full mesh peering requires 105 connections (n×(n-1)/2) — doesn't scale.
- C) Hub-and-spoke VPC is complex to manage manually.
- D) Individual DX virtual interfaces are limited and expensive.

---

**Question 55 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: medium | services: Redshift -->
**Amazon Redshift** is a columnar data warehouse optimized for complex analytical queries (joins, aggregations) across petabytes of structured data. It uses MPP (Massively Parallel Processing).

- A) Athena is better for ad-hoc queries, not ongoing BI workloads on petabytes.
- C) DynamoDB is NoSQL — not designed for complex joins.
- D) RDS isn't designed for petabyte-scale analytics.

---

**Question 56 — Answer: B**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: CloudFront -->
**Increase TTL and normalize cache keys** improves cache hit ratio. Higher TTL keeps objects cached longer. Normalizing query strings and headers prevents unnecessary cache misses from different variants of the same request.

- A) Transfer Acceleration is for uploads, not CDN caching.
- C) Cheaper S3 class doesn't reduce GET request costs.
- D) Multiple buckets increase complexity without improving caching.

---

**Question 57 — Answer: B**
<!-- domain: 1-Secure | difficulty: medium | services: Macie -->
**Amazon Macie** uses ML to discover, classify, and protect sensitive data (PII, PHI, financial data) in S3. It produces findings with data types and locations.

- A) GuardDuty detects threats, not data classification.
- C) Inspector scans for software vulnerabilities.
- D) Config checks resource configuration, not data content.

---

**Question 58 — Answer: D**
<!-- domain: 2-Resilient | difficulty: medium | services: Lambda, SQS -->
**RDS Proxy** pools and manages database connections. It prevents Lambda from exhausting the connection limit, even during traffic spikes. Lambda functions share connections through the proxy.

- A) Increasing the limit is a temporary fix and may impact database performance.
- B) SQS queue buffers orders but doesn't solve the connection limit issue.
- C) More memory doesn't reduce connection count.

---

**Question 59 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: medium | services: Global Accelerator -->
**AWS Global Accelerator** provides static anycast IP addresses and routes TCP/UDP traffic over the AWS global network. Players connect to the nearest edge, reducing latency for the TCP-based game.

- A) CloudFront is for HTTP/HTTPS content delivery, not arbitrary TCP.
- C) Route 53 provides DNS-level routing but not network acceleration.
- D) ALB is regional, doesn't help with global latency.

---

**Question 60 — Answer: B**
<!-- domain: 4-Cost-Optimized | difficulty: hard | services: Compute Savings Plans -->
**Compute Savings Plans** apply to EC2, Lambda, and Fargate across all regions, instance families, and OS types. This provides maximum flexibility with a single commitment.

- A) RIs only cover EC2, not Lambda or Fargate.
- C) EC2 Instance Savings Plans are locked to an instance family in a region.
- D) Spot instances can't run production workloads reliably.

---

**Question 61 — Answer: D**
<!-- domain: 1-Secure | difficulty: medium | services: CloudFormation, IAM -->
**Both B and C** work at different scopes. The **CloudFormation execution role (B)** limits what CF can create (account-level). **SCPs (C)** restrict all accounts in the Organization (org-level). For maximum control, use both.

- A) Permission boundaries apply to IAM entities, not service roles in this context.

---

**Question 62 — Answer: B**
<!-- domain: 2-Resilient | difficulty: medium | services: SNS, SQS, Lambda -->
**SNS → 3 SQS queues → 3 Lambda consumers** provides maximum resilience. Each process runs independently via its own queue. If one fails, its message stays in the queue for retry. DLQs provide a safety net. Other processes continue unaffected.

- A) Sequential processing means one failure blocks all.
- C) Step Functions parallel state is viable but provides less isolation than separate queues.
- D) Direct S3 triggers to 3 Lambdas — if one fails, there's no retry mechanism without additional configuration.

---

**Question 63 — Answer: B**
<!-- domain: 3-High-Performing | difficulty: medium | services: FSx -->
**FSx for Windows File Server (Multi-AZ)** provides native Windows SMB shares, Active Directory integration, and Multi-AZ availability. Purpose-built for Windows workloads.

- A) EFS uses NFS — not SMB/Windows compatible.
- C) S3 with file gateway adds complexity and latency.
- D) EBS Multi-Attach doesn't support SMB or AD.

---

**Question 64 — Answer: B**
<!-- domain: 4-Cost-Optimized | difficulty: medium | services: Athena, S3 -->
**Convert to Parquet + partition data** dramatically reduces scanned data. Parquet is columnar (queries only scan needed columns). Partitioning by date/region means queries skip irrelevant partitions. Can reduce costs by 90%+.

- A) Federated queries add latency and don't reduce S3 scan cost.
- C) More workgroups don't reduce scanning.
- D) Compression helps but Parquet + partitioning is far more effective.

---

**Question 65 — Answer: B**
<!-- domain: 2-Resilient | difficulty: medium | services: Systems Manager, EC2 -->
**SSM Patch Manager with maintenance windows** automates patching across accounts. Patch baselines define what to patch, maintenance windows schedule when, and compliance reporting shows patch status.

- A) Manual SSH = not automated, doesn't scale.
- C) Lambda shell commands lack patch management features.
- D) Config rules detect compliance but don't perform patching.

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
