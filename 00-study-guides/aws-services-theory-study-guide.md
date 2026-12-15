# AWS Services Theory Study Guide

Covers governance, security, compute, storage, networking, databases, messaging, analytics, operations and migration services. Each service has the same four parts: **Definition**, **How it works**, **Use case**, **When to use (and when not to)**.

## Part 1: Governance and Management

### 1. AWS Control Tower

**Definition:** A service that sets up and governs a secure, multi-account AWS environment (a "landing zone") using AWS best practices.

**How it works:** It builds on AWS Organizations, IAM Identity Center, CloudTrail and Config. It creates a management account, a Log Archive account and an Audit account, then applies **guardrails** (preventive via SCPs, detective via Config rules) to organizational units (OUs). **Account Factory** provisions new accounts that are automatically compliant. A dashboard shows non-compliant resources.

**Use case:** A company with 20 teams needs each team in its own account, with the same logging, region restrictions and security rules everywhere.

**When to use:** Setting up a new multi-account environment or standardizing an existing one. **Not for:** a single small account, where Organizations alone is enough.

### 2. AWS Config

**Definition:** A service that records the configuration of your AWS resources and checks it against rules over time.

**How it works:** A configuration recorder captures resource state and every change, stored as configuration items in S3. **Config rules** (managed or custom Lambda) evaluate resources as compliant or non-compliant. It can trigger **auto-remediation** through Systems Manager Automation, and **conformance packs** bundle rules. It does not block actions; it only detects and reports.

**Use case:** Check that all S3 buckets are encrypted and no security group allows 0.0.0.0/0 on port 22, and see what a resource looked like last month.

**When to use:** Compliance auditing, configuration history, change tracking. **Not for:** preventing actions (use SCPs or IAM) or recording API calls (use CloudTrail).

### 3. AWS CloudTrail

**Definition:** A service that records API calls and account activity across AWS: who did what, when and from where.

**How it works:** Management events (for example CreateUser) are recorded by default for 90 days in Event history. A **trail** delivers events to S3 and optionally CloudWatch Logs, and can cover all regions and the whole organization. Data events (S3 object access, Lambda invoke) and Insights events (unusual activity) are optional. Log file validation proves logs were not tampered with.

**Use case:** Find out who deleted an EC2 instance last night, or provide an audit trail for compliance.

**When to use:** Security investigation, auditing, governance. **Remember:** Config answers "what changed in the resource", CloudTrail answers "who made the API call".

### 4. AWS Resource Access Manager (RAM)

**Definition:** A service that lets you share AWS resources securely with other accounts, OUs or your whole organization without duplicating them.

**How it works:** The owner creates a **resource share**, picks the resources (subnets, Transit Gateway, Route 53 resolver rules, License Manager configs and others), and picks principals. Principals access the shared resource as if it were their own, while the owner keeps control.

**Use case:** A central networking account shares VPC subnets with workload accounts so many teams launch instances in one VPC.

**When to use:** Avoiding duplicate resources across accounts and reducing cost and admin work. **Not for:** sharing resources that RAM does not support (use resource policies or cross-account roles).

### 5. AWS Trusted Advisor

**Definition:** An advisory tool that inspects your account and recommends improvements in cost optimization, performance, security, fault tolerance, service limits and operational excellence.

**How it works:** It runs automated checks and shows green, yellow or red status. Basic and Developer support plans get a limited set of core checks; Business, Enterprise On-Ramp and Enterprise get the full set, plus API access and EventBridge integration.

**Use case:** Find idle EC2 instances, unattached EBS volumes, public S3 buckets, an MFA-less root account, or service quotas close to the limit.

**When to use:** A quick health check or cost review. **Not for:** deep, continuous compliance (use Config and Security Hub).

### 6. AWS Service Catalog

**Definition:** A service that lets administrators publish approved, pre-configured products (CloudFormation or Terraform templates) that users can launch themselves.

**How it works:** Admins create **products**, group them into a **portfolio**, apply constraints (launch role, parameters) and share the portfolio with users or accounts. End users launch products from a self-service console without needing broad permissions.

**Use case:** Developers can launch only an approved, tagged, encrypted RDS database or EC2 stack.

**When to use:** Governance with self-service and standardized deployments. **Not for:** teams who are free to build anything.

## Part 2: Security, Identity and Compliance

### 7. Amazon Cognito

**Definition:** A service for user sign-up, sign-in and access control for web and mobile apps.

