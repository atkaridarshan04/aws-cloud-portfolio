# ☁️ AWS Cloud Portfolio

<div align="center">

![Projects](https://img.shields.io/badge/Projects-17-blue?style=flat-square)
![Services](https://img.shields.io/badge/AWS%20Services-30%2B-232F3E?style=flat-square)
[![AWS](https://img.shields.io/badge/AWS-FF9900?logo=amazon-aws&logoColor=white)](https://aws.amazon.com/)
[![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

_A comprehensive collection of differently architectured AWS cloud solutions_

</div>

---

## 🎯 Overview

Central portfolio and showcase for AWS cloud engineering projects. Each project includes architecture diagrams, Terraform IaC, deployment docs, and production-inspired AWS patterns.

> Projects are ordered from foundational to advanced within each group.

---

## 🗺️ Project Index

### ☁️ Serverless & APIs

| Project | Level | Core Services | Use Case |
|---------|-------|---------------|----------|
| [Serverless URL Shortener](./serverless-url-shortener) | 🟢 Beginner | Lambda, API Gateway, DynamoDB | Event-driven serverless |
| [Serverless Auth + Multi-Tenant API](./serverless-auth-api) | 🔴 Advanced | Cognito, Lambda, DynamoDB | Multi-tenant auth |
| [Event-Driven Order Pipeline](./event-driven-order-pipeline) | 🟠 Intermediate | SNS, SQS, Lambda, SES | Async messaging + DLQ |
| [Real-Time Streaming Dashboard](./realtime-streaming-dashboard) | 🔴 Advanced | Kinesis, WebSocket, Lambda | Real-time data streaming |

### 🏗️ Infrastructure & Hosting

| Project | Level | Core Services | Use Case |
|---------|-------|---------------|----------|
| [Secure Static Hosting](./secure-static-hosting) | 🟢 Beginner | S3, CloudFront, WAF | CDN + edge security |
| [3-Tier HA Application](./3tier-ha-app) | 🟠 Intermediate | ALB, Auto Scaling, EC2 | HA web application |
| [Infrastructure Drift Detection](./infra-drift-detection) | 🔴 Advanced | Config, EventBridge, Lambda | Compliance automation |

### 🤖 AI & Machine Learning

| Project | Level | Core Services | Use Case |
|---------|-------|---------------|----------|
| [AI Document Summarizer](./ai-document-summarizer) | 🟠 Intermediate | Bedrock, Textract, Lambda | AI document processing |

### 🚢 Containers & CI/CD

| Project | Level | Core Services | Use Case |
|---------|-------|---------------|----------|
| [ECS CI/CD Pipeline](./ecs-cicd-pipeline) | 🟠 Intermediate | ECS, CodePipeline | Container automation |
| [Terraform + GitHub Actions Deploy](./terraform-github-actions-deploy) | 🟠 Intermediate | Terraform, OIDC | IaC CI/CD |
| [EKS Fargate Deployment](./eks-fargate-deployment) | 🔴 Advanced | EKS, Fargate, ALB | Serverless Kubernetes |

---

## 🏭 Terraform AWS Platforms

Production-grade, standalone Terraform platforms — each in its own repository.

| Project | Core Services | Use Case |
|---------|---------------|----------|
| [terraform-aws-ec2-platform](https://github.com/atkaridarshan04/terraform-aws-ec2-platform) | ALB, ASG, RDS, WAF, EFS, CloudWatch | Production EC2 reference platform |
| [terraform-aws-container-platform](https://github.com/atkaridarshan04/terraform-aws-container-platform) | ECS Fargate, ALB, ECR, RDS, WAF | Production container platform |
| [terraform-aws-kubernetes-platform](https://github.com/atkaridarshan04/terraform-aws-kubernetes-platform) | EKS, Gateway API, Envoy, cert-manager | Production Kubernetes platform |
| [clusterpilot](https://github.com/atkaridarshan04/clusterpilot) | EKS, ArgoCD, Pod Identity, MCP, Streamlit | EKS platform + AI cluster agent |
| [aws-github-runners](https://github.com/atkaridarshan04/aws-github-runners) | EC2 Spot, Packer, Terraform, GitHub Actions | Self-hosted ephemeral CI runners |
| [eks-rds-credential-patterns](https://github.com/atkaridarshan04/eks-rds-credential-patterns) | EKS Pod Identity, ESO, RDS, Secrets Manager | Secure DB credential management |

> For detailed project descriptions and architecture diagrams, see [PROJECTS.md](./PROJECTS.md).

---

## 🛠️ Skills Demonstrated

| Domain | Skills |
|--------|--------|
| **Cloud Architecture** | High Availability, Event-Driven Systems, Serverless Design, Distributed Systems |
| **Infrastructure as Code** | Terraform, State Management, Modular Design |
| **DevOps & CI/CD** | GitHub Actions, CodePipeline, Containerization, OIDC |
| **Security & Identity** | IAM, Cognito, WAF, Multi-Tenant Architectures |
| **Containers & Kubernetes** | ECS, EKS, Fargate, ALB Ingress Controller, IRSA, Pod Identity |
| **AI & Machine Learning** | Amazon Bedrock (Claude), Textract, Event-Driven ML Pipelines |
| **Streaming & Messaging** | Kinesis Data Streams, SNS, SQS, WebSocket API, DLQ |

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

<div align="center">

**⭐ Star this repository if you find it helpful!**

</div>
