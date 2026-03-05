---
exam: "Practice Exam 2"
version: "SAA-C03"
questions: 65
time_limit: "130 minutes"
passing_score: 720
---

# Practice Exam 2 — AWS Solutions Architect Associate (SAA-C03)

**Instructions**: 65 questions, 130 minutes. Choose the best answer(s). Some questions have multiple correct answers (indicated). Passing score: 720/1000.

---

<!-- domain: 1-Secure | difficulty: medium | services: S3 -->
**Question 1**
A company stores sensitive financial data in S3. They want to ensure that no S3 bucket in their account can ever be made publicly accessible, regardless of bucket policies. What should be configured?

A) S3 bucket policies denying public access on each bucket
B) S3 Block Public Access at the account level
C) IAM policy denying s3:PutBucketPolicy
D) VPC endpoint for S3

---

<!-- domain: 2-Resilient | difficulty: medium | services: RDS -->
**Question 2**
A company runs a production database on RDS PostgreSQL, single-AZ. The database experienced downtime during a recent AZ failure. What is the MOST cost-effective way to improve availability?

A) Use RDS read replicas for failover
B) Enable RDS Multi-AZ deployment
C) Migrate to Aurora PostgreSQL
D) Take frequent automated snapshots

---

<!-- domain: 3-High-Performing | difficulty: hard | services: DynamoDB -->
**Question 3**
A DynamoDB table uses a partition key of `user_id` and a sort key of `timestamp`. The application needs to query all orders for a specific product across all users for the last 30 days. What should be implemented?

A) Perform a full table Scan with a filter expression
B) Create a Global Secondary Index (GSI) with `product_id` as the partition key and `timestamp` as the sort key
C) Change the table's partition key to `product_id`
D) Use DynamoDB Streams to maintain a separate table

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: EC2, Auto Scaling -->
**Question 4**
An Auto Scaling group runs a fault-tolerant web application. The base load requires 4 instances, and peaks require up to 12 instances. The application can handle occasional instance termination. What purchasing strategy MINIMIZES costs?

A) All On-Demand instances
B) 4 Reserved Instances for base + On-Demand for peaks
C) 4 Reserved Instances for base + Spot Instances for peaks
D) All Spot Instances

---

<!-- domain: 1-Secure | difficulty: hard | services: KMS -->
**Question 5**
A company needs to encrypt data and requires their own key material rather than AWS-generated key material. They must be able to delete the key material to render data unreadable immediately. Which KMS feature supports this?

A) AWS Managed Keys
B) Customer Managed Keys with AWS-generated material
C) Customer Managed Keys with imported key material
D) CloudHSM

---

<!-- domain: 2-Resilient | difficulty: medium | services: S3, Lambda -->
**Question 6**
A media processing pipeline triggers a Lambda function when files are uploaded to S3. During traffic spikes, some Lambda invocations are being throttled. How should the architecture be changed to ensure NO files are lost?

A) Increase Lambda reserved concurrency
B) Configure S3 Event Notifications to send to an SQS queue, and have Lambda poll the queue
C) Use S3 Replication to a second bucket
D) Enable S3 Event Bridge integration and use Step Functions

---

<!-- domain: 3-High-Performing | difficulty: medium | services: EBS -->
**Question 7**
An application on EC2 requires temporary storage with very high IOPS (hundreds of thousands) for a cache that can be rebuilt if lost. What storage option provides the HIGHEST performance?

A) EBS io2 Block Express
B) EBS gp3
C) Instance Store (NVMe)
D) Amazon EFS

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: NAT Gateway -->
**Question 8**
A company has 10 private subnets across 3 AZs, each with its own NAT Gateway. Monthly NAT Gateway costs are $1,000+. How can they reduce costs while maintaining availability?

A) Use a single NAT Gateway for all subnets
B) Use one NAT Gateway per AZ instead of per subnet
C) Replace NAT Gateways with NAT instances
D) Use VPC endpoints for AWS services and reduce internet-bound traffic

---