**How it works:** **User pools** are a user directory that handles registration, login, MFA and social or SAML/OIDC federation, and issues JWT tokens. **Identity pools** exchange those tokens (or guest access) for temporary AWS credentials through IAM roles.

**Use case:** A mobile app where users log in with Google, and each user can access only their own folder in S3.

**When to use:** Customer-facing app authentication. **Not for:** workforce access to AWS accounts (use IAM Identity Center).

### 8. AWS Secrets Manager

**Definition:** A service that stores, retrieves and automatically rotates secrets such as database passwords and API keys.

**How it works:** Secrets are encrypted with KMS and fetched at runtime through the API or SDK, controlled by IAM. A Lambda-based **rotation** schedule changes credentials automatically (built in for RDS, Redshift and DocumentDB). Secrets can replicate across regions.

**Use case:** A Lambda function reads the database password at runtime, and the password rotates every 30 days with no code change.

**When to use:** Credentials that must rotate. **Alternative:** SSM Parameter Store is cheaper for plain config and simple secrets but has no built-in rotation.

### 9. Amazon GuardDuty

**Definition:** A managed threat detection service that continuously looks for malicious activity and unauthorized behavior.

**How it works:** It analyzes CloudTrail events, VPC Flow Logs, DNS logs and optionally S3, EKS, RDS, Lambda and runtime data using machine learning, anomaly detection and threat intelligence. Findings go to the console, EventBridge and Security Hub. No agents are needed for the core sources.

**Use case:** Detect an EC2 instance talking to a known crypto-mining server, or credentials used from an unusual country.

**When to use:** Always-on threat detection in every account. **Not for:** preventing attacks (it detects and alerts; pair with automation).

### 10. Amazon Inspector

**Definition:** An automated vulnerability management service that scans workloads for software vulnerabilities and unintended network exposure.

**How it works:** It continuously scans EC2 instances (through SSM Agent), container images in ECR and Lambda functions against CVE databases, and scores findings by risk. It rescans automatically when a new CVE is published or a resource changes.

**Use case:** Find that a production server runs a library with a critical CVE.

**When to use:** Patch and vulnerability management. **Remember:** Inspector scans workloads for vulnerabilities, GuardDuty detects active threats.

### 11. Amazon Macie

**Definition:** A data security service that uses machine learning and pattern matching to discover and protect sensitive data in Amazon S3.

**How it works:** It inventories your S3 buckets, evaluates their security posture (public, unencrypted, shared), and runs discovery jobs that detect PII, financial data and credentials using managed and custom identifiers. Findings go to EventBridge and Security Hub.

**Use case:** Find buckets holding credit card numbers or national IDs for a privacy audit.

**When to use:** S3 data classification and compliance (GDPR, HIPAA). **Not for:** data outside S3.

### 12. AWS Certificate Manager (ACM)

**Definition:** A service that provisions, manages and renews SSL/TLS certificates for AWS services.

**How it works:** You request a public certificate and validate domain ownership through DNS or email. Attach it to ELB, CloudFront, API Gateway and similar services. Public certificates are free and renew automatically. Private CAs are available through ACM Private CA.

**Use case:** HTTPS for an Application Load Balancer without buying or renewing certificates manually.

**When to use:** TLS on integrated AWS services. **Limit:** you cannot export public ACM certificates for use on an EC2 instance directly.

### 13. AWS Key Management Service (KMS)

**Definition:** A managed service for creating and controlling the cryptographic keys used to encrypt your data.

**How it works:** KMS keys never leave KMS unencrypted. Services call KMS to encrypt or decrypt, usually through **envelope encryption**: a data key encrypts the data, and the KMS key encrypts the data key. Access is controlled by key policies and IAM, and every use is logged in CloudTrail. Types are AWS managed, customer managed and AWS owned keys; keys can rotate automatically.

**Use case:** Encrypt S3, EBS and RDS with a key you control and can audit.

**When to use:** Encryption at rest with audit and control. **Not for:** requirements that demand a dedicated single-tenant HSM (use CloudHSM).

### 14. AWS Directory Service

**Definition:** A family of managed Microsoft Active Directory and directory options in AWS.

**How it works:** **AWS Managed Microsoft AD** is a real AD that can trust your on-premises AD. **AD Connector** is a proxy that forwards requests to your on-premises AD. **Simple AD** is a lightweight, Samba-based directory. Domain-join EC2 and use it with WorkSpaces, RDS for SQL Server and FSx.

