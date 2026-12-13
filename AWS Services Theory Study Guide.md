# AWS Services Theory Study Guide

Covers governance, security, networking, analytics and data services. Each service has the same four parts: **Definition**, **How it works**, **Use case**, **When to use (and when not to)**.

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
