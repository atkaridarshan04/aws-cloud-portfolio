# ☸️ EKS Fargate Deployment

*Serverless Kubernetes with EKS Fargate and Application Load Balancer*

---

## 🧩 Problem Statement

Running Kubernetes on AWS traditionally means managing EC2 worker nodes as well as the cluster itself:

- **Node management is its own job** — provisioning, patching, right-sizing, and scaling EC2 nodes on top of already managing Kubernetes
- **Idle capacity costs money** — worker nodes sit there billing even when pods aren't using the full node
- **Exposing pods securely takes wiring** — routing external traffic to the right pods, over HTTPS, with proper access control, needs an ingress controller wired into IAM correctly
- **Pod-level AWS access is easy to get wrong** — without IRSA, pods either share the node's IAM role (too broad) or need static credentials (worse)

**The solution:** run pods on **Fargate** so there are no EC2 nodes to manage — Fargate provisions exactly the compute each pod needs. Use the **ALB Ingress Controller** to translate Kubernetes Ingress resources into a real Application Load Balancer, and use **OIDC + IRSA** so the controller (and any pod) gets scoped IAM permissions without touching node-level credentials.

---

## 🎯 What We're Building

A serverless Kubernetes deployment where:

1. An **EKS cluster** runs with a **Fargate profile** — pods are scheduled directly on Fargate, no EC2 worker nodes to provision
2. The sample app (2048 game) deploys into a dedicated namespace (`game-2048`) linked to that Fargate profile
3. An **OIDC provider** is associated with the cluster, enabling **IRSA** — IAM roles scoped to Kubernetes service accounts
4. The **ALB Ingress Controller** (installed via Helm) watches for Ingress resources and provisions a real **Application Load Balancer**
5. The app becomes reachable via the **ALB's DNS name**, with optional custom domain support

---

## 🏗️ Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./images/architecture/architecture-dark.svg">
  <img src="./images/architecture/architecture-light.svg" alt="Architecture: Kubernetes with no servers to look after">
</picture>

[Open the diagram in full size](./images/architecture/architecture-full.png)

---

## ✅ How Our Solution Solves the Problem

| Problem | Our Solution |
|---------|-------------|
| Managing EC2 worker nodes | Fargate runs pods directly — no nodes to provision, patch, or scale |
| Paying for idle node capacity | Fargate bills per-pod resource usage, not per always-on node |
| Wiring external traffic to pods securely | ALB Ingress Controller provisions and manages the ALB from Kubernetes Ingress resources |
| Pods needing broad or static AWS credentials | OIDC + IRSA gives the controller (and any pod) a scoped IAM role, no long-lived credentials |

---

## ☁️ AWS Services Used

| Service | Role |
|---------|------|
| **Amazon EKS** | Managed Kubernetes control plane |
| **AWS Fargate** | Serverless compute for pods — no EC2 worker nodes |
| **Application Load Balancer** | Public entry point, provisioned by the ALB Ingress Controller |
| **IAM + OIDC (IRSA)** | Scoped, pod-level IAM permissions without node-wide credentials |
| **Amazon ECR / Kubernetes Ingress** | Ingress resources drive ALB provisioning via the controller |

---

## How It Works

1. **EKS with Fargate**: A serverless Kubernetes cluster is created where pods run on Fargate, removing the need to manage EC2 nodes.

2. **App Deployment**: The 2048 game app is deployed to a specific namespace (`game-2048`) that's linked to a Fargate profile.

3. **OIDC & IAM**: An IAM role is created and linked via OIDC to securely allow the ALB Ingress Controller to manage AWS resources.

4. **ALB Ingress Controller**: The controller watches for Ingress resources and provisions an ALB to route traffic to the app.

5. **Access via ALB**: The application becomes accessible through the ALB's DNS endpoint, with optional custom domain support.

---

## Prerequisites

Ensure the following tools are installed and configured:

- **AWS CLI**: Download and configure the AWS CLI from [here](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).

  After installation, configure it with your AWS credentials:

  ```bash
  aws configure
  ```

- **eksctl**: Install eksctl using the following command:

  ```bash
  curl -LO https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_Linux_amd64.tar.gz
  tar -xzf eksctl_Linux_amd64.tar.gz
  sudo mv eksctl /usr/local/bin
  ```

- **kubectl**: Install kubectl using the following command:

  ```bash
  curl -LO "https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl"
  chmod +x ./kubectl
  sudo mv ./kubectl /usr/local/bin/kubectl
  ```

- **Helm**: Install Helm to deploy the ALB Ingress Controller:

  ```bash
  curl https://get.helm.sh/helm-v3.7.0-linux-amd64.tar.gz | tar xz
  mv linux-amd64/helm /usr/local/bin/helm
  ```

  Verify each tool installation:
  ```bash
  eksctl version
  kubectl version --client
  aws --version
  helm version
  ```

   ![version](./images/eks/versions.png)

