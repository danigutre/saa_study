---
exam: "Practice Exam 1"
version: "SAA-C03"
questions: 65
time_limit: "130 minutes"
passing_score: 720
---

# Practice Exam 1 — AWS Solutions Architect Associate (SAA-C03)

**Instructions**: 65 questions, 130 minutes. Choose the best answer(s). Some questions have multiple correct answers (indicated). Passing score: 720/1000.

---

<!-- domain: 1-Secure | difficulty: medium | services: IAM -->
**Question 1**
A company wants to grant a third-party auditing firm read-only access to specific S3 buckets in their production account. The access should be temporary and revocable. What is the MOST secure approach?

A) Create an IAM user with programmatic access and share the credentials
B) Create a cross-account IAM role with read-only S3 permissions and an external ID condition
C) Make the S3 buckets public with a restrictive bucket policy
D) Share the root account credentials with the auditing firm

---

<!-- domain: 2-Resilient | difficulty: medium | services: EC2, Auto Scaling, ELB -->
**Question 2**
A web application runs on EC2 instances behind an Application Load Balancer across two Availability Zones. The company needs to ensure the application can handle sudden traffic spikes and maintain availability if an AZ fails. Which combination of actions should be taken? (Choose TWO)

A) Use a Network Load Balancer instead of an ALB
B) Configure an Auto Scaling group with instances in at least two AZs
C) Enable cross-zone load balancing on the ALB
D) Deploy all instances in a single AZ for lower latency
E) Use a launch template with a fixed number of instances

---

<!-- domain: 3-High-Performing | difficulty: medium | services: S3 -->
**Question 3**
A company stores millions of objects in S3. They need to minimize storage costs for data that is accessed unpredictably — sometimes frequently, sometimes not for months. Which S3 storage class is MOST cost-effective?

A) S3 Standard
B) S3 Standard-IA
C) S3 Intelligent-Tiering
D) S3 Glacier Instant Retrieval

---

<!-- domain: 4-Cost-Optimized | difficulty: easy | services: EC2 -->
**Question 4**
A development team runs non-critical batch processing jobs that can tolerate interruptions. Which EC2 purchasing option provides the MOST cost savings?

A) On-Demand Instances
B) Reserved Instances (1-year, no upfront)
C) Spot Instances
D) Dedicated Hosts

---

<!-- domain: 1-Secure | difficulty: medium | services: KMS, S3 -->
**Question 5**
A company must encrypt all data stored in S3 and maintain control over the encryption keys. They also need to audit key usage. Which encryption approach meets these requirements?

A) SSE-S3 (S3-managed keys)
B) SSE-KMS (AWS KMS-managed keys)
C) SSE-C (customer-provided keys)
D) Client-side encryption with an on-premises HSM

---

<!-- domain: 2-Resilient | difficulty: hard | services: RDS, Aurora -->
**Question 6**
A company runs a mission-critical application on Amazon RDS MySQL. They require sub-second read latency for a global user base and automatic failover with minimal data loss. Which solution BEST meets these requirements?

A) RDS Multi-AZ with read replicas in each region
B) Amazon Aurora MySQL with Aurora Global Database
C) RDS with cross-region read replicas and Route 53 failover
D) DynamoDB Global Tables

---

<!-- domain: 3-High-Performing | difficulty: medium | services: CloudFront, S3 -->
**Question 7**
A media company distributes large video files to users worldwide. Users in Asia and Europe report slow download speeds. The content is stored in an S3 bucket in us-east-1. What should the solutions architect recommend?

A) Enable S3 Transfer Acceleration
B) Create S3 buckets in each region and replicate content
C) Place an Amazon CloudFront distribution in front of the S3 bucket
D) Use AWS Global Accelerator

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: Lambda, EC2 -->
**Question 8**
A company has an API that receives 50 requests per day, each taking approximately 2 seconds to process. The current implementation uses a t3.medium EC2 instance running 24/7. How can the company MOST reduce costs?

A) Switch to a t3.nano instance
B) Purchase a 1-year Reserved Instance
C) Migrate the API to AWS Lambda behind API Gateway
D) Use a Spot Instance

---