<!-- domain: 1-Secure | difficulty: medium | services: VPC -->
**Question 9**
A company's security policy requires that all data in transit between EC2 instances and an RDS database must be encrypted. How can this be achieved?

A) Enable encryption at rest on the RDS instance
B) Configure SSL/TLS connections between the application and RDS
C) Use a VPN between the EC2 instance and RDS
D) Place both in the same security group

---

<!-- domain: 2-Resilient | difficulty: hard | services: Aurora, Route 53 -->
**Question 10**
A company needs their application to survive an entire AWS Region failure with an RPO of less than 1 second and an RTO of less than 1 minute for the database tier. Which solution meets these requirements?

A) RDS Multi-AZ with cross-region read replicas
B) Aurora Global Database with managed planned failover
C) DynamoDB Global Tables
D) Aurora with automated backups copied to another region

---

<!-- domain: 3-High-Performing | difficulty: medium | services: ELB -->
**Question 11**
A company runs a microservices application where each service communicates via HTTP/2 and gRPC. They need a load balancer that supports these protocols. Which load balancer type should be used?

A) Classic Load Balancer
B) Application Load Balancer
C) Network Load Balancer
D) Gateway Load Balancer

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: S3 -->
**Question 12**
A company has 50 TB of data in S3 Standard. The data is accessed once a month for monthly reports. Each access reads the entire dataset. Which storage class is MOST cost-effective?

A) S3 Standard
B) S3 Standard-IA
C) S3 One Zone-IA
D) S3 Intelligent-Tiering

---

<!-- domain: 1-Secure | difficulty: medium | services: CloudTrail -->
**Question 13**
A company wants to ensure that CloudTrail log files have not been tampered with after delivery to S3. Which feature provides this guarantee?

A) S3 Versioning
B) CloudTrail log file integrity validation
C) S3 Object Lock
D) KMS encryption of log files

---

<!-- domain: 2-Resilient | difficulty: medium | services: EC2 -->
**Question 14**
A company runs a stateless web application on EC2 instances. They need the application to automatically recover if an instance's underlying hardware fails. Which solution provides automatic recovery with LEAST operational overhead?

A) CloudWatch alarm with EC2 auto-recovery action
B) Auto Scaling group with minimum capacity of 1
C) Lambda function that monitors and replaces instances
D) Manual replacement by the operations team

---

<!-- domain: 3-High-Performing | difficulty: medium | services: Lambda, API Gateway -->
**Question 15**
A serverless API built with API Gateway and Lambda has a response time requirement of under 100ms. Some endpoints return data that rarely changes. What is the MOST effective way to reduce response times?

A) Increase Lambda memory allocation
B) Enable API Gateway caching
C) Use Lambda provisioned concurrency
D) Implement DynamoDB DAX

---

<!-- domain: 4-Cost-Optimized | difficulty: hard | services: EC2 -->
**Question 16**
A company runs 100 identical EC2 instances that process independent tasks from an SQS queue. The workload is steady and runs 24/7. Individual task failures are tolerable. What is the MOST cost-effective architecture?

A) 100 On-Demand instances
B) 100 Spot Instances with a Spot Fleet
C) 70 Reserved Instances + 30 Spot Instances
D) 100 Reserved Instances

---

<!-- domain: 1-Secure | difficulty: medium | services: IAM -->
**Question 17**
A developer needs temporary credentials to access AWS resources from an application running on an EC2 instance. What is the MOST secure method?

A) Store access keys in environment variables
B) Attach an IAM role to the EC2 instance
C) Store access keys in the application code
D) Use the root account credentials

---

<!-- domain: 2-Resilient | difficulty: medium | services: S3 -->
**Question 18**
A company needs to replicate S3 objects to a bucket in the same region for compliance (separate account) while maintaining the original object's metadata and encryption. Which feature should be used?

A) S3 Cross-Region Replication (CRR)
B) S3 Same-Region Replication (SRR)
C) S3 Batch Operations to copy objects
D) AWS DataSync

---

<!-- domain: 3-High-Performing | difficulty: medium | services: CloudFront -->
**Question 19**
A company serves a web application from EC2 instances behind an ALB. They want to cache dynamic content at the edge based on the user's session cookie. How should CloudFront be configured?