**Use case:** Windows servers in AWS authenticate against the same corporate AD users as on-premises.

**When to use:** AD-aware workloads. **Choose:** Managed AD for full features, AD Connector to reuse on-premises AD only, Simple AD for small basic needs.

## Part 3: Identity and Multi-Account Governance

### 15. AWS Organizations

**Definition:** A service for centrally managing and governing multiple AWS accounts.

**How it works:** Accounts are grouped into organizational units (OUs), and service control policies (SCPs) set permission guardrails. Consolidated billing combines account charges. **AWS Organization Account Management** supports account creation and invitations, and AWS RAM and CloudTrail can work across the organization.

**Use case:** Separate production, development and security accounts while centrally restricting unapproved regions.

**When to use:** Multi-account environments, centralized billing and policy enforcement. **Not for:** controlling permissions inside one account (use IAM).

### 16. AWS Identity and Access Management (IAM)

**Definition:** The AWS service for controlling identity and authorization for AWS APIs and resources.

**How it works:** Users, groups, roles and policies define who can perform actions. Roles provide temporary credentials and are the preferred option for applications and cross-account access. Policies, permission boundaries, session policies and SCPs determine effective permissions. IAM does not authenticate customer users or replace workforce sign-on.

**Use case:** Give an EC2 role read access to a specific S3 bucket without embedding access keys.

**When to use:** AWS account access, workload permissions and cross-account roles. **Not for:** customer-facing authentication (use Cognito) or workforce federation (use IAM Identity Center).

### 17. AWS IAM Identity Center

**Definition:** A managed service for workforce single sign-on and centralized access to AWS accounts and business applications.

**How it works:** It can use an AWS-managed directory or connect to external identity providers through SAML 2.0. Permission sets map users or groups to IAM roles in each account. Users sign in once and select an assigned account and role.

**Use case:** Allow a finance team to sign in through Okta and receive read-only access to designated accounts.

**When to use:** Workforce access across many accounts and applications. **Not for:** authenticating customers (use Cognito).

### 18. AWS WAF

**Definition:** A web application firewall that filters HTTP and HTTPS requests sent to supported AWS resources.

**How it works:** Managed and custom rules inspect requests by IP, geography, headers, query strings, URI and body. Rules can allow, block or count matching requests. AWS WAF integrates with CloudFront, Application Load Balancer, API Gateway and AWS AppSync.

**Use case:** Block SQL injection patterns, known bot traffic and requests from prohibited countries.

**When to use:** Layer-7 protection for internet-facing applications. **Not for:** protection against network-layer DDoS or for non-HTTP traffic by itself.

### 19. AWS Shield

**Definition:** A managed DDoS protection service for AWS resources.

**How it works:** Shield Standard provides automatic basic protection at no additional cost. Shield Advanced adds DDoS protection for specific AWS resources, advanced detection and mitigation, cost protection and access to the DDoS Response Team.

**Use case:** Protect a public CloudFront distribution and Application Load Balancer from large-scale DDoS attacks.

**When to use:** Internet-facing AWS workloads. **Remember:** Shield reduces DDoS risk; it does not replace WAF or normal application security.

### 20. AWS Security Hub

**Definition:** A service that aggregates security findings and evaluates AWS accounts against security standards.

**How it works:** Security Hub imports findings from GuardDuty, Inspector, Macie, Firewall Manager and AWS Partner tools. It provides a unified view and runs controls based on standards such as AWS Foundational Security Best Practices and CIS. EventBridge can trigger remediation.

**Use case:** Give a security team one dashboard showing failed security controls across accounts.

**When to use:** Centralized security posture and finding aggregation. **Not for:** active threat prevention (use GuardDuty, WAF and other controls).

## Part 4: Compute

### 21. Amazon EC2

**Definition:** A service that provides resizable virtual servers in AWS.

**How it works:** EC2 uses Amazon Machine Images (AMIs), instance types, virtual private clouds, Elastic IPs and storage such as EBS or instance store. Instances can be On-Demand, Reserved, Spot or Savings Plans, with autoscaling and placement groups for elasticity and availability.

**Use case:** Run an application that needs custom operating systems, kernel settings or persistent background processes.

**When to use:** Full control of compute. **Not for:** event-driven small functions or container orchestration when you do not want to manage servers.

### 22. AWS Lambda

**Definition:** A serverless compute service that runs code in response to events.