<!-- domain: 1-Secure | difficulty: medium | services: VPC -->
**Question 9**
A solutions architect needs to allow an application in a private subnet to download software updates from the internet while preventing inbound connections from the internet. Which solution should be used?

A) Internet Gateway attached to the VPC
B) NAT Gateway in a public subnet with a route from the private subnet
C) VPC Endpoint for S3
D) Attach an Elastic IP to the instances in the private subnet

---

<!-- domain: 2-Resilient | difficulty: hard | services: SQS, Lambda -->
**Question 10**
An application processes uploaded images. Occasionally, the processing Lambda function fails due to transient errors. Images that fail processing are lost. How should the architect ensure ALL images are eventually processed?

A) Increase the Lambda function timeout
B) Use an SQS queue with a dead-letter queue between upload and processing
C) Set up a CloudWatch alarm to notify when processing fails
D) Increase Lambda concurrency limits

---

<!-- domain: 3-High-Performing | difficulty: medium | services: DynamoDB -->
**Question 11**
A gaming application needs single-digit millisecond read latency for a session store that handles millions of requests per second. The data model is simple key-value pairs. Which database is the BEST fit?

A) Amazon RDS PostgreSQL with read replicas
B) Amazon Aurora MySQL
C) Amazon DynamoDB
D) Amazon ElastiCache for Redis

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: S3, Glacier -->
**Question 12**
A healthcare company must retain patient records for 7 years by regulation. The records are rarely accessed after 30 days but must be retrievable within 12 hours when needed. Which storage strategy is MOST cost-effective?

A) Store all records in S3 Standard
B) Store in S3 Standard for 30 days, then transition to S3 Glacier Flexible Retrieval using a lifecycle policy
C) Store in S3 Standard-IA from the start
D) Store in S3 Glacier Deep Archive from the start

---

<!-- domain: 1-Secure | difficulty: hard | services: Cognito, ALB -->
**Question 13**
A company is building a web application that requires user registration, sign-in, and social identity federation (Google, Facebook). The application runs on ECS behind an ALB. What is the MOST operationally efficient solution for authentication?

A) Build a custom authentication microservice
B) Use Amazon Cognito User Pools integrated with the ALB
C) Use IAM users for each application user
D) Implement SAML federation with Active Directory

---

<!-- domain: 2-Resilient | difficulty: medium | services: Route 53 -->
**Question 14**
A company runs identical applications in us-east-1 and eu-west-1 for disaster recovery. They want to route users to the nearest healthy region and automatically failover if a region is unhealthy. Which Route 53 routing policy should be used?

A) Simple routing
B) Weighted routing with health checks
C) Latency-based routing with health checks and failover
D) Geolocation routing

---

<!-- domain: 3-High-Performing | difficulty: medium | services: EBS -->
**Question 15**
A database running on EC2 requires 64,000 IOPS and 1,000 MB/s throughput. The data is critical and must survive instance failure. Which EBS volume type should be used?

A) gp3 (General Purpose SSD)
B) io2 Block Express
C) st1 (Throughput Optimized HDD)
D) Instance Store

---

<!-- domain: 4-Cost-Optimized | difficulty: easy | services: Trusted Advisor -->
**Question 16**
A company wants to identify idle and underutilized EC2 resources to reduce their AWS bill. Which AWS service provides these recommendations?

A) AWS Config
B) AWS Trusted Advisor
C) Amazon Inspector
D) AWS CloudTrail

---

<!-- domain: 1-Secure | difficulty: medium | services: CloudTrail, Athena -->
**Question 17**
A security team needs to investigate which IAM user deleted an S3 bucket two weeks ago. The company has CloudTrail enabled with a trail delivering logs to S3. What is the FASTEST way to find this information?

A) Search the CloudTrail Event History in the console
B) Use Amazon Athena to query the CloudTrail logs in S3
C) Review CloudWatch Logs
D) Check the S3 access logs

---

<!-- domain: 2-Resilient | difficulty: hard | services: S3, replication -->
**Question 18**
A company stores critical data in an S3 bucket in us-east-1. For disaster recovery, they need the data replicated to eu-west-1 with the same encryption. The bucket uses SSE-KMS. What should the architect configure?