A) Forward all headers to the origin
B) Forward only the session cookie in the cache key and set a short TTL
C) Disable caching for dynamic content
D) Use Lambda@Edge for all content

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: Elastic Beanstalk -->
**Question 20**
A development team deploys their application using Elastic Beanstalk with a load-balanced environment. The environment runs 24/7 but is only used during business hours (40 hours/week). How can they reduce costs?

A) Use a single-instance environment for development
B) Schedule environment scaling to zero instances during off-hours
C) Switch to a Spot-based environment
D) Use a Worker environment instead

---

<!-- domain: 1-Secure | difficulty: hard | services: Organizations, SCP -->
**Question 21**
An organization wants to allow all AWS services by default but prevent any account from disabling CloudTrail or deleting CloudTrail logs. Which SCP strategy should be used?

A) Deny all services, then allow specific services
B) Allow all services (FullAWSAccess), then attach a deny SCP for CloudTrail disable/delete actions
C) Create IAM policies in each account
D) Use AWS Config to detect CloudTrail changes

---

<!-- domain: 2-Resilient | difficulty: medium | services: DynamoDB -->
**Question 22**
A company uses DynamoDB on-demand mode. A sudden spike to 10x normal traffic causes throttling errors before on-demand can scale. How can this be prevented?

A) Switch to provisioned mode with auto scaling
B) Enable DynamoDB Accelerator (DAX) to absorb reads
C) Pre-warm the table by gradually increasing traffic before the expected spike
D) Increase the DynamoDB table's read/write limits

---

<!-- domain: 3-High-Performing | difficulty: hard | services: Kinesis, Lambda -->
**Question 23**
A company processes IoT sensor data from 10,000 devices. Each device sends data every second. The data must be processed within 500ms and stored in DynamoDB. Which architecture handles this scale?

A) IoT devices → SQS → Lambda → DynamoDB
B) IoT devices → Kinesis Data Streams (with enhanced fan-out) → Lambda → DynamoDB
C) IoT devices → SNS → Lambda → DynamoDB
D) IoT devices → Kinesis Firehose → DynamoDB

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: CloudWatch -->
**Question 24**
A company has 1,000 custom CloudWatch metrics costing $300/month. Most metrics are rarely viewed. How can they reduce CloudWatch costs?

A) Reduce the metric resolution from high-resolution to standard
B) Review and remove unused custom metrics from the application code
C) Switch to a third-party monitoring solution
D) Aggregate multiple metrics into fewer composite metrics

---

<!-- domain: 1-Secure | difficulty: medium | services: VPC, NACLs -->
**Question 25**
A solutions architect is configuring Network ACLs for a new VPC. The team notices that after creating a new NACL and associating it with a subnet, all traffic is blocked. Why?

A) NACLs are stateful and require explicit outbound rules
B) New NACLs deny all inbound and outbound traffic by default
C) Security groups are overriding the NACL
D) The route table is misconfigured

---

<!-- domain: 2-Resilient | difficulty: medium | services: ECS, Fargate -->
**Question 26**
A company runs a containerized application on ECS Fargate. One task occasionally fails due to a bug, causing partial outage. How can the application maintain availability during task failures?

A) Increase task CPU and memory
B) Configure an ECS Service with desired count > 1 and health checks
C) Use ECS on EC2 instances instead
D) Add a dead-letter queue

---

<!-- domain: 3-High-Performing | difficulty: medium | services: S3 -->
**Question 27**
An application uploads thousands of objects per second to S3. All objects use the prefix `data/2024/01/15/`. The application experiences HTTP 503 errors. How can this be resolved?

A) Enable S3 Transfer Acceleration
B) Randomize the object key prefix (e.g., add a hex hash prefix)
C) Increase the S3 bucket's request rate limit
D) Use multipart upload for all objects

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: EFS -->
**Question 28**
A company uses Amazon EFS Standard for a shared file system. Analysis shows that 80% of files haven't been accessed in 60 days. How can they reduce EFS costs?

