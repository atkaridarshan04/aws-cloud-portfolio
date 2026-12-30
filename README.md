# AWS Cloud Portfolio

17 AWS projects, from a small serverless app to full EC2, ECS and EKS platforms. All of them are built with Terraform, and each has its own guide.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/overview-dark.svg">
  <img src="./assets/overview-light.svg" alt="How the AWS builds fit together: users come in through Route 53, WAF and CloudFront, the app runs as functions, containers or servers, and the data stays in managed services" width="100%">
</picture>

Each project uses some of these parts. [Open the diagram in full size](./assets/overview-full.png), or [see the diagram of every project](./PROJECTS.md).

## Platforms

The larger projects. Each one has its own repository.

| Project | What it does | Main services |
|---|---|---|
| [EC2 platform](https://github.com/atkaridarshan04/terraform-aws-ec2-platform) | A web app on servers in two zones. Broken servers are replaced, and more start when it is busy. | EC2, Auto Scaling, RDS, EFS, WAF |
| [ECS platform](https://github.com/atkaridarshan04/terraform-aws-container-platform) | Containers in two zones, behind HTTPS and a firewall. More start when the load goes up. | ECS Fargate, ECR, RDS, WAF |
| [EKS platform](https://github.com/atkaridarshan04/terraform-aws-kubernetes-platform) | A Kubernetes cluster in two zones, with one way in and certificates that renew themselves. | EKS, Envoy Gateway, cert-manager |
| [ClusterPilot](https://github.com/atkaridarshan04/clusterpilot) | An EKS platform with an AI agent that answers questions about the live cluster. | EKS, Argo CD, MCP, CloudWatch |
| [GitHub runners on Spot](https://github.com/atkaridarshan04/aws-github-runners) | Every CI job gets a fresh, cheap server that is gone when the job ends. | EC2 Spot, Packer, GitHub Actions |
| [Database passwords on EKS](https://github.com/atkaridarshan04/eks-rds-credential-patterns) | Changes the database password without touching the app, and never stores it in Terraform state. | EKS, RDS, Secrets Manager |

## Serverless and AI

| Project | What it does | Main services |
|---|---|---|
| [Order pipeline](./event-driven-order-pipeline) | Orders fan out to separate queues, so one failure does not stop the rest. | SNS, SQS, Lambda, SES |
| [Login and multi-tenant API](./serverless-auth-api) | Signs people in, and the login token decides whose data a request reads. | Cognito, API Gateway, Lambda |
| [Live streaming dashboard](./realtime-streaming-dashboard) | A kitchen order screen that updates by itself as orders come in. | Kinesis, WebSocket API, Lambda |
| [AI document summarizer](./ai-document-summarizer) | Reads an uploaded document and writes a summary of it. | Textract, Bedrock, Lambda |
| [URL shortener](./serverless-url-shortener) | A small serverless app, and the easiest one to start with. | API Gateway, Lambda, DynamoDB |

## Hosting and compliance

| Project | What it does | Main services |
|---|---|---|
| [Three-tier app](./3tier-ha-app) | A web app behind a load balancer that adds and removes servers by itself. | ALB, Auto Scaling, EC2 |
| [Drift detection](./infra-drift-detection) | Spots a setting that was changed by hand, and puts it back. | Config, EventBridge, Lambda |
| [Secure static hosting](./secure-static-hosting) | A private bucket served through a CDN, with a firewall in front. | S3, CloudFront, WAF |

## Containers and delivery

| Project | What it does | Main services |
|---|---|---|
| [ECS pipeline](./ecs-cicd-pipeline) | Builds a container and rolls it out on every push. | CodePipeline, CodeBuild, ECS |
| [Terraform with GitHub Actions](./terraform-github-actions-deploy) | Runs infrastructure changes from GitHub, with no long-lived AWS keys. | GitHub Actions, OIDC, Terraform |
| [EKS on Fargate](./eks-fargate-deployment) | Runs Kubernetes apps without managing any servers. | EKS, Fargate, ALB |

## Where to start

- **New to AWS:** the [URL shortener](./serverless-url-shortener) or [secure static hosting](./secure-static-hosting).
- **Looking for a full setup:** the [EC2](https://github.com/atkaridarshan04/terraform-aws-ec2-platform), [ECS](https://github.com/atkaridarshan04/terraform-aws-container-platform) or [EKS](https://github.com/atkaridarshan04/terraform-aws-kubernetes-platform) platform.

These projects create real AWS resources that cost money. Remove them with `terraform destroy` when you are done.

## License

[MIT](LICENSE)
