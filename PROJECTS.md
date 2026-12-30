# 📚 Project Details

Detailed descriptions and architecture diagrams for all projects in the [AWS Cloud Portfolio](./README.md).

---

## ☁️ Serverless & APIs

### 🔗 Serverless URL Shortener

<table border="1" cellpadding="15" cellspacing="0" style="border-collapse: collapse; width: 100%; border: 2px solid #FF6B35;">
<tr>
<td width="30%" style="border: 2px solid #FF6B35; padding: 20px; vertical-align: top;">

**[serverless-url-shortener](./serverless-url-shortener)**

![Beginner](https://img.shields.io/badge/Beginner-4CAF50?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white&style=flat-square)

_Event-driven serverless application with API Gateway and Lambda_

- AWS Lambda functions
- API Gateway REST API
- DynamoDB NoSQL database
- S3 static website hosting
- CloudWatch logging

</td>
<td width="60%" style="border: 2px solid #FF6B35; padding: 15px; vertical-align: middle; text-align: center;">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./serverless-url-shortener/docs/images/architecture/architecture-dark.svg">
  <img src="./serverless-url-shortener/docs/images/architecture/architecture-light.svg" alt="Serverless Architecture" width="100%">
</picture>

</td>
</tr>
</table>

---

### 🔐 Serverless Auth + Multi-Tenant API

<table border="1" cellpadding="15" cellspacing="0" style="border-collapse: collapse; width: 100%; border: 2px solid #7B42BC;">
<tr>
<td width="30%" style="border: 2px solid #7B42BC; padding: 20px; vertical-align: top;">

**[serverless-auth-api](./serverless-auth-api)**

![Advanced](https://img.shields.io/badge/Advanced-F44336?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white&style=flat-square)

_JWT-based authentication and tenant-isolated data access using Cognito, API Gateway, Lambda, and DynamoDB_

- Cognito User Pool → managed auth, JWT issuance
- API Gateway HTTP API native JWT authorizer
- Multi-tenant pool model with DynamoDB
- Tenant isolation enforced at data layer
- Least-privilege IAM per Lambda

</td>
<td width="60%" style="border: 2px solid #7B42BC; padding: 15px; vertical-align: middle; text-align: center;">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./serverless-auth-api/docs/images/architecture/architecture-dark.svg">
  <img src="./serverless-auth-api/docs/images/architecture/architecture-light.svg" alt="Serverless Auth API Architecture" width="100%">
</picture>

</td>
</tr>
</table>

---

### 📦 Event-Driven Order Processing Pipeline

<table border="1" cellpadding="15" cellspacing="0" style="border-collapse: collapse; width: 100%; border: 2px solid #E8A838;">
<tr>
<td width="30%" style="border: 2px solid #E8A838; padding: 20px; vertical-align: top;">

**[event-driven-order-pipeline](./event-driven-order-pipeline)**

![Intermediate](https://img.shields.io/badge/Intermediate-FF9800?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white&style=flat-square)

_Decoupled, resilient order processing system using SNS fan-out, SQS buffering, and DLQ retry logic_

- SNS → SQS fan-out pattern
- Dead Letter Queues (DLQ) & retry logic
- Lambda consumer per concern (DB, email, analytics)
- DynamoDB idempotent writes
- SES email notifications
- CloudWatch alarms on DLQ depth

</td>
<td width="60%" style="border: 2px solid #E8A838; padding: 15px; vertical-align: middle; text-align: center;">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./event-driven-order-pipeline/docs/images/architecture/architecture-dark.svg">
  <img src="./event-driven-order-pipeline/docs/images/architecture/architecture-light.svg" alt="Event-Driven Order Pipeline Architecture" width="100%">
</picture>

</td>
</tr>
</table>

---

### 📊 Real-Time Streaming Dashboard

<table border="1" cellpadding="15" cellspacing="0" style="border-collapse: collapse; width: 100%; border: 2px solid #00BCD4;">
<tr>
<td width="30%" style="border: 2px solid #00BCD4; padding: 20px; vertical-align: top;">

**[realtime-streaming-dashboard](./realtime-streaming-dashboard)**

![Advanced](https://img.shields.io/badge/Advanced-F44336?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white&style=flat-square)

_Live kitchen order display using Kinesis Data Streams, Lambda, DynamoDB, and WebSocket API Gateway_

- Kinesis Data Streams for event ingestion
- Lambda stream processor with batch processing
- WebSocket API Gateway for live push to clients
- DynamoDB for state storage and connection registry
- REST API for initial page load snapshot
- Auto-reconnecting browser dashboard

</td>
<td width="60%" style="border: 2px solid #00BCD4; padding: 15px; vertical-align: middle; text-align: center;">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./realtime-streaming-dashboard/docs/assets/architectures/architecture-dark.svg">
  <img src="./realtime-streaming-dashboard/docs/assets/architectures/architecture-light.svg" alt="Real-Time Streaming Dashboard Architecture" width="100%">
</picture>

</td>
</tr>
</table>

---

## 🏗️ Infrastructure & Hosting

### 🌐 Secure Static Website Hosting

<table border="1" cellpadding="15" cellspacing="0" style="border-collapse: collapse; width: 100%; border: 2px solid #4A90E2;">
<tr>
<td width="30%" style="border: 2px solid #4A90E2; padding: 20px; vertical-align: top;">

**[secure-static-hosting](./secure-static-hosting)**

![Beginner](https://img.shields.io/badge/Beginner-4CAF50?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white&style=flat-square)

_Private S3 bucket with CloudFront CDN and WAF protection_

- Private S3 bucket storage
- CloudFront global CDN
- Origin Access Control (OAC)
- AWS WAF security rules
- HTTPS enforcement

</td>
<td width="60%" style="border: 2px solid #4A90E2; padding: 15px; vertical-align: middle; text-align: center;">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./secure-static-hosting/docs/images/architecture/architecture-dark.svg">
  <img src="./secure-static-hosting/docs/images/architecture/architecture-light.svg" alt="Secure Static Hosting Architecture" width="100%">
</picture>

</td>
</tr>
</table>

---

### 🖥️ 3-Tier High Availability Application

<table border="1" cellpadding="15" cellspacing="0" style="border-collapse: collapse; width: 100%; border: 2px solid #FF9900;">
<tr>
<td width="30%" style="border: 2px solid #FF9900; padding: 20px; vertical-align: top;">

**[3tier-ha-app](./3tier-ha-app)**

![Intermediate](https://img.shields.io/badge/Intermediate-FF9800?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white&style=flat-square)

_Production-style 3-tier web application with Auto Scaling and Load Balancing_

- Application Load Balancer (ALB)
- Auto Scaling Groups
- Private subnets with NAT Gateway
- DynamoDB & S3 integration

</td>
<td width="60%" style="border: 2px solid #FF9900; padding: 15px; vertical-align: middle; text-align: center;">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./3tier-ha-app/docs/images/architecture/architecture-dark.svg">
  <img src="./3tier-ha-app/docs/images/architecture/architecture-light.svg" alt="3-Tier Architecture" width="100%">
</picture>

</td>
</tr>
</table>

---

### 🔍 Infrastructure Drift Detection + Auto-Remediation

<table border="1" cellpadding="15" cellspacing="0" style="border-collapse: collapse; width: 100%; border: 2px solid #FF5252;">
<tr>
<td width="30%" style="border: 2px solid #FF5252; padding: 20px; vertical-align: top;">

**[infra-drift-detection](./infra-drift-detection)**

![Advanced](https://img.shields.io/badge/Advanced-F44336?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white&style=flat-square)

_Continuous compliance monitoring with automatic remediation using AWS Config, EventBridge, and Lambda_

- AWS Config continuous recording
- Four managed compliance rules
- EventBridge `NON_COMPLIANT` routing
- Lambda auto-remediation
- SNS email alerts
- CloudWatch audit trail

</td>
<td width="60%" style="border: 2px solid #FF5252; padding: 15px; vertical-align: middle; text-align: center;">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./infra-drift-detection/docs/images/architectures/architecture-dark.svg">
  <img src="./infra-drift-detection/docs/images/architectures/architecture-light.svg" alt="Infrastructure Drift Detection Architecture" width="100%">
</picture>

</td>
</tr>
</table>

---

## 🤖 AI & Machine Learning

### 🧠 AI Document Summarizer

<table border="1" cellpadding="15" cellspacing="0" style="border-collapse: collapse; width: 100%; border: 2px solid #FF9900;">
<tr>
<td width="30%" style="border: 2px solid #FF9900; padding: 20px; vertical-align: top;">

**[ai-document-summarizer](./ai-document-summarizer)**

![Intermediate](https://img.shields.io/badge/Intermediate-FF9800?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white&style=flat-square)

_Event-driven document processing pipeline using S3 triggers, Textract, and Amazon Bedrock_

- S3 event-driven trigger on upload
- Amazon Textract for PDF text extraction
- Amazon Bedrock (Claude) for AI summarization
- DynamoDB for summary storage and retrieval
- API Gateway REST API for summary access

</td>
<td width="60%" style="border: 2px solid #FF9900; padding: 15px; vertical-align: middle; text-align: center;">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./ai-document-summarizer/docs/images/architectures/architecture-dark.svg">
  <img src="./ai-document-summarizer/docs/images/architectures/architecture-light.svg" alt="AI Document Summarizer Architecture" width="100%">
</picture>

</td>
</tr>
</table>

---

## 🚢 Containers & CI/CD

### 🚀 ECS CI/CD Pipeline

<table border="1" cellpadding="15" cellspacing="0" style="border-collapse: collapse; width: 100%; border: 2px solid #D24939;">
<tr>
<td width="30%" style="border: 2px solid #D24939; padding: 20px; vertical-align: top;">

**[ecs-cicd-pipeline](./ecs-cicd-pipeline)**

![Intermediate](https://img.shields.io/badge/Intermediate-FF9800?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white&style=flat-square)

_Automated container deployment with ECS and CodePipeline_

- AWS CodePipeline automation
- ECS container orchestration
- Automated testing & deployment

</td>
<td width="60%" style="border: 2px solid #D24939; padding: 15px; vertical-align: middle; text-align: center;">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./ecs-cicd-pipeline/docs/assets/architecture/architecture-dark.svg">
  <img src="./ecs-cicd-pipeline/docs/assets/architecture/architecture-light.svg" alt="ECS CI/CD Pipeline Architecture" width="100%">
</picture>

</td>
</tr>
</table>

---

### ⚙️ Terraform + GitHub Actions Deploy

<table border="1" cellpadding="15" cellspacing="0" style="border-collapse: collapse; width: 100%; border: 2px solid #28A745;">
<tr>
<td width="30%" style="border: 2px solid #28A745; padding: 20px; vertical-align: top;">

**[terraform-github-actions-deploy](./terraform-github-actions-deploy)**

![Intermediate](https://img.shields.io/badge/Intermediate-FF9800?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white&style=flat-square)

_Complete CI/CD automation with Terraform, GitHub Actions, and OIDC_

- GitHub Actions workflows
- OIDC authentication (no long-lived credentials)
- Automated infrastructure deployment
- Application CI/CD pipelines

</td>
<td width="60%" style="border: 2px solid #28A745; padding: 15px; vertical-align: middle; text-align: center;">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./terraform-github-actions-deploy/assets/architecture/architecture-dark.svg">
  <img src="./terraform-github-actions-deploy/assets/architecture/architecture-light.svg" alt="Terraform GitHub Actions Deploy Architecture" width="100%">
</picture>

</td>
</tr>
</table>

---

### ☸️ EKS Fargate Deployment

<table border="1" cellpadding="15" cellspacing="0" style="border-collapse: collapse; width: 100%; border: 2px solid #326CE5;">
<tr>
<td width="30%" style="border: 2px solid #326CE5; padding: 20px; vertical-align: top;">

**[eks-fargate-deployment](./eks-fargate-deployment)**

![Advanced](https://img.shields.io/badge/Advanced-F44336?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white&style=flat-square)

_Serverless Kubernetes with EKS Fargate and Application Load Balancer_

- EKS Fargate serverless compute
- ALB Ingress Controller via Helm
- OIDC + IRSA for pod-level IAM
- Kubernetes deployments

</td>
<td width="60%" style="border: 2px solid #326CE5; padding: 15px; vertical-align: middle; text-align: center;">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./eks-fargate-deployment/images/architecture/architecture-dark.svg">
  <img src="./eks-fargate-deployment/images/architecture/architecture-light.svg" alt="EKS Fargate Deployment Architecture" width="100%">
</picture>

</td>
</tr>
</table>

---

## 🏭 Terraform AWS Platforms

### 🖥️ AWS EC2 Platform

<table border="1" cellpadding="15" cellspacing="0" style="border-collapse: collapse; width: 100%; border: 2px solid #7B42BC;">
<tr>
<td width="30%" style="border: 2px solid #7B42BC; padding: 20px; vertical-align: top;">

**[terraform-aws-ec2-platform](https://github.com/atkaridarshan04/terraform-aws-ec2-platform)**

![Advanced](https://img.shields.io/badge/Advanced-F44336?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white&style=flat-square)

_Production-grade, highly available web stack — multi-AZ compute, managed database, shared storage, edge security, and full observability_

- Route53 + ACM — DNS and TLS provisioning
- WAF — rate limiting, SQLi, exploit rule sets
- ALB — multi-AZ with HTTP→HTTPS redirect
- ASG / EC2 — private subnets, IMDSv2, SSM-only
- RDS PostgreSQL — multi-AZ, Secrets Manager
- DynamoDB — serverless per-environment table
- EFS — shared filesystem across all instances
- CloudWatch — 12 alarms, 14-widget dashboard
- SNS — ALARM + OK email notifications

</td>
<td width="60%" style="border: 2px solid #7B42BC; padding: 15px; vertical-align: middle; text-align: center;">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/platforms/terraform-aws-ec2-platform-dark.svg">
  <img src="./assets/platforms/terraform-aws-ec2-platform-light.svg" alt="Architecture: A web app that keeps running when a server fails, and adds servers when it is busy" width="100%">
</picture>

</td>
</tr>
</table>

---

### 🚢 AWS ECS Container Platform

<table border="1" cellpadding="15" cellspacing="0" style="border-collapse: collapse; width: 100%; border: 2px solid #FF9900;">
<tr>
<td width="30%" style="border: 2px solid #FF9900; padding: 20px; vertical-align: top;">

**[terraform-aws-container-platform](https://github.com/atkaridarshan04/terraform-aws-container-platform)**

![Advanced](https://img.shields.io/badge/Advanced-F44336?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white&style=flat-square)

_Production-ready AWS container platform using ECS Fargate with networking, security, auto scaling, managed database, and HTTPS_

- ECS Fargate container platform
- ALB with ACM TLS
- WAF managed protection
- ECR private registry
- RDS MySQL + Secrets Manager
- Route53 DNS automation
- ECS Service Auto Scaling
- Terraform modular architecture

</td>
<td width="60%" style="border: 2px solid #FF9900; padding: 15px; vertical-align: middle; text-align: center;">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/platforms/terraform-aws-container-platform-dark.svg">
  <img src="./assets/platforms/terraform-aws-container-platform-light.svg" alt="Architecture: Containers in two zones that scale by themselves, with no servers to manage" width="100%">
</picture>

</td>
</tr>
</table>

---

### ☸️ AWS Kubernetes Platform

<table border="1" cellpadding="15" cellspacing="0" style="border-collapse: collapse; width: 100%; border: 2px solid #326CE5;">
<tr>
<td width="30%" style="border: 2px solid #326CE5; padding: 20px; vertical-align: top;">

**[terraform-aws-kubernetes-platform](https://github.com/atkaridarshan04/terraform-aws-kubernetes-platform)**

![Advanced](https://img.shields.io/badge/Advanced-F44336?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white&style=flat-square)

_Production-ready Kubernetes platform on Amazon EKS with managed node groups, Gateway API, Pod Identity, cert-manager, and AWS-native networking_

- Amazon EKS managed cluster
- Managed Node Groups
- Gateway API + Envoy Gateway
- cert-manager + Let's Encrypt
- EKS Pod Identity
- EBS CSI Driver
- Multi-AZ VPC architecture
- Terraform modular platform

</td>
<td width="60%" style="border: 2px solid #326CE5; padding: 15px; vertical-align: middle; text-align: center;">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/platforms/terraform-aws-kubernetes-platform-dark.svg">
  <img src="./assets/platforms/terraform-aws-kubernetes-platform-light.svg" alt="Architecture: A Kubernetes cluster across two zones, with one way in and automatic HTTPS" width="100%">
</picture>

</td>
</tr>
</table>

---

### 🤖 ClusterPilot

<table border="1" cellpadding="15" cellspacing="0" style="border-collapse: collapse; width: 100%; border: 2px solid #00BCD4;">
<tr>
<td width="30%" style="border: 2px solid #00BCD4; padding: 20px; vertical-align: top;">

**[clusterpilot](https://github.com/atkaridarshan04/clusterpilot)**

![Advanced](https://img.shields.io/badge/Advanced-F44336?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white&style=flat-square)

_Production-grade EKS platform built entirely from IaC, with an AI agent that answers questions against live cluster state and CloudWatch history_

- EKS cluster with Pod Identity-scoped IAM per addon
- GitOps deploys via ArgoCD
- Cluster autoscaling
- Policy-as-code CI (checkov / tflint)
- Short-lived OIDC credentials — no long-lived AWS keys
- Streamlit chat agent powered by AWS eks-mcp-server
- Queries live k8s state + CloudWatch history

</td>
<td width="60%" style="border: 2px solid #00BCD4; padding: 15px; vertical-align: middle; text-align: center;">

```mermaid
graph TD
    A[User] --> B[Streamlit Chat Agent]
    B --> C[AWS eks-mcp-server]
    C --> D[Live EKS Cluster State]
    C --> E[CloudWatch History]
    F[GitHub Actions CI] --> G[checkov / tflint]
    F --> H[Terraform Apply via OIDC]
    H --> I[EKS Cluster]
    I --> J[ArgoCD GitOps]
    J --> K[App Deployments]
```

</td>
</tr>
</table>

---

### 🏃 AWS GitHub Runners

<table border="1" cellpadding="15" cellspacing="0" style="border-collapse: collapse; width: 100%; border: 2px solid #28A745;">
<tr>
<td width="45%" style="border: 2px solid #28A745; padding: 20px; vertical-align: top;">

**[aws-github-runners](https://github.com/atkaridarshan04/aws-github-runners)**

![Advanced](https://img.shields.io/badge/Advanced-F44336?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white&style=flat-square)

_Terraform + Packer blueprint for self-hosted, ephemeral GitHub Actions runners on EC2 Spot with a custom AMI_

- EC2 Spot instances for cost-efficient compute
- Custom AMI built with Packer
- Ephemeral runners — clean environment per job
- Autoscaled via `terraform-aws-github-runner` module
- Fully driven by `terraform.tfvars` — no source edits needed
- Portable across any repo or stack

</td>
<td width="55%" style="border: 2px solid #28A745; padding: 15px; vertical-align: middle; text-align: center;">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/platforms/aws-github-runners-dark.svg">
  <img src="./assets/platforms/aws-github-runners-light.svg" alt="Architecture: Every job gets a new server, which is deleted after it" width="100%">
</picture>

</td>
</tr>
</table>


---

### 🔐 EKS RDS Credential Patterns

<table border="1" cellpadding="15" cellspacing="0" style="border-collapse: collapse; width: 100%; border: 2px solid #FF5252;">
<tr>
<td width="40%" style="border: 2px solid #FF5252; padding: 20px; vertical-align: top;">

**[eks-rds-credential-patterns](https://github.com/atkaridarshan04/eks-rds-credential-patterns)**

![Advanced](https://img.shields.io/badge/Advanced-F44336?style=flat-square) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white&style=flat-square)

_Reference implementation of RDS credential management on EKS — role split, SCRAM-hashed passwords, and zero-downtime rotation_

- Migrator/app role split (DDL vs DML)
- SCRAM-hashed passwords — never plaintext in state or logs
- EKS Pod Identity for pod-level IAM
- External Secrets Operator (ESO) + Reloader
- Terraform-driven scheduled credential rotation
- GitHub Actions rotate workflow

</td>
<td width="60%" style="border: 2px solid #FF5252; padding: 15px; vertical-align: middle; text-align: center;">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/platforms/eks-rds-credential-patterns-dark.svg">
  <img src="./assets/platforms/eks-rds-credential-patterns-light.svg" alt="Architecture: Change the database password without touching the app" width="100%">
</picture>

</td>
</tr>
</table>