A) Migrate to S3
B) Enable EFS Lifecycle Management to transition to EFS Infrequent Access
C) Delete old files
D) Switch to EFS One Zone storage class

---

<!-- domain: 1-Secure | difficulty: medium | services: EC2, SSM -->
**Question 29**
A security audit found that developers are using SSH with key pairs to access production EC2 instances. The security team wants to eliminate SSH access while maintaining the ability to troubleshoot instances. What should replace SSH?

A) AWS Systems Manager Session Manager
B) EC2 Instance Connect
C) Remote Desktop Protocol (RDP)
D) VPN with bastion host

---

<!-- domain: 2-Resilient | difficulty: hard | services: CloudFormation -->
**Question 30**
A CloudFormation stack update failed midway, leaving some resources in the new state and some in the old. The stack is now in UPDATE_ROLLBACK_FAILED state. What should the architect do?

A) Delete the stack and recreate it
B) Use the continue update rollback feature, skipping the failed resources if necessary
C) Manually fix the resources and retry the update
D) Create a new stack from the old template

---

<!-- domain: 3-High-Performing | difficulty: medium | services: RDS -->
**Question 31**
A company's application has a read-heavy workload (90% reads, 10% writes) against an RDS MySQL database. The primary database is experiencing high CPU from read queries. What is the BEST approach to reduce the load?

A) Upgrade to a larger instance class
B) Create RDS read replicas and direct read traffic to them
C) Enable Multi-AZ for read distribution
D) Increase storage IOPS

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: Data Transfer -->
**Question 32**
A company's three-tier application has its web tier, application tier, and database tier each in separate VPCs connected via VPC Peering. Cross-VPC data transfer costs are significant. What architecture change reduces costs?

A) Use Transit Gateway instead of VPC Peering
B) Consolidate all tiers into a single VPC using subnets for isolation
C) Move to a different AWS region
D) Use AWS PrivateLink for all connections

---

<!-- domain: 1-Secure | difficulty: medium | services: S3, KMS -->
**Question 33**
A company requires that S3 objects can only be accessed by applications using a specific KMS key for decryption. How should the bucket policy be configured?

A) Require SSE-S3 encryption for all objects
B) Use a bucket policy condition requiring `aws:kms` and the specific KMS key ARN
C) Enable S3 default encryption only
D) Use client-side encryption

---

<!-- domain: 2-Resilient | difficulty: medium | services: Lambda -->
**Question 34**
A Lambda function processes messages from an SQS queue. When the function encounters a malformed message, it throws an error, and the message is retried indefinitely, blocking other messages. How should this be fixed?

A) Increase Lambda timeout
B) Configure a dead-letter queue (DLQ) on the SQS source queue with maxReceiveCount
C) Add error handling in the Lambda code to delete malformed messages
D) Both B and C — handle known errors in code and use DLQ as a safety net

---

<!-- domain: 3-High-Performing | difficulty: hard | services: ElastiCache -->
**Question 35**
A company needs a distributed cache for session management. Requirements: data persistence, automatic failover, sub-millisecond latency, and support for complex data structures (sorted sets, hashes). Which solution is BEST?

A) ElastiCache for Memcached (cluster mode)
B) ElastiCache for Redis (cluster mode enabled, Multi-AZ)
C) DynamoDB with DAX
D) RDS with read replicas

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: Lambda -->
**Question 36**
A company runs a data processing Lambda function. Currently it uses 512 MB memory, takes 10 seconds to complete, and runs 1 million times/month. Testing shows that at 1,024 MB, it completes in 5 seconds. Which config is cheaper?

A) 512 MB / 10 seconds (current)
B) 1,024 MB / 5 seconds
C) Both cost the same
D) Cannot determine without more information

---

<!-- domain: 1-Secure | difficulty: medium | services: CloudFront, S3 -->
**Question 37**
A company serves content from S3 through CloudFront. They want to ensure users can ONLY access S3 content through CloudFront, not directly via the S3 URL. What should be configured?

A) S3 bucket policy blocking all direct access
B) CloudFront Origin Access Control (OAC) with S3 bucket policy allowing only the CloudFront distribution
C) Make the S3 bucket private and use pre-signed URLs
D) Enable S3 Block Public Access