## Steps

### 1. Set Up an EKS Cluster

Create an EKS cluster using `eksctl`. In this example, we are creating a Fargate-enabled cluster:

```bash
eksctl create cluster \
    --name demo-cluster \
    --region ap-south-1 \
    --fargate
```
![eks](./images/eks/eks.png)

After the cluster is created, update your kubeconfig to interact with it:

```bash
aws eks update-kubeconfig --name demo-cluster --region ap-south-1
```
![kubeconfig](./images/eks/kubeconfig.png)

---

### 2. Create a Fargate Profile

To run pods on AWS Fargate, create a Fargate profile for your application. Here, we use the namespace `game-2048`:

```bash
eksctl create fargateprofile \
    --cluster demo-cluster \
    --region ap-south-1 \
    --name alb-sample-app \
    --namespace game-2048
```

![farget-1](./images/testing/farget-1.png)
![farget-2](./images/testing/farget-2.png)

---

### 3. Deploy the Application

Deploy your application on the EKS cluster. The example below uses a Kubernetes YAML file to deploy the 2048 game:

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/examples/2048/2048_full.yaml
```
![deployment](./images/testing/deployment.png)

---

### 4. Configure OIDC Connector

To enable Kubernetes service accounts to access AWS resources, configure an OIDC provider for your EKS cluster:

Associate the iam-oidc-provider, run the following command:

   ```bash
   eksctl utils associate-iam-oidc-provider \
       --region ap-south-1 \
       --cluster demo-cluster \
       --approve
   ```
![oidc](./images/eks/oidc.png)

---

### 5. Configure ALB Ingress Controller

The ALB Ingress Controller enables you to manage Application Load Balancers for your ingress resources.

#### Step-by-Step ALB Configuration:

1. **Create an IAM Policy for the ALB Ingress Controller**

   Download the policy document from AWS:

   ```bash
   curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.11.0/docs/install/iam_policy.json
   ```

   Create the IAM policy:

   ```bash
   aws iam create-policy \
       --policy-name AWSLoadBalancerControllerIAMPolicy \
       --policy-document file://iam_policy.json
   ```

   ![alb-1](./images/alb/alb-1.png)

2. **Create a Kubernetes Service Account with IAM Role**

   Create a Kubernetes service account and associate it with the IAM policy:

   ```bash
    eksctl create iamserviceaccount \
    --cluster=<cluster-name> \
    --namespace=kube-system \
    --name=aws-load-balancer-controller \
    --role-name AmazonEKSLoadBalancerControllerRole \
    --attach-policy-arn=arn:aws:iam::<aws-account-id>:policy/AWSLoadBalancerControllerIAMPolicy \
    --approve
   ```

   ![alb-2](./images/alb/alb-2.png)

3. **Deploy ALB Ingress Controller**

   Add the Helm repository for the ALB Ingress Controller:

   ```bash
   helm repo add eks https://aws.github.io/eks-charts
   helm repo update
   ```

   ![alb-5](./images/alb/alb-5.png)

   Install the ALB Ingress Controller:

   ```bash
    helm install aws-load-balancer-controller eks/aws-load-balancer-controller -n kube-system \
    --set clusterName=<your-cluster-name> \
    --set serviceAccount.create=false \
    --set serviceAccount.name=aws-load-balancer-controller \
    --set region=<region> \
    --set vpcId=<your-vpc-id>
   ```

   ![alb-4](./images/alb/alb-4.png)

   Verify that the deployments are running.
   ```bash
   kubectl get deployment -n kube-system aws-load-balancer-controller
   ```

   ![alb-5](./images/alb/alb-5.png)
   ![alb-6](./images/alb/alb-6.png)

---

### 5. Access the Application via ALB

After deploying the ALB Ingress Controller and configuring ingress, verify the ALB:

1. Retrieve the public DNS name of the ALB:

   ```bash
   kubectl get ingress -n game-2048
   ```

   ![ingress](./images/testing/ingress.png)
   You can access your application by navigating to this URL in a browser.

   ![final](./images/testing/final.png)

2. **(Optional)**: Set up a custom domain by configuring DNS settings in Route53 or your DNS provider. Update the Ingress resource to use your custom domain under the `host` field.

---

### 6. Delete the Cluster

To clean up resources, delete the EKS cluster:

```bash
eksctl delete cluster --name demo-cluster --region ap-south-1
```

---

## 🚀 Terraform Deployment

Prefer IaC? Follow [docs/terraform.md](./docs/terraform.md) to provision the full stack with Terraform and deploy the app with `helm` + `kubectl`.

---