**How it works:** Deploy code in a function, choose a runtime and memory setting, and configure an event source and execution role. Lambda scales concurrent executions automatically. Pay for execution time and memory and use environment variables or Secrets Manager for configuration.

**Use case:** Resize an image after it is uploaded to S3 or process messages from an SQS queue.

**When to use:** Short, event-driven compute. **Not for:** long-running processes, steady high-performance workloads or applications requiring a custom OS.

### 23. Amazon ECS

**Definition:** A managed container orchestration service for Docker containers.

**How it works:** Define task definitions and run tasks or services on EC2 instances or AWS Fargate. An ECS service maintains desired task count and can integrate with load balancers, Service Discovery and Auto Scaling.

**Use case:** Run a web API across several containers without managing Kubernetes.

**When to use:** AWS-native container workloads. **Alternative:** EKS for Kubernetes-compatible APIs and ecosystems.

### 24. Amazon EKS

**Definition:** A managed Kubernetes service.

**How it works:** AWS manages the Kubernetes control plane while nodes run on EC2 or AWS Fargate. Kubernetes resources define deployments, services and autoscaling. It supports standard Kubernetes tools and add-ons.

**Use case:** Migrate an existing Kubernetes platform or run workloads that require Kubernetes APIs.

**When to use:** Kubernetes portability and ecosystem. **Not for:** teams that do not need Kubernetes; ECS is simpler.

### 25. AWS Fargate

**Definition:** A serverless compute engine for containers.

**How it works:** Fargate launches ECS tasks or EKS pods without managing EC2 instances. You specify CPU and memory; AWS provisions and patches the underlying infrastructure.

**Use case:** Run container services without maintaining a cluster of worker nodes.

**When to use:** Simplified container operations. **Not for:** requirements for host-level customization or a lower-cost large fixed compute fleet.

### 26. AWS Batch

**Definition:** A service that runs batch computing jobs on dynamically provisioned compute.

**How it works:** Jobs are submitted to queues and run on managed compute environments using EC2 or Fargate. AWS Batch handles scheduling, scaling and job dependencies.

**Use case:** Run thousands of parallel genomic or image-processing jobs.

**When to use:** Batch queues and scheduled compute workloads. **Not for:** user-facing request latency or long-running general web services.

### 27. Amazon Lightsail

**Definition:** A simplified VPS and application-hosting service with predictable bundles.

**How it works:** It combines compute, memory, storage and networking into simple plans and provides common application templates.

**Use case:** Host a small website or WordPress blog.

**When to use:** Simple projects or beginners. **Not for:** enterprise architectures needing broad AWS service integration and fine-grained control.

## Part 5: Storage

### 28. Amazon S3

**Definition:** A highly durable object storage service for data, backups and static content.

**How it works:** Objects are stored in buckets in a region, with keys for names. Features include versioning, lifecycle rules, replication, encryption, access points, Object Lock and storage classes. IAM, bucket policies and access control list rules control access.

**Use case:** Store application uploads, logs, backups and static website assets.

**When to use:** Object storage and data lakes. **Not for:** low-latency block storage or as a local file system.

### 29. Amazon Elastic Block Store (EBS)

**Definition:** Persistent block storage volumes for EC2 instances.

**How it works:** Volumes attach to instances in the same AZ and have types optimized for throughput or IOPS. Snapshots are stored in S3 and can restore or copy volumes across AZs. Encryption and lifecycle policies are supported.

**Use case:** Database storage or boot volumes for EC2.

**When to use:** Persistent high-performance storage for one EC2 instance. **Not for:** shared file access across many instances (use EFS or FSx).

### 30. Amazon EFS

**Definition:** A managed elastic NFS file system for Linux workloads.

**How it works:** Mount targets provide network file access across AZs and instances. Storage grows and shrinks automatically, and EFS supports lifecycle tiers and access points.

**Use case:** Share a common file directory across multiple EC2 instances or containers.

**When to use:** Linux shared file storage. **Not for:** Windows-native SMB storage (use FSx for Windows File Server).

### 31. Amazon FSx

**Definition:** Managed third-party file systems for Windows, Lustre and other workloads.

**How it works:** FSx provides fully managed native file-system implementations. Options include FSx for Windows File Server, FSx for Lustre, FSx for NetApp ONTAP and FSx for OpenZFS.

**Use case:** Windows SMB shares or a Lustre file system for HPC data in S3.

**When to use:** Native protocol or specialized file-system requirements. **Not for:** generic object storage (use S3).