---

<!-- domain: 2-Resilient | difficulty: medium | services: Elastic Beanstalk -->
**Question 38**
A company's application is deployed on Elastic Beanstalk. They need to deploy a new version with zero downtime and the ability to quickly roll back if issues are detected. Which deployment policy should they use?

A) All at once
B) Rolling
C) Immutable
D) Blue/Green using Elastic Beanstalk environment swap

---

<!-- domain: 3-High-Performing | difficulty: medium | services: VPC -->
**Question 39**
A company runs an application across multiple AWS accounts. Services in account A need to access APIs hosted in account B's VPC with low latency and without exposing the APIs to the internet. What should they use?

A) VPC Peering
B) AWS PrivateLink (VPC Endpoint Services)
C) Transit Gateway
D) VPN connection between accounts

---

<!-- domain: 4-Cost-Optimized | difficulty: hard | services: Redshift -->
**Question 40**
A company runs an Amazon Redshift cluster that is heavily used during business hours but idle overnight and weekends. How can they reduce costs while maintaining performance during business hours?

A) Use Redshift Serverless
B) Pause and resume the cluster during idle periods
C) Use smaller node types
D) Enable concurrency scaling for peak times only

---

<!-- domain: 1-Secure | difficulty: hard | services: IAM, S3 -->
**Question 41**
A company manages 50 S3 buckets. They want to ensure that an IAM role can read from all current AND future buckets without updating the policy. However, the role must NOT be able to delete objects. Which policy approach is correct?

A) List all 50 bucket ARNs with s3:GetObject
B) Use `s3:GetObject` on `arn:aws:s3:::*/*` and explicitly deny `s3:DeleteObject`
C) Use `s3:*` on all buckets
D) Create separate policies for each bucket

---

<!-- domain: 2-Resilient | difficulty: medium | services: Auto Scaling, ELB -->
**Question 42**
After enabling Auto Scaling, instances are being launched and terminated repeatedly (flapping). The ASG launches an instance, it becomes unhealthy within minutes, gets terminated, and replaced. What is the MOST likely cause?

A) The health check grace period is too short
B) The scaling cooldown period is too long
C) The target tracking scaling policy threshold is too low
D) The instance type is too small

---

<!-- domain: 3-High-Performing | difficulty: medium | services: Direct Connect -->
**Question 43**
A company has a 1 Gbps Direct Connect connection. They need to access VPCs in three different AWS regions. How should they configure this?

A) Create a separate Direct Connect connection for each region
B) Use a Direct Connect Gateway associated with Virtual Private Gateways in each region
C) Use VPN over the internet for each region
D) Use Transit Gateway in one region and VPC peering to others

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: RDS -->
**Question 44**
A company uses an RDS db.r5.4xlarge instance (16 vCPU, 128 GB RAM). Monitoring shows average CPU at 15% and memory at 20%. What should they do?

A) Keep the current instance for headroom
B) Rightsize to a smaller instance class (e.g., db.r5.xlarge)
C) Switch to Aurora Serverless
D) Use ElastiCache to offload the database

---

<!-- domain: 1-Secure | difficulty: medium | services: Cognito -->
**Question 45**
A mobile application needs to allow users to sign up with email/password and also sign in with their existing Google or Apple accounts. After authentication, users need temporary AWS credentials to upload photos to S3. Which service combination is BEST?

A) IAM users for each mobile user
B) Cognito User Pools for authentication + Cognito Identity Pools for temporary AWS credentials
C) IAM roles with SAML federation
D) API Gateway with Lambda authorizers

---

<!-- domain: 2-Resilient | difficulty: hard | services: EBS -->
**Question 46**
A database running on EC2 uses an io2 EBS volume. The company needs to take consistent backups without impacting database performance. What is the BEST approach?

A) Take an EBS snapshot directly (this is always consistent)
B) Freeze I/O on the volume, take a snapshot, then unfreeze
C) Use a read replica for backups
D) Stop the instance, take a snapshot, restart

