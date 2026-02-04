# AWS Architecture Implementation Order

This document outlines the step-by-step implementation order based on resource dependencies. Each resource must be created before any resource that depends on it.

## Phase 1: Foundation & Networking (No Dependencies)

### Step 1: Create VPC
- **Resource**: Virtual Private Cloud (VPC)
- **Dependencies**: None
- **Details**: 
  - Create VPC with CIDR block (e.g., 10.0.0.0/16)
  - Enable DNS hostnames and DNS resolution

### Step 2: Create S3 Buckets
- **Resources**: 
  - S3 Bucket for Static Content (`/assets/*`)
  - S3 Bucket for Build Artifacts (CI/CD storage)
- **Dependencies**: None
- **Details**:
  - Enable versioning on artifacts bucket
  - Configure bucket policies
  - Set up CORS for static content bucket

### Step 3: Create IAM Roles
- **Resources**:
  - EC2 Instance Role
  - CodePipeline Role
  - CodeBuild Role
  - CodeDeploy Role
- **Dependencies**: None (but policies reference S3 buckets)
- **Details**:
  - EC2 Role: Permissions for S3 Static (read), Secrets Manager (read), RDS (connect)
  - CodeBuild Role: Permissions for S3 Artifacts (read/write)
  - CodeDeploy Role: Permissions for S3 Artifacts (read), EC2 (deploy)
  - CodePipeline Role: Permissions to invoke CodeBuild, CodeDeploy, access CodeCommit

### Step 4: Create CodeCommit Repository
- **Resource**: CodeCommit Source Repository
- **Dependencies**: None
- **Details**:
  - Initialize repository
  - Push initial code

## Phase 2: Network Infrastructure (Depends on VPC)

### Step 5: Create Internet Gateway
- **Resource**: Internet Gateway (IGW)
- **Dependencies**: VPC (Step 1)
- **Details**:
  - Attach IGW to VPC
  - Update route tables for public subnets

### Step 6: Create Public Subnets
- **Resource**: Public Subnets (at least 2 for high availability)
- **Dependencies**: VPC (Step 1)
- **Details**:
  - Create subnets in different Availability Zones
  - Configure route tables to route 0.0.0.0/0 → Internet Gateway

### Step 7: Create Private Subnets
- **Resource**: Private Subnets (at least 2 for high availability)
- **Dependencies**: VPC (Step 1)
- **Details**:
  - Create subnets in different Availability Zones
  - Configure route tables (no direct internet access)

### Step 8: Create Elastic IP for NAT Gateway
- **Resource**: Elastic IP Address
- **Dependencies**: None (but needed for NAT Gateway)
- **Details**:
  - Allocate Elastic IP in the region

### Step 9: Create NAT Gateway
- **Resource**: NAT Gateway
- **Dependencies**: 
  - VPC (Step 1)
  - Public Subnet (Step 6)
  - Elastic IP (Step 8)
- **Details**:
  - Place NAT Gateway in public subnet
  - Update private subnet route tables: 0.0.0.0/0 → NAT Gateway

## Phase 3: Security & Certificates (Depends on Network)

### Step 10: Create Security Groups
- **Resources**: Security Groups
  - ALB Security Group
  - EC2 Security Group
  - RDS Security Group
- **Dependencies**: VPC (Step 1)
- **Details**:
  - ALB SG: Allow HTTPS (443) from CloudFront/WAF
  - EC2 SG: Allow traffic from ALB Security Group on port 443
  - RDS SG: Allow PostgreSQL (5432) from EC2 Security Group

### Step 11: Request ACM Certificate
- **Resource**: ACM SSL Certificate
- **Dependencies**: Domain name (can be done early)
- **Details**:
  - Request certificate in us-east-1 (required for CloudFront)
  - Validate domain ownership (DNS or email)
  - Wait for certificate validation

## Phase 4: Database & Secrets (Depends on Network & Security)

### Step 12: Create RDS PostgreSQL Database
- **Resource**: RDS PostgreSQL Instance
- **Dependencies**: 
  - VPC (Step 1)
  - Private Subnets (Step 7)
  - RDS Security Group (Step 10)
- **Details**:
  - Create DB subnet group with private subnets
  - Configure database credentials
  - Enable automated backups
  - Set up Multi-AZ for production (optional but recommended)

### Step 13: Store Database Credentials in Secrets Manager
- **Resource**: AWS Secrets Manager Secret
- **Dependencies**: 
  - RDS Database (Step 12) - to get connection details
- **Details**:
  - Create secret with DB credentials (host, port, username, password, dbname)
  - Grant EC2 Instance Role permission to read secret

## Phase 5: Compute Resources (Depends on Network, Security, IAM)

### Step 14: Create EC2 Launch Template
- **Resource**: EC2 Launch Template
- **Dependencies**: 
  - EC2 Instance Role (Step 3)
  - EC2 Security Group (Step 10)
  - Private Subnets (Step 7)
- **Details**:
  - Configure AMI (Amazon Linux 2 or custom)
  - Attach EC2 Instance Role
  - Configure user data for application setup
  - Set security group

### Step 15: Create Auto Scaling Group
- **Resource**: Auto Scaling Group
- **Dependencies**: 
  - Launch Template (Step 14)
  - Private Subnets (Step 7)
  - NAT Gateway (Step 9) - for outbound internet access
- **Details**:
  - Configure min/max/desired capacity (e.g., 3 instances)
  - Set up health checks
  - Configure scaling policies

### Step 16: Create Application Load Balancer (ALB)
- **Resource**: Application Load Balancer
- **Dependencies**: 
  - VPC (Step 1)
  - Public Subnets (Step 6)
  - ALB Security Group (Step 10)
  - ACM Certificate (Step 11) - for HTTPS listener
