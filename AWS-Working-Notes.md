# AWS course notes

## AWS Infrastructure
- Region: Geographic Location containing 2 or more availability zones
- Availability Zone: Think of it as a data center, but it could be several data center
- Edge Locations: CDN cache locations (LOTS of them; 215 today)

## Shared Responsibility Model
- You: Security IN THE CLOUD, Customer Data, Application usage, Configuration, Good architecture
- Amazon: Security OF THE CLOUD, software, hardware, global infrastructure
- Shared: Encryption is a shared responsibility

## Key Categories and Services
- Compute: EC2, Lambda, Elastic Beanstalk
- Storage: S3, EBS (elastic block store), EFS (elastic files service), FSx, Storage Gateway
- Databases: RDS, DynamoDB, Redshift (data warehousing)
- Networking: VPCs, Direct Connect, Route 53, API Gateway, AWS Global Accelerator

## AWS Well Architected Framework Pillars
- Operational Excellence
- Performance Efficiency
- Security
- Cost Optimization
- Reliability
- Sustainability

## Solution Architect Associate Exam Guide
- 100-1000 score, need 720 to pass, 65 questions, 130 minutes
- Mostly scenario-based questions, some multiple choice (1/4) and (2/5)
- Domains
  - Design resilient architecture
     - Multi-tier architecture
     - Highly available/fault tolerant
     - Decoupling mechanisms
     - Choose appropriate resilient storage
  - Design high-performing architectures
     - Identify elastic and scalable solutions for workload
     - high performing and scalable storage
     - Networking solutions
     - Database solutions
  - Design secure architectures
     - Secure access (IAM, SSO, etc)
     - Secure application tiers
     - Selecting appropriate data security options
  - Design cost-optimized architectures
      - Storage solutions
      - compute and database services
      - network architectures
- Service CATEGORIES on the exam
  - Containers
  - Application integration
  - AWS cost management
  - Analytics
  - Security Identity and Compliance
  - Management and Governance
  - Migration and transfer
  - Network and Content Delivery
  - Compute
  - Storage
  - Database

# Service Notes from Class

## CloudFormation
- A template-driven solution for creating AWS resources
- Preferred way for defining infrastructure so that it can be recreated if need be

## IAM

### Securing you account
- Root account (email + password) has FULL ADMINISTRATIVE ACCESS.  Should be set up with MFA.
- Create an admin group for administrators
- Create user accounts for your administrators
- Add your users to the admin group

### Controlling permissions
- Policy Documents (JSON): Version, Statement: {Effect, Action, Resource}
  - Effect: What to do (eg Allow)
    - Explicit DENY will ALWAYS override any allow in other policies
  - Action: What the USER with this policy can do (or not do)
  - Resource: What resource the user can do the action on
- Policy documents can be assigned to Groups, Users, and Roles
   - Don't add policies to users; add them to groups and add the user to the group
- IAM Policies are GLOBAL and are not region specific
- Prefer Amazon managed policies

### Building blocks
- Users: A person
- Group: A group of people like administrators, developers, etc
- Roles: Internal use within AWS to allow entities to operate

### Notes
- "Federation" is the fancy term for allowing single-signon via an identity provider within IAM
- "Permanent" in IAM means that access credentials and permissions require human intervention to update

## STS - Security Token Service
- Allows users to assume roles in AWS

# Service Usage Tips / How-To

## EC2
- When you create a new EC2 instance, the security group needs a custom TCP configuration for the port your spring app runs on.

## S3
- S3 resources need to be set to public, and if you replace a resource with a new version you need to reset the access to public
- You can set up a S3 bucket to behave as a web server, you just need to turn on a the web hosting setting in properties and define a bucket policy to allow objects to be fetched.

## Linux Shell
- `wget {url}`: Gets the resource at the url specified and puts it in the current directory
- `nohup {someCommand} &`: runs the specified command in the background so it keeps going when you close your ssh connection
- `ps -A`: returns a list of currently running processes
- `kill {processID}` kills a currently running process
- `chmod +x {some-sh-script}` allows for running a shell script