---

<!-- domain: 3-High-Performing | difficulty: medium | services: API Gateway -->
**Question 47**
A company's REST API needs to handle 100,000 requests per second during flash sales. The API is behind API Gateway with Lambda backends. What should they configure to handle this burst?

A) API Gateway REST API with default throttling
B) API Gateway HTTP API with account-level throttle increase requested from AWS
C) Increase Lambda provisioned concurrency only
D) Deploy multiple API Gateway stages

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: S3, Glacier -->
**Question 48**
A company has a legal obligation to retain data for 5 years. After migration to S3, they want the absolute cheapest storage. Data retrieval would only happen in case of a legal audit (expected once in 5 years). Which storage class is MOST cost-effective?

A) S3 Standard-IA
B) S3 Glacier Flexible Retrieval
C) S3 Glacier Deep Archive
D) S3 One Zone-IA

---

<!-- domain: 1-Secure | difficulty: medium | services: VPC -->
**Question 49**
A company needs to inspect all traffic entering and leaving their VPC for compliance. They want to use third-party security appliances (firewalls) from the AWS Marketplace. Which load balancer type enables this architecture?

A) Application Load Balancer
B) Network Load Balancer
C) Gateway Load Balancer
D) Classic Load Balancer

---

<!-- domain: 2-Resilient | difficulty: medium | services: DynamoDB -->
**Question 50**
A global application needs a multi-region active-active database with single-digit millisecond read/write latency in each region and automatic conflict resolution. Which solution is BEST?

A) Aurora Global Database
B) DynamoDB Global Tables
C) RDS with cross-region read replicas
D) ElastiCache Global Datastore

---

<!-- domain: 3-High-Performing | difficulty: medium | services: Snow Family -->
**Question 51**
A company needs to migrate 80 TB of data to AWS. Their internet connection is 100 Mbps. They need the data in S3 within 2 weeks. Which solution is FASTEST?

A) S3 Transfer Acceleration
B) AWS Snowball Edge Storage Optimized
C) AWS DataSync over the internet
D) Upload directly to S3

---

<!-- domain: 4-Cost-Optimized | difficulty: hard | services: EC2, Auto Scaling -->
**Question 52**
A company runs an e-commerce application that has predictable peak hours (12 PM–2 PM daily) and experiences occasional unexpected viral traffic. How should Auto Scaling be configured for cost and performance?

A) Target tracking scaling only
B) Scheduled scaling for peak hours + target tracking for unexpected spikes
C) Step scaling only with aggressive thresholds
D) Manual scaling based on expected traffic patterns

---

<!-- domain: 1-Secure | difficulty: hard | services: S3, Organizations -->
**Question 53**
A company wants to prevent even account administrators from deleting specific S3 objects for regulatory compliance. The retention period is 7 years. Which feature should be used?

A) S3 Versioning with MFA Delete
B) S3 Object Lock in Compliance mode
C) S3 Object Lock in Governance mode
D) S3 Bucket Policy denying delete

---

<!-- domain: 2-Resilient | difficulty: medium | services: EventBridge, Lambda -->
**Question 54**
A company needs to run a daily data processing job at 2 AM UTC. The job takes 10 minutes and writes results to DynamoDB. Which is the MOST reliable and cost-effective solution?

A) EC2 instance running a cron job
B) EventBridge scheduled rule triggering a Lambda function
C) ECS scheduled task
D) Step Functions with a Wait state

---

<!-- domain: 3-High-Performing | difficulty: medium | services: DynamoDB -->
**Question 55**
A DynamoDB table experiences throttling on a few hot partition keys while overall table utilization is low. What should be done to resolve this?

A) Increase the table's provisioned capacity
B) Redesign the partition key to distribute writes more evenly
C) Enable DynamoDB auto scaling
D) Switch to on-demand capacity mode

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: VPC Endpoints -->
**Question 56**
A company's EC2 instances in private subnets make millions of API calls to S3 and DynamoDB daily. All traffic goes through a NAT Gateway. How can they reduce NAT Gateway data processing costs?

