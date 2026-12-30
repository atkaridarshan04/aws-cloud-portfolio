# Project diagrams

The architecture of every project in the [AWS Cloud Portfolio](./README.md), with the main choices behind each one.

## Platforms

### EC2 platform

A web app on servers in two zones. Broken servers are replaced, and more start when it is busy.

`EC2` `Auto Scaling` `RDS` `EFS` `WAF`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/platforms/terraform-aws-ec2-platform-dark.svg">
  <img src="./assets/platforms/terraform-aws-ec2-platform-light.svg" alt="Architecture of EC2 platform: A web app on servers in two zones. Broken servers are replaced, and more start when it is busy." width="100%">
</picture>

**Good to know**

- One Auto Scaling group runs 1 to 4 servers across both zones.
- Nobody logs in with SSH. Access goes through AWS Systems Manager.
- To save money, dev has one NAT gateway and one database. Prod adds a second of each.

[Open the repository](https://github.com/atkaridarshan04/terraform-aws-ec2-platform)

---

### ECS platform

Containers in two zones, behind HTTPS and a firewall. More start when the load goes up.

`ECS Fargate` `ECR` `RDS` `WAF`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/platforms/terraform-aws-container-platform-dark.svg">
  <img src="./assets/platforms/terraform-aws-container-platform-light.svg" alt="Architecture of ECS platform: Containers in two zones, behind HTTPS and a firewall. More start when the load goes up." width="100%">
</picture>

**Good to know**

- The service runs 1 to 4 tasks. More start at 70% CPU or 80% memory.
- The database password comes from Secrets Manager, so it is never inside the image.
- You can open a shell in a running task with ECS Exec.

[Open the repository](https://github.com/atkaridarshan04/terraform-aws-container-platform)

---

### EKS platform

A Kubernetes cluster in two zones, with one way in and certificates that renew themselves.

`EKS` `Envoy Gateway` `cert-manager`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/platforms/terraform-aws-kubernetes-platform-dark.svg">
  <img src="./assets/platforms/terraform-aws-kubernetes-platform-light.svg" alt="Architecture of EKS platform: A Kubernetes cluster in two zones, with one way in and certificates that renew themselves." width="100%">
</picture>

**Good to know**

- Envoy Gateway is the only way in, so HTTPS is set up in one place.
- The load balancer controller and the disk driver each get their own AWS access through Pod Identity.
- The control plane connects through its own subnets, apart from the nodes.

[Open the repository](https://github.com/atkaridarshan04/terraform-aws-kubernetes-platform)

---

### ClusterPilot

An EKS platform with an AI agent that answers questions about the live cluster.

`EKS` `Argo CD` `MCP` `CloudWatch`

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

**Good to know**

- The agent answers from the live cluster and from the history in CloudWatch.
- It is read-only, so it cannot change anything in the cluster.
- GitHub Actions uses short-lived logins, with no long-lived AWS keys.

[Open the repository](https://github.com/atkaridarshan04/clusterpilot)

---

### GitHub runners on Spot

Every CI job gets a fresh, cheap server that is gone when the job ends.

`EC2 Spot` `Packer` `GitHub Actions`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/platforms/aws-github-runners-dark.svg">
  <img src="./assets/platforms/aws-github-runners-light.svg" alt="Architecture of GitHub runners on Spot: Every CI job gets a fresh, cheap server that is gone when the job ends." width="100%">
</picture>

**Good to know**

- Up to 8 servers run at once by default, and none run when there are no jobs.
- The server image is built with Packer, so the tools are ready when a job starts.
- It can pick from six server types, which makes Spot interruptions less likely.

[Open the repository](https://github.com/atkaridarshan04/aws-github-runners)

---

### Database passwords on EKS

Changes the database password without touching the app, and never stores it in Terraform state.

`EKS` `RDS` `Secrets Manager`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/platforms/eks-rds-credential-patterns-dark.svg">
  <img src="./assets/platforms/eks-rds-credential-patterns-light.svg" alt="Architecture of Database passwords on EKS: Changes the database password without touching the app, and never stores it in Terraform state." width="100%">
</picture>

**Good to know**

- There are two database users: one changes the tables, the app only reads and writes data.
- You start the password change from a GitHub Actions workflow. A monthly schedule is included, but turned off.
- External Secrets checks for a new password every minute.

[Open the repository](https://github.com/atkaridarshan04/eks-rds-credential-patterns)

---

## Serverless and AI

### Order pipeline

Orders fan out to separate queues, so one failure does not stop the rest.

`SNS` `SQS` `Lambda` `SES`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./event-driven-order-pipeline/docs/images/architecture/architecture-dark.svg">
  <img src="./event-driven-order-pipeline/docs/images/architecture/architecture-light.svg" alt="Architecture of Order pipeline: Orders fan out to separate queues, so one failure does not stop the rest." width="100%">
</picture>

**Good to know**

- Saving the order, sending the email and recording analytics each have their own queue.
- A message that fails 3 times moves to a dead-letter queue and is kept for 14 days.
- An alarm sends an email when a message lands there.

[Open the project](./event-driven-order-pipeline)

---

### Login and multi-tenant API

Signs people in, and the login token decides whose data a request reads.

`Cognito` `API Gateway` `Lambda`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./serverless-auth-api/docs/images/architecture/architecture-dark.svg">
  <img src="./serverless-auth-api/docs/images/architecture/architecture-light.svg" alt="Architecture of Login and multi-tenant API: Signs people in, and the login token decides whose data a request reads." width="100%">
</picture>

**Good to know**

- The tenant ID comes from the checked login token, never from the request.
- It is also the main key of the table, so each query reads one tenant only.
- A user cannot change their own tenant after signing up.

[Open the project](./serverless-auth-api)

---

### Live streaming dashboard

A kitchen order screen that updates by itself as orders come in.

`Kinesis` `WebSocket API` `Lambda`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./realtime-streaming-dashboard/docs/assets/architectures/architecture-dark.svg">
  <img src="./realtime-streaming-dashboard/docs/assets/architectures/architecture-light.svg" alt="Architecture of Live streaming dashboard: A kitchen order screen that updates by itself as orders come in." width="100%">
</picture>

**Good to know**

- Screens get new orders through a WebSocket, so they do not keep asking the server.
- A screen that loses its connection tries again after 3 seconds.
- Closed screens are removed from the list by themselves.

[Open the project](./realtime-streaming-dashboard)

---

### AI document summarizer

Reads an uploaded document and writes a summary of it.

`Textract` `Bedrock` `Lambda`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./ai-document-summarizer/docs/images/architectures/architecture-dark.svg">
  <img src="./ai-document-summarizer/docs/images/architectures/architecture-light.svg" alt="Architecture of AI document summarizer: Reads an uploaded document and writes a summary of it." width="100%">
</picture>

**Good to know**

- It accepts PDF and text files. Only PDFs go through Textract.
- The upload itself starts the work, so nothing runs while it waits.
- The Bedrock model is a setting, so you can change it without touching the code.

[Open the project](./ai-document-summarizer)

---

### URL shortener

A small serverless app, and the easiest one to start with.

`API Gateway` `Lambda` `DynamoDB`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./serverless-url-shortener/docs/images/architecture/architecture-dark.svg">
  <img src="./serverless-url-shortener/docs/images/architecture/architecture-light.svg" alt="Architecture of URL shortener: A small serverless app, and the easiest one to start with." width="100%">
</picture>

**Good to know**

- One Lambda makes the short link, and another one opens it.
- The web page sits in a private bucket behind CloudFront and WAF.

[Open the project](./serverless-url-shortener)

---

## Hosting and compliance

### Three-tier app

A web app behind a load balancer that adds and removes servers by itself.

`ALB` `Auto Scaling` `EC2`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./3tier-ha-app/docs/images/architecture/architecture-dark.svg">
  <img src="./3tier-ha-app/docs/images/architecture/architecture-light.svg" alt="Architecture of Three-tier app: A web app behind a load balancer that adds and removes servers by itself." width="100%">
</picture>

**Good to know**

- The servers sit in private subnets in two zones. Only the load balancer is public.
- The group runs 1 to 3 servers and aims for 60% CPU.

[Open the project](./3tier-ha-app)

---

### Drift detection

Spots a setting that was changed by hand, and puts it back.

`Config` `EventBridge` `Lambda`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./infra-drift-detection/docs/images/architectures/architecture-dark.svg">
  <img src="./infra-drift-detection/docs/images/architectures/architecture-light.svg" alt="Architecture of Drift detection: Spots a setting that was changed by hand, and puts it back." width="100%">
</picture>

**Good to know**

- It checks four rules: bucket versioning, public buckets, open SSH and root account MFA.
- The first three are fixed automatically. Root MFA needs a person, so it only sends an email.

[Open the project](./infra-drift-detection)

---

### Secure static hosting

A private bucket served through a CDN, with a firewall in front.

`S3` `CloudFront` `WAF`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./secure-static-hosting/docs/images/architecture/architecture-dark.svg">
  <img src="./secure-static-hosting/docs/images/architecture/architecture-light.svg" alt="Architecture of Secure static hosting: A private bucket served through a CDN, with a firewall in front." width="100%">
</picture>

**Good to know**

- The bucket blocks all public access and answers only CloudFront.
- HTTP visitors are sent to HTTPS.
- WAF uses rules managed by AWS.

[Open the project](./secure-static-hosting)

---

## Containers and delivery

### ECS pipeline

Builds a container and rolls it out on every push.

`CodePipeline` `CodeBuild` `ECS`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./ecs-cicd-pipeline/docs/assets/architecture/architecture-dark.svg">
  <img src="./ecs-cicd-pipeline/docs/assets/architecture/architecture-light.svg" alt="Architecture of ECS pipeline: Builds a container and rolls it out on every push." width="100%">
</picture>

**Good to know**

- The tasks have no public address. They reach ECR through private VPC endpoints.
- The new version starts before the old one stops.

[Open the project](./ecs-cicd-pipeline)

---

### Terraform with GitHub Actions

Runs infrastructure changes from GitHub, with no long-lived AWS keys.

`GitHub Actions` `OIDC` `Terraform`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./terraform-github-actions-deploy/assets/architecture/architecture-dark.svg">
  <img src="./terraform-github-actions-deploy/assets/architecture/architecture-light.svg" alt="Architecture of Terraform with GitHub Actions: Runs infrastructure changes from GitHub, with no long-lived AWS keys." width="100%">
</picture>

**Good to know**

- Infrastructure and app have separate workflows, so an app release does not change the infrastructure.
- The Terraform state is kept in S3, with a lock so two runs cannot clash.
- You start the workflows by hand. A third one removes everything.

[Open the project](./terraform-github-actions-deploy)

---

### EKS on Fargate

Runs Kubernetes apps without managing any servers.

`EKS` `Fargate` `ALB`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./eks-fargate-deployment/images/architecture/architecture-dark.svg">
  <img src="./eks-fargate-deployment/images/architecture/architecture-light.svg" alt="Architecture of EKS on Fargate: Runs Kubernetes apps without managing any servers." width="100%">
</picture>

**Good to know**

- Every pod runs on Fargate, so there are no nodes to update.
- A line in the Ingress is enough to get a public load balancer.
- The sample app is the 2048 game.

[Open the project](./eks-fargate-deployment)