A) S3 Cross-Region Replication with a KMS key in the destination region
B) AWS DataSync scheduled transfer
C) S3 Same-Region Replication
D) Lambda function triggered by S3 events to copy objects

---

<!-- domain: 3-High-Performing | difficulty: medium | services: ElastiCache -->
**Question 19**
An application repeatedly reads the same data from an RDS database, causing high CPU utilization. The data changes infrequently. What is the MOST effective way to improve read performance?

A) Add RDS read replicas
B) Implement Amazon ElastiCache in front of the database
C) Upgrade to a larger RDS instance
D) Enable RDS Multi-AZ

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: EC2, Reserved Instances -->
**Question 20**
A company has a production workload that runs 24/7 on three r5.xlarge EC2 instances. The workload is stable and predictable for the next 3 years. Which purchasing option provides the MAXIMUM cost savings?

A) On-Demand Instances
B) 3-year Reserved Instances with All Upfront payment
C) Spot Instances with on-demand fallback
D) 1-year Savings Plans with no upfront

---

<!-- domain: 1-Secure | difficulty: medium | services: WAF, Shield, CloudFront -->
**Question 21**
A company's public-facing web application has been targeted by SQL injection attacks and Layer 7 DDoS attacks. Which combination of services provides protection? (Choose TWO)

A) AWS Shield Standard
B) AWS WAF with custom rules on CloudFront
C) Security groups with IP blocking
D) AWS Shield Advanced
E) Amazon GuardDuty

---

<!-- domain: 2-Resilient | difficulty: medium | services: EFS -->
**Question 22**
A company needs shared storage accessible by multiple EC2 instances across three Availability Zones. The storage must be POSIX-compliant and support automatic scaling. Which solution is BEST?

A) Amazon EBS with Multi-Attach
B) Amazon EFS
C) Amazon S3
D) Amazon FSx for Windows File Server

---

<!-- domain: 3-High-Performing | difficulty: hard | services: API Gateway, Lambda, DynamoDB -->
**Question 23**
A serverless API must handle 10,000 requests per second with sub-10ms response times for frequently accessed data. The data is in DynamoDB. What should be added to meet the latency requirement?

A) Increase DynamoDB provisioned capacity
B) Add DynamoDB Accelerator (DAX) as a caching layer
C) Use Lambda provisioned concurrency
D) Implement API Gateway caching

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: RDS -->
**Question 24**
A startup has a development database that is only used during business hours (8 AM–6 PM, Monday–Friday). The database currently runs on RDS 24/7. How can they MOST reduce costs without changing the application?

A) Stop the RDS instance during off-hours using a scheduled Lambda function
B) Use Aurora Serverless v2
C) Migrate to DynamoDB on-demand
D) Use a smaller RDS instance class

---

<!-- domain: 1-Secure | difficulty: medium | services: VPC, PrivateLink -->
**Question 25**
A company needs to access an Amazon S3 API from EC2 instances in a private subnet without the traffic traversing the internet. Which solution is MOST appropriate?

A) NAT Gateway
B) VPC Gateway Endpoint for S3
C) VPN connection
D) Internet Gateway with restrictive security groups

---

<!-- domain: 2-Resilient | difficulty: medium | services: Auto Scaling -->
**Question 26**
An Auto Scaling group runs a web application. During a recent failure, the ASG replaced an unhealthy instance, but users experienced downtime because the new instance took 5 minutes to warm up. How can this be addressed?

A) Increase the health check grace period
B) Use a warm pool with pre-initialized instances
C) Increase the minimum capacity of the ASG
D) Disable scale-in protection

---

<!-- domain: 3-High-Performing | difficulty: medium | services: Kinesis -->
**Question 27**
A company needs to ingest and process clickstream data from their website in real-time. They process 50,000 events per second and need to retain data for 7 days for reprocessing. Which service is BEST suited?

A) Amazon SQS
B) Amazon Kinesis Data Streams
C) Amazon Kinesis Data Firehose
D) Amazon SNS

---

<!-- domain: 4-Cost-Optimized | difficulty: hard | services: S3, lifecycle -->
**Question 28**
A company stores 500 TB of log files in S3 Standard. Analysis shows: files are frequently accessed for 7 days, occasionally accessed for 30 days, and rarely accessed after that. After 1 year, files can be deleted. Which lifecycle configuration is MOST cost-effective?