### 32. AWS Storage Gateway

**Definition:** A hybrid storage service that connects on-premises applications to AWS storage.

**How it works:** Gateway modes present S3-backed file shares, volume storage or a tape library interface to on-premises systems. Data can be cached locally and asynchronously stored or backed up in AWS.

**Use case:** Replace an on-premises tape library or extend file storage to S3.

**When to use:** Hybrid cloud storage and backup. **Not for:** cloud-native object access with no on-premises integration requirement.

### 33. AWS Backup

**Definition:** A central service for automated backup and restoration across AWS resources.

**How it works:** Backup plans define schedules and retention policies. Backup vaults store encrypted recovery points, and backup policies can be managed across accounts and regions.

**Use case:** Back up EC2, EBS, RDS, DynamoDB and EFS consistently.

**When to use:** Centralized backup governance and cross-service recovery. **Not for:** continuous database replication (use RDS replicas or DMS).

## Part 6: Networking and Content Delivery

### 34. Amazon VPC

**Definition:** A logically isolated virtual network in AWS.

**How it works:** VPCs contain subnets, route tables, internet or NAT gateways, security groups and network ACLs. Connectivity options include VPC peering, Transit Gateway, Direct Connect and VPN.

**Use case:** Place public web servers and private databases in separate subnets.

**When to use:** Every AWS network design. **Remember:** security groups are stateful instance or interface rules; network ACLs are stateless subnet rules.

### 35. Elastic Load Balancing (ELB)

**Definition:** A managed service that distributes traffic across targets.

**How it works:** Application Load Balancer handles HTTP/HTTPS; Network Load Balancer handles TCP/UDP with low latency; Gateway Load Balancer distributes traffic through virtual appliances. Load balancers perform health checks and remove unhealthy targets.

**Use case:** Put several EC2 instances behind an ALB and route `/api/*` to a separate target group.

**When to use:** Scaling and high availability. **Choose:** ALB for HTTP routing, NLB for TCP performance or static IPs, GLB for security appliances.

### 36. Amazon Route 53

**Definition:** A managed DNS service with public and private hosted zones and health checks.

**How it works:** Route 53 answers DNS queries and supports routing policies such as simple, weighted, latency, geolocation and failover. Health checks can trigger failover records.

**Use case:** Send 10 percent of traffic to a new application version and route users to the lowest-latency region.

**When to use:** Domain DNS, global routing and DNS-based failover. **Not for:** application-layer load balancing (use ELB).

### 37. Amazon CloudFront

**Definition:** A global content delivery network that caches and accelerates content near users.

**How it works:** Edge locations serve cached content and forward cache misses to origins such as S3, ALB or custom HTTP servers. Signed URLs/cookies, Origin Access Control and Lambda@Edge or CloudFront Functions provide security and processing.

**Use case:** Deliver a video catalog quickly and protect private S3 content.

**When to use:** Static or dynamic delivery, low latency and DDoS protection at the edge. **Not for:** data processing or storage as its primary function.

### 38. AWS Global Accelerator

**Definition:** A service that routes traffic to optimal AWS endpoints using the AWS global network.

**How it works:** It provides two static anycast IP addresses and continuously routes traffic to healthy endpoints in configured regions. It supports TCP and UDP and can reduce unplanned failover time.

**Use case:** Provide stable global endpoints for a TCP gaming application across regions.

**When to use:** Fast regional failover and static anycast addresses. **Alternative:** CloudFront for cacheable HTTP content and Route 53 for DNS routing.

### 39. AWS Transit Gateway

**Definition:** A regional hub for connecting VPCs and on-premises networks.

**How it works:** VPCs, VPNs and Direct Connect gateways attach to a transit gateway. Route tables control which attachments can communicate, and peering can connect gateways across regions.

**Use case:** Centralize connectivity for hundreds of VPCs.

**When to use:** Large-scale network hub-and-spoke topology. **Not for:** a few VPCs with simple direct connectivity (peering may be simpler).

### 40. AWS Direct Connect

**Definition:** A dedicated network connection from an on-premises location to AWS.

**How it works:** A private connection carries traffic to an AWS Direct Connect location and is associated with a virtual interface. It can connect to a VPC or public AWS services and is often paired with VPN for encryption or failover.

**Use case:** Send high-volume data to AWS with predictable network latency.

**When to use:** Dedicated bandwidth or predictable private connectivity. **Not for:** a quick internet connection with no physical connectivity order.