- **Details**:
  - Create ALB in public subnets
  - Configure HTTPS listener (443) with ACM certificate
  - Set up target group pointing to Auto Scaling Group
  - Configure health checks

## Phase 6: CDN & WAF (Depends on ALB & S3)

### Step 17: Create AWS WAF
- **Resource**: AWS Web Application Firewall
- **Dependencies**: 
  - ALB (Step 16) or CloudFront (Step 18)
- **Details**:
  - Create WAF Web ACL
  - Configure rules (OWASP Top 10, rate limiting, etc.)
  - Associate with ALB or CloudFront

### Step 18: Create CloudFront Distribution
- **Resource**: CloudFront CDN
- **Dependencies**: 
  - ACM Certificate (Step 11) - must be in us-east-1
  - S3 Static Bucket (Step 2) - for `/assets/*` origin
  - ALB (Step 16) - for `/api/*` origin
- **Details**:
  - Create distribution with two origins:
    - S3 bucket for static content
    - ALB for API requests
  - Configure behaviors:
    - `/assets/*` → S3 origin
    - `/api/*` → ALB origin
  - Attach WAF (Step 17)
  - Use ACM certificate for HTTPS

### Step 19: Configure Route 53
- **Resource**: Route 53 Hosted Zone & DNS Records
- **Dependencies**: 
  - CloudFront Distribution (Step 18)
  - Domain name
- **Details**:
  - Create hosted zone (or use existing)
  - Create A record (Alias) pointing to CloudFront distribution
  - Update nameservers if new hosted zone

## Phase 7: CI/CD Pipeline (Depends on IAM, S3, CodeCommit, EC2)

### Step 20: Create CodeBuild Project
- **Resource**: CodeBuild Project
- **Dependencies**: 
  - CodeBuild Role (Step 3)
  - S3 Artifacts Bucket (Step 2)
  - CodeCommit Repository (Step 4)
- **Details**:
  - Configure buildspec.yml
  - Set source to CodeCommit
  - Configure artifacts output to S3
  - Attach CodeBuild Role

### Step 21: Create CodeDeploy Application & Deployment Group
- **Resource**: CodeDeploy Application
- **Dependencies**: 
  - CodeDeploy Role (Step 3)
  - Auto Scaling Group (Step 15) or EC2 instances
  - S3 Artifacts Bucket (Step 2)
- **Details**:
  - Create CodeDeploy application
  - Create deployment group targeting Auto Scaling Group
  - Configure appspec.yml
  - Attach CodeDeploy Role

### Step 22: Create CodePipeline
- **Resource**: CodePipeline
- **Dependencies**: 
  - CodePipeline Role (Step 3)
  - CodeCommit Repository (Step 4)
  - CodeBuild Project (Step 20)
  - CodeDeploy Application (Step 21)
- **Details**:
  - Configure pipeline stages:
    1. Source: CodeCommit
    2. Build: CodeBuild
    3. Deploy: CodeDeploy
  - Attach CodePipeline Role

## Phase 8: Monitoring & Logging (Can be done in parallel, but depends on resources)

### Step 23: Configure CloudWatch
- **Resource**: CloudWatch Log Groups & Metrics
- **Dependencies**: 
  - EC2 Instances (Step 15)
  - ALB (Step 16)
  - CodePipeline (Step 22)
- **Details**:
  - Create log groups for application logs
  - Configure CloudWatch agent on EC2 instances
  - Enable ALB access logs
  - Set up CloudWatch alarms
  - Configure CodePipeline notifications

## Summary: Dependency Graph

```
VPC → IGW, Subnets, NAT Gateway, Security Groups
S3 Buckets → (No dependencies)
IAM Roles → (No dependencies, but needed by services)
CodeCommit → (No dependencies)

VPC + Public Subnets + IGW → ALB
VPC + Private Subnets + NAT → EC2 Instances
VPC + Private Subnets + Security Groups → RDS
RDS → Secrets Manager

ALB + ACM + S3 Static → CloudFront
CloudFront → Route 53

EC2 Instances + EC2 Role → Auto Scaling Group
ALB → Target Group → Auto Scaling Group

CodeCommit + CodeBuild Role + S3 Artifacts → CodeBuild
EC2 Instances + CodeDeploy Role + S3 Artifacts → CodeDeploy
CodeCommit + CodeBuild + CodeDeploy + Pipeline Role → CodePipeline

All Resources → CloudWatch (monitoring)
```

## Quick Reference: Implementation Checklist

- [ ] **Phase 1**: VPC, S3 Buckets, IAM Roles, CodeCommit
- [ ] **Phase 2**: Internet Gateway, Public/Private Subnets, NAT Gateway
- [ ] **Phase 3**: Security Groups, ACM Certificate
- [ ] **Phase 4**: RDS Database, Secrets Manager
- [ ] **Phase 5**: EC2 Launch Template, Auto Scaling Group, ALB
- [ ] **Phase 6**: WAF, CloudFront, Route 53
- [ ] **Phase 7**: CodeBuild, CodeDeploy, CodePipeline
- [ ] **Phase 8**: CloudWatch Configuration

## Notes

1. **ACM Certificate**: Request early as validation can take time (DNS or email)
2. **RDS**: Can take 10-20 minutes to provision
3. **CloudFront**: Distribution creation takes 15-20 minutes
4. **Route 53**: DNS propagation can take up to 48 hours (usually much faster)
5. **IAM Roles**: Create with least privilege policies
6. **Security Groups**: Start restrictive, open ports as needed
7. **Multi-AZ**: Recommended for RDS and NAT Gateway in production
8. **High Availability**: Use at least 2 Availability Zones for subnets, ALB, RDS