A) S3 Standard → S3 Standard-IA (day 30) → S3 Glacier Flexible Retrieval (day 90) → Delete (day 365)
B) S3 Intelligent-Tiering for all data
C) S3 Standard → S3 One Zone-IA (day 7) → S3 Glacier Deep Archive (day 30) → Delete (day 365)
D) Keep all data in S3 Standard and delete after 365 days

---

<!-- domain: 1-Secure | difficulty: medium | services: Organizations, SCP -->
**Question 29**
A company with 50 AWS accounts wants to prevent any account from launching EC2 instances outside of approved regions (us-east-1 and eu-west-1). What is the MOST effective way to enforce this?

A) Create an IAM policy in each account denying EC2 in other regions
B) Use a Service Control Policy (SCP) attached to the Organization root
C) Use AWS Config rules to detect non-compliant instances
D) Configure VPC to only allow specific regions

---

<!-- domain: 2-Resilient | difficulty: medium | services: DynamoDB -->
**Question 30**
A company uses DynamoDB for their primary database. They need to protect against accidental table deletion and enable point-in-time recovery. Which actions should be taken? (Choose TWO)

A) Enable DynamoDB Point-in-Time Recovery (PITR)
B) Enable DynamoDB Streams
C) Enable deletion protection on the table
D) Create a DynamoDB Global Table
E) Use DynamoDB on-demand capacity

---

<!-- domain: 3-High-Performing | difficulty: medium | services: Lambda -->
**Question 31**
A Lambda function that processes API requests experiences cold start latency of 3 seconds, impacting user experience. The function uses a VPC connection and initializes a database connection pool. How can cold starts be minimized?

A) Increase the Lambda memory allocation
B) Configure Lambda provisioned concurrency
C) Reduce the deployment package size
D) Use Lambda@Edge

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: EBS -->
**Question 32**
A company runs several EC2 instances with gp2 EBS volumes. Many volumes are under 1 TB and not using burst credits efficiently. How can they optimize performance and potentially reduce costs?

A) Migrate to io2 volumes
B) Migrate from gp2 to gp3 volumes
C) Migrate to st1 volumes
D) Enable EBS Multi-Attach

---

<!-- domain: 1-Secure | difficulty: hard | services: Secrets Manager, Parameter Store -->
**Question 33**
An application running on ECS needs to retrieve database credentials securely. The credentials must be rotated automatically every 30 days. Which solution BEST meets these requirements?

A) Store credentials in environment variables
B) Store credentials in AWS Systems Manager Parameter Store (SecureString)
C) Store credentials in AWS Secrets Manager with automatic rotation
D) Store credentials in an encrypted S3 file

---

<!-- domain: 2-Resilient | difficulty: medium | services: CloudFormation -->
**Question 34**
A company deploys infrastructure using CloudFormation. After a stack update, they discover the new deployment has a bug. They need to quickly revert to the previous version. What is the BEST approach?

A) Delete the stack and create a new one from the previous template
B) Use CloudFormation rollback to the previous stack configuration
C) Manually undo the changes using the AWS Console
D) Restore from an S3 backup

---

<!-- domain: 3-High-Performing | difficulty: medium | services: S3, Transfer Acceleration -->
**Question 35**
A global company needs to upload large files (10+ GB) to an S3 bucket in us-east-1 from offices worldwide. Uploads from distant regions are slow. Which TWO features should be used? (Choose TWO)

A) S3 Transfer Acceleration
B) S3 Multipart Upload
C) S3 Cross-Region Replication
D) CloudFront with custom origins
E) S3 Object Lock

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: CloudWatch -->
**Question 36**
A company pays for detailed monitoring on 500 EC2 instances but the operations team only checks metrics once per hour. How can they reduce monitoring costs without impacting their workflow?

A) Disable CloudWatch monitoring entirely
B) Switch from detailed monitoring (1-minute) to basic monitoring (5-minute)
C) Use third-party monitoring tools
D) Reduce the number of custom dashboards

---

