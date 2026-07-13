# AWS Secure VPC Infrastructure using CloudFormation

## Overview

This project demonstrates how to build a **Secure Virtual Private Cloud (VPC)** on AWS using **AWS CloudFormation (Infrastructure as Code)**.

The infrastructure includes public, private, and database subnets with secure routing and controlled communication between application and database layers using Security Groups and Network ACLs.

---

# Architecture

The following diagram illustrates the complete AWS networking architecture deployed by the CloudFormation template.

![Architecture](architecture/secure-vpc-architecture.png)

---

# AWS Services Used

- Amazon VPC
- Public Subnet
- Private Subnet
- Database Subnet
- Internet Gateway
- NAT Gateway
- Route Tables
- Security Groups
- Network ACL (NACL)
- Elastic IP
- AWS CloudFormation

---

# Project Architecture

```
Internet
    │
Internet Gateway
    │
Public Subnet
    │
NAT Gateway
    │
────────────────────────────
│                          │
Private Subnet       Database Subnet
(Application)          (MySQL)
```

---

# Features

- Infrastructure as Code (IaC)
- Secure AWS Networking
- Public, Private and Database Subnets
- Internet Gateway Configuration
- NAT Gateway for Private Internet Access
- Route Table Configuration
- Security Groups
- Network ACLs
- CloudFormation Deployment

---

# Folder Structure

```
AWS-SECURE-VPC-INFRASTRUCTURE
│
├── architecture
│   └── secure-vpc-architecture.png
│
├── cloudformation
│   └── secure-vpc.yaml
│
├── screenshots
│   ├── cloudformation-stack.png
│   └── vpc-resource-map.png
│
├── LICENSE
└── README.md
```

---

# Deployment

### Step 1

Login to AWS Console.

### Step 2

Open **CloudFormation**.

### Step 3

Click **Create Stack**.

### Step 4

Upload

```
cloudformation/secure-vpc.yaml
```

### Step 5

Create the stack.

### Step 6

Wait until the status becomes

```
CREATE_COMPLETE
```

---

# CloudFormation Stack

After deployment, the CloudFormation stack creates all networking resources automatically.

![CloudFormation Stack](screenshots/cloudformation-stack.png)

---

# Resource Map

The following image shows all resources created by the CloudFormation template and their relationships.

![VPC Resource Map](screenshots/vpc-resource-map.png)

---

# Resources Created

| Resource | Status |
|----------|--------|
| VPC | ✅ |
| Public Subnet | ✅ |
| Private Subnet | ✅ |
| Database Subnet | ✅ |
| Internet Gateway | ✅ |
| NAT Gateway | ✅ |
| Elastic IP | ✅ |
| Route Tables | ✅ |
| Security Groups | ✅ |
| Network ACL | ✅ |

---

# Learning Outcomes

- AWS CloudFormation
- Infrastructure as Code (IaC)
- Amazon VPC
- Cloud Networking
- Route Tables
- Internet Gateway
- NAT Gateway
- Security Groups
- Network ACL
- Secure AWS Architecture

---

# Author

**Harish Raj S**

Cloud & DevOps Enthusiast