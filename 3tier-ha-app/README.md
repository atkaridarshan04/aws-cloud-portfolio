# 🖥️ AWS 3-Tier High Availability App

*Production-style 3-tier web application with Auto Scaling and Load Balancing across multiple Availability Zones*

---

## 🧩 Problem Statement

A typical web app starts as a single EC2 instance running everything — web server, app logic, and maybe even the database. That works until:

- **The instance dies** — no health checks, no replacement, the app is just down
- **Traffic spikes** — one box can't absorb a surge, and there's no way to scale out automatically
- **The instance is public** — app servers exposed directly to the internet widen the attack surface
- **Storage doesn't survive termination** — data written to local disk is gone the moment the instance is replaced

**The solution:** separate the app into tiers — a public-facing load balancer, an Auto Scaling fleet of app servers in private subnets, and managed data stores (DynamoDB, S3) that outlive any individual instance. Nothing in the data path depends on one box staying alive.

---

## 🎯 What We're Building

A highly available 3-tier reference architecture where:

1. **End-users** hit the **Application Load Balancer (ALB)**, deployed across **two Availability Zones** in public subnets
2. The ALB health-checks targets and routes traffic only to healthy **EC2 instances** running in **private subnets**
3. An **Auto Scaling Group (ASG)** launches instances from a **Launch Template** with bootstrapping **User Data**, scaling out under load and replacing unhealthy instances automatically
4. Each instance carries an **IAM instance profile** — no long-lived credentials, least-privilege access to AWS services
5. **DynamoDB** stores structured application data (e.g., employee records); **S3** stores unstructured objects (e.g., profile photos)
6. Outbound internet access (patches, dependencies) from private subnets flows through a **NAT Gateway**
7. A **Bastion Host** in the public subnet is the only path for SSH into the private fleet
8. **CloudWatch** collects logs, metrics, and alarms across the stack

This repo includes two end-to-end deployment paths:

- **AWS Management Console** (click-through)
- **Terraform** (Infrastructure as Code)

---

## 🏗️ Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/images/architecture/architecture-dark.svg">
  <img src="./docs/images/architecture/architecture-light.svg" alt="Architecture: The app keeps running if a server or a whole zone fails">
</picture>

[Open the diagram in full size](./docs/images/architecture/architecture-full.png)

---

## ✅ How Our Solution Solves the Problem

| Problem | Our Solution |
|---------|-------------|
| Single instance failure takes down the app | ASG health-checks and replaces unhealthy instances automatically across two AZs |
| No way to absorb traffic spikes | ASG scales out based on load; ALB distributes across all healthy targets |
| App servers exposed directly to the internet | App tier lives in private subnets; only the ALB is public-facing |
| Data lost when an instance is replaced | DynamoDB and S3 are managed, durable stores outside the instance lifecycle |
| Uncontrolled SSH access to app servers | Bastion Host is the single, auditable entry point into private subnets |
| Manual bootstrapping per instance | Launch Template + User Data bootstraps every new instance identically |

---

## ☁️ AWS Services Used

| Service | Role |
|---------|------|
| **VPC** | Public + private subnets across two AZs |
| **Internet Gateway / NAT Gateway** | Public ingress and private-subnet egress |
| **Application Load Balancer** | Public entry point, health checks, routes to EC2 targets |
| **Auto Scaling Group** | Scales and self-heals the EC2 fleet in private subnets |
| **EC2 Launch Template** | Defines instance config, User Data bootstrap, IAM instance profile |
| **DynamoDB** | Structured application data (e.g., employee records) |
| **S3** | Unstructured object storage (e.g., employee photos) |
| **IAM** | Least-privilege instance profile for EC2 |
| **CloudWatch** | Logs, metrics, alarms |
| **Bastion Host** | Controlled SSH access to the private fleet |

---

## 🔑 Key Concepts

### Architecture Flow

1. **Client Access (Public Tier)** — end-users hit the **ALB** in public subnets; it terminates HTTP(S) and forwards to healthy EC2 targets.
2. **Application Tier (Private Subnets + Auto Scaling)** — EC2 instances run the app, launched from a Launch Template with User Data and an IAM instance profile; outbound traffic routes through a NAT Gateway.
3. **Data Tier (Managed AWS Services)** — DynamoDB stores structured records; S3 stores objects like profile pictures, referenced by URL from DynamoDB.
4. **Management & Security** — a Bastion Host provides controlled SSH access; CloudWatch collects logs/metrics/alarms; security groups and IAM enforce least privilege so inbound internet traffic never reaches app servers directly.

### End-to-End Flow Example

1. A user opens the Employee Directory web app → request hits the **ALB**.
2. ALB forwards the request to an **EC2 instance** in a private subnet.
3. The EC2 app processes the request:
   - **Create employee** → saves structured data (ID, name, department, S3 image URL) in **DynamoDB**, uploads profile picture to **S3**.
   - **View employee** → reads metadata from **DynamoDB**, fetches image from **S3**.
4. The app scales out automatically under load; unhealthy instances are replaced by the **ASG**.
5. Operations (patching, logs, monitoring) flow through **NAT** + **CloudWatch**, without exposing app servers to the public internet.

### Why This Design

- **Highly available** — multi-AZ, health checks, Auto Scaling
- **Secure by default** — app servers live in private subnets; outbound internet via NAT; bastion for admin access
- **Cost-aware** — can use Spot or On-Demand instances; scale in to zero at low load
- **Cloud-native** — managed services (ALB, DynamoDB, S3, CloudWatch) reduce ops overhead

---

## What You'll Deploy

- VPC (CIDR you choose), 2× public + 2× private subnets
- Routing: IGW, NAT, route tables
- Security Groups for ALB, EC2, Bastion
- ALB + target group + HTTP listener
- DynamoDB table and S3 bucket
- EC2 Launch Template with IAM instance profile and User Data
- Auto Scaling Group across private subnets
- Optional Bastion host

> **Tip:** Health check path should match your app (e.g., `/` or `/health`). Set **ASG health_check_type = "ELB"** and grace period (e.g., 300s).

## Application Overview

![app-1](./docs/images/app/app-1.png)
![app-2](./docs/images/app/app-2.png)
![app-3](./docs/images/app/app-3.png)
![result-dynamodb](./docs/images/storage/result-dynamodb.png)
![result-s3](./docs/images/storage/result-s3.png)

---

## 🚀 Deployment Options

- **Console** — follow [docs/console.md](./docs/console.md) for manual step-by-step setup
- **Terraform** — follow [docs/terraform.md](./docs/terraform.md) for full IaC deployment

## Troubleshooting

- **ALB shows unhealthy targets**: check security groups, target group health check path/port, grace period, app actually listening.
- **EC2 can't reach S3/DynamoDB**: confirm IAM instance profile attached to Launch Template; check route via NAT in private subnets.

## Cleanup

- **Terraform**: `terraform destroy`
- **Console**: delete in reverse order (ASG → LT → ALB/TG → EC2/bastion → DynamoDB/S3 (empty bucket first) → NAT → subnets → VPC)

---