<!-- domain: 1-Secure | difficulty: medium | services: IAM, S3 -->
**Question 37**
A company wants to ensure that all S3 buckets in their account are encrypted. New buckets should automatically be encrypted and existing unencrypted buckets should be flagged. Which combination of services achieves this? (Choose TWO)

A) S3 default encryption at the account level
B) AWS Config rule to detect unencrypted buckets
C) AWS WAF rule for S3
D) KMS automatic key rotation
E) S3 Block Public Access

---

<!-- domain: 2-Resilient | difficulty: hard | services: Aurora -->
**Question 38**
A company's application requires 99.99% database availability. They use Aurora MySQL. The application can tolerate a few seconds of read disruption during failover. How should Aurora be configured?

A) Single Aurora instance with automated backups
B) Aurora Multi-AZ cluster with at least one read replica
C) Aurora Global Database across two regions
D) Aurora with RDS Proxy

---

<!-- domain: 3-High-Performing | difficulty: medium | services: ECS, Fargate -->
**Question 39**
A company runs microservices on ECS. One service experiences variable traffic — from 10 to 10,000 requests per second. The team doesn't want to manage EC2 instance capacity. Which compute option is BEST?

A) ECS on EC2 with Auto Scaling
B) ECS on Fargate with Application Auto Scaling
C) EKS on EC2
D) Lambda functions

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: Data Transfer -->
**Question 40**
A company's architecture involves EC2 instances in us-east-1 frequently transferring data to EC2 instances in eu-west-1. Data transfer costs are significant. How can cross-region data transfer costs be MOST reduced?

A) Use VPC Peering between regions
B) Compress data before transferring and cache frequently accessed data locally
C) Use AWS Direct Connect
D) Transfer data through S3 with lifecycle policies

---

<!-- domain: 1-Secure | difficulty: medium | services: GuardDuty -->
**Question 41**
A security team wants to detect cryptocurrency mining on compromised EC2 instances, unauthorized API calls from unusual locations, and data exfiltration from S3 buckets. Which service provides these detections automatically?

A) AWS Config
B) Amazon GuardDuty
C) AWS CloudTrail
D) Amazon Inspector

---

<!-- domain: 2-Resilient | difficulty: medium | services: S3 -->
**Question 42**
A company accidentally deleted critical objects from an S3 bucket. They want to protect against future accidental deletions while still allowing authorized deletions. What should be enabled?

A) S3 Cross-Region Replication
B) S3 Versioning with MFA Delete
C) S3 Object Lock in Governance mode
D) S3 Lifecycle policies

---

<!-- domain: 3-High-Performing | difficulty: hard | services: Direct Connect -->
**Question 43**
A company requires a consistent, low-latency connection between their on-premises data center and AWS with 10 Gbps throughput. The connection must be encrypted. Which solution meets these requirements?

A) AWS Site-to-Site VPN
B) AWS Direct Connect with a VPN over the Direct Connect connection
C) Multiple Site-to-Site VPN connections with ECMP
D) AWS Direct Connect alone

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: Lambda -->
**Question 44**
A Lambda function is configured with 1,024 MB of memory. Monitoring shows it uses only 200 MB of memory and 30% of CPU. The function runs millions of times per month. How can the company optimize cost?

A) Increase memory to improve execution speed
B) Use AWS Lambda Power Tuning to find the optimal memory setting
C) Migrate to EC2 for lower per-invocation cost
D) Reduce the timeout setting

---

<!-- domain: 1-Secure | difficulty: medium | services: ACM, CloudFront -->
**Question 45**
A company needs to serve their website over HTTPS using a custom domain. The site is hosted on S3 behind CloudFront. How should they configure SSL/TLS?

A) Upload a self-signed certificate to CloudFront
B) Request a public certificate from AWS Certificate Manager in us-east-1 and associate it with the CloudFront distribution
C) Use the default CloudFront certificate
D) Configure HTTPS on the S3 bucket directly

---

<!-- domain: 2-Resilient | difficulty: medium | services: ELB -->
**Question 46**
A company's ALB health checks report instances as unhealthy, but the application works when accessed directly. The health check path is "/" and the application returns a 302 redirect on "/". What should be done?

A) Change the health check path to a dedicated health endpoint that returns 200
B) Increase the health check timeout
C) Disable health checks
D) Change to a Network Load Balancer