## Part 7: Databases and Caching

### 41. Amazon RDS

**Definition:** A managed relational database service for engines such as MySQL, PostgreSQL, MariaDB, Oracle and SQL Server.

**How it works:** AWS manages provisioning, backups, patching and operating-system work. RDS supports Multi-AZ deployments for availability and read replicas for read scaling.

**Use case:** Run a MySQL application database without managing database servers.

**When to use:** Standard relational engines and managed operations. **Remember:** Multi-AZ is for high availability; read replicas are mainly for read scaling.

### 42. Amazon Aurora

**Definition:** A MySQL- and PostgreSQL-compatible managed relational database with cloud-native storage.

**How it works:** The database separates compute from shared storage that replicates across AZs. Reader endpoints distribute read traffic, and features include serverless capacity, backtrack, global databases and cross-region replicas.

**Use case:** A MySQL application needs fast failover, many read replicas and storage that scales automatically.

**When to use:** High-performance relational applications. **Not for:** applications that need DynamoDB scale or a NoSQL data model.

### 43. Amazon DynamoDB

**Definition:** A fully managed, serverless NoSQL key-value and document database.

**How it works:** Tables use partition keys and optional sort keys. DynamoDB provides automatic scaling or on-demand capacity, global tables, streams, point-in-time recovery and single-digit millisecond performance.

**Use case:** Store millions of single-row sessions or high-volume event records using item keys.

**When to use:** Predictable low latency at large scale with a key-based access pattern. **Not for:** complex joins or ad hoc SQL reporting.

### 44. Amazon ElastiCache

**Definition:** A managed in-memory cache service for Redis OSS or Memcached.

**How it works:** Applications cache read-heavy data or session state and reduce database load. Redis supports replication, data durability, clustering and advanced data structures; Memcached is a simple distributed cache.

**Use case:** Cache product pages or database query results for fast reads.

**When to use:** In-memory caching or low-latency session storage. **Not for:** the system of record for durable application data.

### 45. Amazon DocumentDB

**Definition:** A managed MongoDB-compatible document database service.

**How it works:** It stores JSON-like documents and supports MongoDB-compatible APIs, replication and automated backups.

**Use case:** Move a document-oriented MongoDB workload to AWS.

**When to use:** MongoDB-compatible document applications. **Not for:** workloads requiring MongoDB features not supported by the service.

### 46. Amazon Neptune

**Definition:** A managed graph database service.

**How it works:** Neptune stores graph relationships and supports property graph and RDF graph models through Gremlin, openCypher or SPARQL queries.

**Use case:** Fraud detection based on relationships between accounts and devices.

**When to use:** Social graphs, recommendations or relationship-heavy queries. **Not for:** ordinary tabular or key-value workloads.

### 47. Amazon Redshift

**Definition:** A managed cloud data warehouse for analytical SQL workloads.

**How it works:** It stores column-oriented data in clusters or the serverless edition and can query local data, S3 through Spectrum or federated sources. Redshift supports concurrency scaling and compression.

**Use case:** Analyze petabytes of sales history using SQL dashboards.

**When to use:** Structured large-scale analytics and BI. **Not for:** transactional OLTP workloads.

## Part 8: Messaging and Integration

### 48. Amazon SQS

**Definition:** A fully managed queue service for reliable asynchronous messaging.

**How it works:** Producers send messages and consumers poll the queue. Standard queues offer at-least-once, best-effort ordering; FIFO queues provide ordering and exactly-once processing. Dead-letter queues isolate failed messages.

**Use case:** Buffer image-processing jobs between an API and workers.

**When to use:** Loose coupling and workload buffering. **Not for:** publishing one event to many independent subscribers (use SNS).

### 49. Amazon SNS

**Definition:** A managed publish-subscribe notification service.

**How it works:** A publisher sends a message to a topic and SNS delivers it to subscribed endpoints such as SQS, Lambda, HTTPS, email or SMS.

**Use case:** Publish one order event to inventory, billing and notification services.

**When to use:** Fan-out notifications and pub/sub. **Not for:** storing jobs for delayed or retrying worker polling (use SQS).

### 50. Amazon EventBridge

**Definition:** A serverless event bus for routing events between AWS services and SaaS applications.

**How it works:** Event rules match event patterns and route events to targets. It can process AWS service events, custom events and partner events, with retries and archive/replay.

**Use case:** Run Lambda when an EC2 instance changes state or an application publishes a new order event.

