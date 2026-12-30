# 🌐 AWS Secure Static Website Hosting

*Private S3 bucket with CloudFront CDN and WAF protection*

---

## 🧩 Problem Statement

Hosting a static site directly from a public S3 bucket is the easy path — and the wrong one:

- **Public buckets are a liability** — one misconfigured policy and the whole bucket is browsable or writable from the internet
- **No CDN means no edge caching** — every visitor round-trips to a single region, and traffic spikes hit S3 directly
- **No HTTPS by default** — S3 website endpoints don't support TLS, so traffic (and cookies, if any) travels in the clear
- **No protection against malicious traffic** — bots, scrapers, and exploit attempts hit the origin unfiltered

**The solution:** keep the S3 bucket completely private, put CloudFront in front of it as the only public entry point, use Origin Access Control (OAC) so only CloudFront can read from S3, and add WAF to filter malicious requests before they ever reach the origin.

---

## 🎯 What We're Building

A secure static hosting setup where:

1. Static site files (HTML, CSS, JS, images) live in a **private S3 bucket** with all public access blocked
2. **CloudFront** is the only public-facing endpoint, serving content from edge locations worldwide
3. **Origin Access Control (OAC)** authenticates CloudFront's requests to S3 — direct S3 access is structurally impossible
4. **AWS WAF** filters malicious requests (common exploits, rate-based rules) before they reach CloudFront
5. CloudFront enforces **HTTPS**, redirecting HTTP requests automatically
6. *(Optional)* **Route 53** + **ACM** provide a custom domain with a DNS-validated TLS certificate

This repo includes two end-to-end deployment paths:

- **AWS Management Console** (click-through)
- **Terraform** (Infrastructure as Code)

---

## 🏗️ Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/images/architecture/architecture-dark.svg">
  <img src="./docs/images/architecture/architecture-light.svg" alt="Architecture: The only way to the files is through CloudFront">
</picture>

[Open the diagram in full size](./docs/images/architecture/architecture-full.png)

---

## ✅ How Our Solution Solves the Problem

| Problem | Our Solution |
|---------|-------------|
| Public S3 bucket exposed to the internet | Bucket is fully private; CloudFront is the only entity allowed to read from it via OAC |
| No CDN, single-region latency | CloudFront edge locations cache and serve content globally |
| No HTTPS on S3 website endpoints | CloudFront terminates TLS and redirects HTTP → HTTPS automatically |
| Malicious traffic hits the origin directly | WAF filters requests at the CloudFront layer before they reach S3 |
| Traffic spikes overload the origin | CDN caching absorbs most requests; S3 sees only cache misses |

---

## ☁️ AWS Services Used

| Service | Role |
|---------|------|
| **Amazon S3** | Private bucket storing static website files |
| **Amazon CloudFront** | Global CDN, public entry point, edge caching, HTTPS termination |
| **Origin Access Control (OAC)** | Restricts S3 access to CloudFront only |
| **AWS WAF** | Filters malicious traffic before it reaches CloudFront/S3 |
| **AWS IAM** | Least-privilege permissions for the resources involved |
| **Route 53** *(optional)* | DNS management for a custom domain |
| **AWS Certificate Manager** *(optional)* | DNS-validated TLS certificate for the custom domain |

---

## 🔑 Key Concepts

### Architecture Flow

1. **Content Storage (Private S3)** — static files sit in a private bucket; public access is blocked at the bucket policy level; S3 is purely the origin for CloudFront.
2. **Content Delivery (CloudFront CDN)** — CloudFront is the public-facing endpoint; OAC ensures only CloudFront can read from S3; edge locations provide low-latency delivery worldwide with automatic HTTPS.
3. **Security Layer (WAF + IAM)** — WAF filters malicious requests before they reach CloudFront; IAM enforces least-privilege access to resources.
4. **DNS & Domain Management (Optional)** — Route 53 resolves a custom domain; ACM issues the TLS certificate for HTTPS.

### End-to-End Flow Example

1. User requests the website → DNS resolves to the **CloudFront distribution**.
2. CloudFront checks its edge cache → on a miss, requests content from the **S3 origin**.
3. **OAC** authenticates CloudFront's request to S3.
4. S3 returns content → CloudFront caches and serves it to the user.
5. **WAF** filters malicious requests before they reach CloudFront.
6. Subsequent requests are served from the edge cache for improved performance.

### Why This Design

- **Highly secure** — private S3 bucket with OAC, no direct public access
- **Global performance** — CloudFront edge locations reduce latency worldwide
- **Cost-effective** — S3 storage pricing + CloudFront data transfer optimization
- **Scalable** — handles traffic spikes automatically through CDN caching
- **Production-ready** — WAF protection, HTTPS enforcement, monitoring capabilities

---

## What You'll Deploy

- Private S3 bucket with static website files
- CloudFront distribution with custom cache behaviors
- Origin Access Control (OAC) for secure S3 access
- IAM roles and policies for resource permissions
- AWS WAF with basic security rules
- Optional: Route 53 hosted zone and SSL certificate

> **Security Note:** This implementation keeps S3 buckets completely private. All public access is routed through CloudFront, providing better security, performance, and cost optimization.

## Application Overview

![web](./docs/images/testing/web.png)

The deployed website demonstrates:
- Fast global content delivery via CloudFront
- Secure private S3 bucket configuration
- Automatic HTTPS encryption
- WAF protection against common attacks

---

## 🚀 Deployment Options

- **Console** — follow [docs/console.md](./docs/console.md) for manual step-by-step setup
- **Terraform** — follow [docs/terraform.md](./docs/terraform.md) for full IaC deployment