---

<!-- domain: 3-High-Performing | difficulty: medium | services: VPC -->
**Question 47**
An HPC (High Performance Computing) application on EC2 requires the lowest possible network latency between instances. Which deployment strategy should be used?

A) Deploy instances in the same VPC
B) Deploy instances in a Cluster Placement Group
C) Deploy instances in a Spread Placement Group
D) Use Enhanced Networking with ENA

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: DynamoDB -->
**Question 48**
A DynamoDB table has provisioned 10,000 RCUs and 5,000 WCUs but usage varies significantly — from 500 to 8,000 RCUs throughout the day. What is the MOST cost-effective capacity mode?

A) Keep provisioned capacity and add auto scaling
B) Switch to on-demand capacity mode
C) Increase provisioned capacity to handle peaks
D) Use DynamoDB reserved capacity

---

<!-- domain: 1-Secure | difficulty: hard | services: IAM Identity Center, Organizations -->
**Question 49**
A company with 20 AWS accounts in an Organization wants to provide single sign-on access for 500 employees using their existing corporate Active Directory. What is the RECOMMENDED approach?

A) Create IAM users in each account
B) Configure AWS IAM Identity Center with Active Directory as the identity source
C) Set up SAML federation in each account individually
D) Use Amazon Cognito User Pools

---

<!-- domain: 2-Resilient | difficulty: medium | services: Backup -->
**Question 50**
A company needs a centralized backup solution that covers EC2, RDS, DynamoDB, EFS, and S3. Backups must be retained for 90 days with cross-region copies. Which service should they use?

A) Create individual backup scripts for each service
B) AWS Backup with a backup plan and cross-region copy rule
C) CloudFormation templates to recreate resources
D) S3 Cross-Region Replication

---

<!-- domain: 3-High-Performing | difficulty: medium | services: CloudFront, Lambda@Edge -->
**Question 51**
A company serves content through CloudFront. They need to resize images dynamically based on the viewer's device type (mobile vs desktop) at the edge. Which solution has the LOWEST latency?

A) Resize images on the origin server based on User-Agent header
B) Use Lambda@Edge to resize images at CloudFront edge locations
C) Pre-generate all image sizes and use CloudFront cache behaviors
D) Use an EC2 fleet for image processing

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: Storage Gateway -->
**Question 52**
A company has 100 TB of on-premises file data. They want to reduce on-premises storage costs while maintaining low-latency access to frequently used files. Which solution is MOST cost-effective?

A) AWS DataSync to migrate everything to S3
B) AWS Storage Gateway (File Gateway) with S3 as the backing store
C) Amazon FSx for Windows File Server
D) AWS Snowball Edge to transfer data

---

<!-- domain: 1-Secure | difficulty: medium | services: VPC, Security Groups, NACLs -->
**Question 53**
A solutions architect needs to block a specific IP address from accessing an application on EC2 instances behind an ALB. What is the MOST efficient approach?

A) Add a deny rule in the security group for the specific IP
B) Add a deny rule in the Network ACL of the ALB's subnet
C) Use AWS WAF with an IP set rule on the ALB
D) Modify the route table to blackhole the IP

---

<!-- domain: 2-Resilient | difficulty: hard | services: Transit Gateway -->
**Question 54**
A company has 15 VPCs across their organization that all need to communicate with each other and with an on-premises data center via Direct Connect. What is the MOST scalable networking solution?

A) Create VPC peering between all VPCs (full mesh) and a VPN for on-premises
B) Use AWS Transit Gateway with all VPCs and the Direct Connect Gateway attached
C) Use a hub-and-spoke VPC design with route tables
D) Connect each VPC individually to Direct Connect via virtual interfaces

---

<!-- domain: 3-High-Performing | difficulty: medium | services: Redshift -->
**Question 55**
A company needs to run complex analytical queries on petabytes of structured data for business intelligence reports. Queries involve joins across multiple large tables. Which service is MOST appropriate?

A) Amazon Athena
B) Amazon Redshift
C) Amazon DynamoDB
D) Amazon RDS PostgreSQL

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: CloudFront -->
**Question 56**
A company serves static assets from S3 through CloudFront. They notice high S3 GET request costs because CloudFront cache hit ratio is only 40%. How can they reduce costs?