**When to use:** Event-driven architectures and SaaS integration. **Difference:** SNS is mostly pub/sub messaging; EventBridge provides rich event routing and filtering.

### 51. AWS Step Functions

**Definition:** A serverless workflow service that coordinates distributed applications and AWS APIs.

**How it works:** Workflows are defined as state machines with sequences, choices, parallel branches, retries and error handling. Standard workflows suit long-running durable workflows; Express workflows suit high-volume short workflows.

**Use case:** Coordinate payment, inventory and shipping tasks in a visible, retryable workflow.

**When to use:** Multi-step orchestration. **Not for:** a simple queue fan-out or a single simple Lambda invocation.

### 52. Amazon API Gateway

**Definition:** A managed service for creating, publishing and securing API endpoints.

**How it works:** REST, HTTP and WebSocket APIs connect clients to Lambda, AWS services or HTTP backends. It provides authorization, throttling, caching, API keys and usage plans.

**Use case:** Expose a Lambda-backed REST API to a web or mobile application.

**When to use:** Managed API ingress and control. **Not for:** internal application queues or batch communication.

### 53. AWS AppSync

**Definition:** A managed GraphQL API service.

**How it works:** AppSync provides resolvers that connect GraphQL operations to DynamoDB, Lambda, HTTP or OpenSearch. It includes authorization, real-time subscriptions and local data caching through Amplify.

**Use case:** Build a real-time collaborative mobile application with a GraphQL interface.

**When to use:** GraphQL apps and subscriptions. **Not for:** ordinary REST APIs where API Gateway is simpler.

## Part 9: Analytics and Data

### 54. Amazon Athena

**Definition:** A serverless SQL query service for data in Amazon S3.

**How it works:** You register table metadata in AWS Glue, then run standard SQL. Data is read directly from S3, with partitions and columnar formats such as Parquet improving speed and cost.

**Use case:** Query monthly log files in S3 without running a database server.

**When to use:** Ad hoc SQL against S3. **Not for:** low-latency transactional workloads.

### 55. AWS Glue

**Definition:** A managed service for data integration, cataloging and ETL.

**How it works:** Crawlers discover schemas and populate the Glue Data Catalog. Glue jobs transform data using Spark or Python, and Glue supports orchestration and streaming.

**Use case:** Clean CSV files in S3 and publish Parquet tables for Athena.

**When to use:** ETL and schema cataloging across data sources. **Not for:** running arbitrary long-lived data platforms.

### 56. AWS Lake Formation

**Definition:** A service for building, securing and governing a data lake.

**How it works:** It manages S3 data locations, table and column permissions, and blueprints for ingestion. Permissions can be enforced across analytics engines that integrate with Lake Formation.

**Use case:** Give analysts access to selected rows and columns in a shared S3 data lake.

**When to use:** Fine-grained centralized data-lake governance. **Not for:** replacing Athena or Redshift compute engines.

### 57. Amazon Kinesis

**Definition:** A family of services for real-time streaming data.

**How it works:** **Kinesis Data Streams** delivers records for custom consumers, **Data Firehose** loads streams into destinations such as S3 and OpenSearch, and **Data Analytics** processes streaming SQL or managed Apache Flink.

**Use case:** Ingest clickstream events and load them to S3 while another consumer calculates metrics.

**When to use:** Real-time ingestion and processing. **Alternative:** Managed Kafka with Amazon MSK.

### 58. Amazon OpenSearch Service

**Definition:** A managed search and analytics service based on OpenSearch.

**How it works:** It indexes documents, supports full-text search and aggregations, and visualizes data in OpenSearch Dashboards. It can ingest from Kinesis or Lambda.

**Use case:** Add application log search or product catalog search.

**When to use:** Search, log analytics and near-real-time indexing. **Not for:** transactional relational data.

### 59. Amazon EMR

**Definition:** A managed cluster platform for big-data frameworks such as Apache Spark and Hadoop.

**How it works:** EMR provisions clusters and manages framework operations. Workloads can use EC2, serverless EMR or managed nodes, and data is often stored in S3.

**Use case:** Run large Spark transformations across petabytes of data.

**When to use:** Framework-level big-data processing. **Alternative:** Glue for managed serverless Spark ETL.

### 60. Amazon QuickSight

**Definition:** A serverless business-intelligence and dashboard service.

**How it works:** QuickSight connects to AWS and third-party data sources, creates datasets and analyses, and publishes dashboards with row-level security.