A) Use larger NAT Gateway instances
B) Create VPC Gateway Endpoints for S3 and DynamoDB
C) Use VPC Peering
D) Compress all data before sending to S3

---

<!-- domain: 1-Secure | difficulty: medium | services: Shield -->
**Question 57**
A company has a high-profile website that has been the target of large-scale DDoS attacks. They want 24/7 access to the AWS DDoS Response Team (DRT) and cost protection against DDoS-related scaling charges. Which service tier is required?

A) AWS Shield Standard
B) AWS Shield Advanced
C) AWS WAF
D) Amazon GuardDuty

---

<!-- domain: 2-Resilient | difficulty: medium | services: SNS -->
**Question 58**
An SNS topic sends critical alerts to an HTTPS endpoint. Occasionally, the endpoint is down and messages are lost. How can message durability be improved?

A) Increase the SNS delivery retry policy
B) Add an SQS queue subscription to the SNS topic as a persistent store
C) Use SNS FIFO topics
D) Enable SNS message archiving

---

<!-- domain: 3-High-Performing | difficulty: hard | services: Aurora -->
**Question 59**
An application performs a mix of OLTP writes and read-heavy reporting queries. The reporting queries are degrading OLTP performance on the Aurora primary. What is the BEST way to isolate the workloads?

A) Use Aurora read replicas with a custom endpoint for reporting
B) Increase the primary instance size
C) Enable Aurora Parallel Query
D) Use Aurora Serverless

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: Trusted Advisor, Cost Explorer -->
**Question 60**
A company wants to analyze their AWS spending trends, forecast future costs, and identify Reserved Instance purchase recommendations. Which tool provides ALL of these capabilities?

A) AWS Trusted Advisor
B) AWS Cost Explorer
C) AWS Budgets
D) CloudWatch Billing Alarms

---

<!-- domain: 1-Secure | difficulty: medium | services: IAM -->
**Question 61**
A company wants to enforce that all IAM users in their account must use MFA. They also want to prevent users from changing their own MFA settings once enabled. What is the BEST approach?

A) Create an IAM policy that denies all actions unless MFA is present (aws:MultiFactorAuthPresent condition)
B) Enable MFA at the account level in IAM settings
C) Use an SCP requiring MFA
D) Create a Lambda function that checks MFA status

---

<!-- domain: 2-Resilient | difficulty: medium | services: Storage Gateway -->
**Question 62**
A company needs to back up on-premises application data to AWS while maintaining a local cache for low-latency access. The backup must be stored in S3. Which Storage Gateway mode should be used?

A) File Gateway
B) Volume Gateway (Cached Volumes)
C) Volume Gateway (Stored Volumes)
D) Tape Gateway

---

<!-- domain: 3-High-Performing | difficulty: medium | services: Route 53 -->
**Question 63**
A company hosts their application in us-west-2 and eu-central-1. Most users are in the US and Europe. They want users to be automatically directed to the nearest region while allowing manual traffic shifting during deployments. Which Route 53 routing configuration achieves this?

A) Latency-based routing with weighted routing as alias targets
B) Geolocation routing only
C) Simple routing with multiple values
D) Failover routing

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: DMS -->
**Question 64**
A company wants to migrate a 10 TB Oracle database to Aurora PostgreSQL. The migration must have minimal downtime. They also need to convert stored procedures. Which approach is correct?

A) Use DMS for a full load migration, then switch
B) Use SCT to convert the schema, then DMS with CDC for continuous replication during cutover
C) Export/import via pg_dump
D) Use Aurora's built-in Oracle compatibility mode

---

<!-- domain: 2-Resilient | difficulty: medium | services: Backup, Organizations -->
**Question 65**
A company with 30 AWS accounts needs to enforce a backup policy: all RDS databases and EBS volumes must be backed up daily with 30-day retention. Individual account owners must not be able to modify or delete backups. How should this be implemented?

A) Create AWS Backup backup plans in each account manually
B) Use AWS Backup with Organization-level backup policies and backup vault lock
C) Use CloudFormation StackSets to deploy backup scripts
D) Enable automated snapshots on each RDS instance