A) Enable S3 Transfer Acceleration
B) Increase CloudFront TTL values and normalize cache keys (query strings, headers)
C) Move assets to a cheaper S3 storage class
D) Use multiple S3 buckets across regions

---

<!-- domain: 1-Secure | difficulty: medium | services: Macie -->
**Question 57**
A company stores sensitive customer data in S3 and needs to automatically discover and classify personally identifiable information (PII) to comply with privacy regulations. Which service should they use?

A) Amazon GuardDuty
B) Amazon Macie
C) Amazon Inspector
D) AWS Config

---

<!-- domain: 2-Resilient | difficulty: medium | services: Lambda, SQS -->
**Question 58**
A company processes orders through a Lambda function that writes to a database. During peak periods, the database connection limit is exceeded and orders are lost. How can the architecture be improved for reliability?

A) Increase the database connection limit
B) Place an SQS queue in front of the Lambda function to buffer orders
C) Increase Lambda memory allocation
D) Use Lambda with RDS Proxy to manage database connections

---

<!-- domain: 3-High-Performing | difficulty: medium | services: Global Accelerator -->
**Question 59**
A company has a TCP-based gaming application running on EC2 instances in us-east-1. Players in Asia experience high latency. The application requires static IP addresses. Which service should be used?

A) Amazon CloudFront
B) AWS Global Accelerator
C) Route 53 latency-based routing
D) Application Load Balancer

---

<!-- domain: 4-Cost-Optimized | difficulty: hard | services: Compute Savings Plans -->
**Question 60**
A company runs workloads across EC2, Lambda, and Fargate. They want a single purchasing commitment that covers all three compute services with maximum flexibility. Which option is BEST?

A) EC2 Reserved Instances
B) Compute Savings Plans
C) EC2 Instance Savings Plans
D) Spot Instances for all workloads

---

<!-- domain: 1-Secure | difficulty: medium | services: CloudFormation, IAM -->
**Question 61**
A company uses CloudFormation to deploy infrastructure. They want to ensure that CloudFormation can only create resources in approved regions and cannot create IAM users with admin policies. How should this be controlled?

A) Use IAM permission boundaries on the CloudFormation service role
B) Restrict the CloudFormation execution role's IAM policy
C) Use SCP to restrict regions and IAM actions
D) Both B and C depending on scope

---

<!-- domain: 2-Resilient | difficulty: medium | services: SNS, SQS, Lambda -->
**Question 62**
A company needs to process uploaded documents in three different ways: generate a thumbnail, extract text, and run virus scanning. Each process is independent. If one process fails, the others should still complete. Which architecture is MOST resilient?

A) A single Lambda function that performs all three operations sequentially
B) SNS topic that fans out to three separate SQS queues, each with its own Lambda consumer
C) Step Functions with a parallel state
D) Three Lambda functions triggered directly by S3 events

---

<!-- domain: 3-High-Performing | difficulty: medium | services: FSx -->
**Question 63**
A company is migrating a Windows-based application that requires an SMB file share with Active Directory integration. High availability across multiple AZs is required. Which service is the BEST choice?

A) Amazon EFS
B) Amazon FSx for Windows File Server (Multi-AZ)
C) Amazon S3 with a file gateway
D) Amazon EBS with Multi-Attach

---

<!-- domain: 4-Cost-Optimized | difficulty: medium | services: Athena, S3 -->
**Question 64**
A company runs Athena queries on CSV files in S3. Queries scan terabytes of data and costs are high. How can Athena query costs be MOST reduced?

A) Use Athena federated queries
B) Convert CSV files to Parquet format and partition the data
C) Increase the number of Athena workgroups
D) Compress CSV files only

---

<!-- domain: 2-Resilient | difficulty: medium | services: Systems Manager, EC2 -->
**Question 65**
A company needs to patch 200 EC2 instances across multiple accounts during a defined maintenance window with compliance reporting. What is the MOST automated approach?

A) SSH into each instance and run updates manually
B) Use AWS Systems Manager Patch Manager with maintenance windows
C) Create a Lambda function to run shell commands
D) Use AWS Config rules to enforce patching
