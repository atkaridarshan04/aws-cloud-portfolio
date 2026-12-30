# 🔗 Serverless URL Shortener

*Event-driven serverless application with API Gateway and Lambda*

---

## 🧩 Problem Statement

A URL shortener sounds trivial until you have to run it in production:

- **A traditional backend needs a server** — provisioned, patched, and paid for whether or not anyone is clicking links
- **Traffic is bursty and unpredictable** — a link going viral can spike requests by orders of magnitude in minutes
- **The core logic is tiny** — generate a code, store a mapping, look it up on redirect — running that on an always-on server is overkill
- **Observability is easy to skip** — without deliberate logging, a broken redirect is invisible until a user complains

**The solution:** go fully serverless. Lambda runs the create/redirect logic only when invoked, API Gateway handles routing and scaling, DynamoDB stores the short-code mapping with single-digit-millisecond lookups, and S3 hosts the static frontend — no server to provision, patch, or pay for at idle.

---

## 🎯 What We're Building

A serverless URL shortener where:

1. A user submits a long URL through a **frontend hosted on S3**
2. **API Gateway** routes the request to a **Lambda function**, which generates a short code and stores the mapping (`short-code → long URL`) in **DynamoDB**
3. When someone visits the short URL, a second **Lambda function** looks up the long URL in DynamoDB and issues a redirect
4. **CloudWatch** logs every API request, Lambda invocation, and error for monitoring and debugging

---

## 🏗️ Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/images/architecture/architecture-dark.svg">
  <img src="./docs/images/architecture/architecture-light.svg" alt="Architecture: A long link goes in, a short link comes out">
</picture>

[Open the diagram in full size](./docs/images/architecture/architecture-full.png)

---

## ✅ How Our Solution Solves the Problem

| Problem | Our Solution |
|---------|-------------|
| Paying for an always-on server | Lambda runs only on invocation — zero cost at idle |
| Handling unpredictable traffic spikes | API Gateway + Lambda scale automatically per-request, no capacity planning |
| Overkill infrastructure for simple logic | Two small Lambda functions (create, redirect) replace an entire backend service |
| Provisioning and patching servers | Fully managed services — no OS, no patching, no server to maintain |
| Invisible failures | CloudWatch captures logs for every API call and Lambda execution |

---

## ☁️ AWS Services Used

| Service | Role |
|---------|------|
| **AWS S3** | Hosts the static frontend |
| **API Gateway** | REST API entry point, routes requests to Lambda |
| **AWS Lambda** | Backend logic — short code generation and redirect lookup |
| **DynamoDB** | Stores `short-code → long URL` mappings |
| **AWS IAM** | Access control and permissions for Lambda and API Gateway |
| **CloudWatch** | Logs API requests, Lambda executions, and errors |

---

## 🔑 Key Concepts

### How It Works

1. **User submits a long URL** through the web frontend.
2. **API Gateway** triggers a **Lambda function**, which:
   - Generates a unique short code for the URL.
   - Stores the mapping (`short-code → long URL`) in **DynamoDB**.
3. When a user visits the short URL:
   - Another **Lambda function** retrieves the long URL from DynamoDB.
   - Redirects the user to the original URL.
4. A simple **frontend hosted on S3** provides an interface to generate and manage short links.
5. **CloudWatch** logs API requests, Lambda executions, and errors for monitoring and debugging.

## Application Overview

![final-1](./docs/images/testing/final-1.png)

![final-2](./docs/images/testing/final-2.png)

![final-3](./docs/images/testing/final-3.png)

---

## 🚀 Deployment Options

- **Console** — follow [docs/console.md](./docs/console.md) for manual step-by-step setup
- **Terraform** — follow [docs/terraform.md](./docs/terraform.md) for full IaC deployment