**Use case:** Give managers encrypted, access-controlled sales dashboards.

**When to use:** BI visualization and reporting. **Not for:** data storage or ETL.

## Part 10: Operations, Automation and Migration

### 61. Amazon CloudWatch

**Definition:** A monitoring, logging and observability service for AWS resources and applications.

**How it works:** Metrics, dashboards, alarms and Logs help collect and analyze operational data. CloudWatch Events is integrated into EventBridge. Alarms can trigger Auto Scaling or automated actions.

**Use case:** Alert when EC2 CPU remains above 80 percent or application errors exceed a threshold.

**When to use:** Metrics, logs, dashboards and alerts. **Not for:** recording account-level API audit history (use CloudTrail).

### 62. AWS Auto Scaling

**Definition:** A service that adjusts compute capacity to maintain application availability and performance.

**How it works:** Scaling policies add or remove EC2 instances, ECS tasks or other resources based on metrics and schedule or predictive demand. EC2 Auto Scaling groups replace unhealthy instances and distribute capacity across AZs.

**Use case:** Scale a web tier between 2 and 20 instances based on CPU or request count.

**When to use:** Variable workloads and resiliency. **Not for:** database throughput management that requires engine-specific scaling.

### 63. AWS CloudFormation

**Definition:** An infrastructure-as-code service that provisions AWS resources from templates.

**How it works:** A template declares resources and dependencies, and CloudFormation creates them in a stack. Change sets preview updates, and StackSets deploy stacks across accounts and regions.

**Use case:** Recreate a complete environment consistently in multiple accounts.

**When to use:** Repeatable AWS infrastructure management. **Not for:** ad hoc application configuration that should be managed by an application deployment system.

### 64. AWS Systems Manager

**Definition:** A suite of operations tools for managing AWS and on-premises infrastructure.

**How it works:** Features include Fleet Manager, Session Manager, Run Command, Patch Manager, State Manager, Parameter Store and Automation. SSM Agent enables secure remote operations without open inbound SSH ports.

**Use case:** Patch EC2 instances and run operational commands across a fleet.

**When to use:** Fleet operations and secure instance management. **Remember:** Parameter Store is not a full Secrets Manager replacement when automatic rotation is required.

### 65. AWS Elastic Beanstalk

**Definition:** A platform-as-a-service for deploying and scaling common web applications.

**How it works:** Upload application code and Beanstalk provisions EC2, load balancing, Auto Scaling and health monitoring using selected platform stacks.

**Use case:** Deploy a Java or Node.js application without manually configuring every infrastructure component.

**When to use:** Simple managed application hosting. **Not for:** teams needing full control of every AWS resource or custom containers.

### 66. AWS Migration Hub

**Definition:** A central dashboard for tracking migration and discovery progress.

**How it works:** Migration tools send discovery and migration status to Migration Hub. It provides application groups and a single view across regions.

**Use case:** Track database and server migration tasks during a data-center exit.

**When to use:** Coordinating migrations. **Not for:** moving the data itself (use DMS, SMS or DRS).

### 67. AWS Database Migration Service (DMS)

**Definition:** A managed service for moving databases between supported sources and targets.

**How it works:** A replication instance reads source changes and writes to the target. DMS supports homogeneous and heterogeneous migrations, with Schema Conversion Tool used for engine differences.

**Use case:** Move an Oracle database to PostgreSQL with minimal downtime.

**When to use:** Database migrations or continuous replication. **Not for:** migrating EC2 server disks or file data.

### 68. AWS Application Migration Service (MGN)

**Definition:** A lift-and-shift service for migrating physical, virtual or cloud servers to AWS.

**How it works:** An agent replicates source servers into a staging area. AWS provisions a test or cutover environment and changes settings during launch.

**Use case:** Migrate 500 VMware servers to EC2 while keeping application modifications minimal.

**When to use:** Large-scale lift-and-shift migration. **Not for:** database-only migration (use DMS).

### 69. AWS Elastic Disaster Recovery (DRS)

**Definition:** A managed disaster-recovery service that continuously replicates servers into AWS.

**How it works:** Agents replicate source machine blocks to a staging area. During recovery, AWS launches recovery instances in the target environment, and recovery points can be tested without affecting production.

**Use case:** Keep recovery copies of on-premises servers for a 15-minute recovery objective.

**When to use:** Drillable disaster recovery and fast server recovery. **Not for:** routine application backups only (use AWS Backup).
