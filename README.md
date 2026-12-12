<!-- ═══════════════════════════ HEADER ═══════════════════════════ -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:232F3E,50:FF9900,100:232F3E&height=220&section=header&text=AWS%20Cloud%20Engineering&fontSize=48&fontColor=ffffff&fontAlignY=38&desc=Infrastructure%20%E2%80%A2%20DevSecOps%20%E2%80%A2%20AIOps&descAlignY=58&descSize=18&animation=fadeIn" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=800&color=FF9900&center=true&vCenter=true&width=600&lines=Designing+secure+cloud+infrastructure+%E2%98%81%EF%B8%8F;Automating+everything+with+IaC+%26+CI%2FCD+%E2%9A%99%EF%B8%8F;Scaling+containers+on+Kubernetes+%F0%9F%9A%80;Running+AI+in+production+%F0%9F%A4%96" alt="Typing SVG" />

<br/>

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=FF9900)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

![Modules](https://img.shields.io/badge/Modules-28-FF9900?style=flat-square)
![Capstones](https://img.shields.io/badge/Capstone_Projects-4-232F3E?style=flat-square)
![Status](https://img.shields.io/badge/Status-In_Progress-success?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/bvssinfra1999/aws-cloud-engineering?style=flat-square&color=blue)

</div>

---

## 💡 About

<table>
<tr>
<td width="60%">

A hands-on, production-minded journey through **AWS cloud engineering**, from the first IAM user all the way to **Kubernetes, GitOps, and AI-powered operations**.

Every module answers three questions:

> 🧱 **What** was built: architecture & components
> 🧠 **Why** it was built that way: design decisions & trade-offs
> 🛠️ **How** to rebuild it: step-by-step commands, code & configs

Built with an **infra-first** mindset, so anyone can learn from it and engineers can trust it.

</td>
<td width="40%" align="center">

🔐 **Secure** by default
⚙️ **Automated** with IaC
📦 **Containerized** & orchestrated
📈 **Observable** & scalable
🤖 **AI-ready** infrastructure

</td>
</tr>
</table>

---

## 🧭 Journey at a Glance

```mermaid
flowchart LR
    A["☁️ AWS Core<br/>IAM · EC2 · VPC · S3 · RDS"] --> B["🔐 Security<br/>KMS · WAF · CloudTrail"]
    B --> C["⚙️ IaC<br/>CloudFormation · Terraform"]
    C --> D["📦 Containers<br/>Docker · ECR · ECS"]
    D --> E["☸️ Kubernetes<br/>EKS · Helm · Autoscaling"]
    E --> F["🔁 CI/CD & GitOps<br/>GitHub Actions · ArgoCD"]
    F --> G["🤖 AIOps<br/>RAG · MCP · AI Agents"]
    G --> H["🏆 Capstones"]

    style A fill:#232F3E,stroke:#FF9900,color:#fff
    style B fill:#232F3E,stroke:#FF9900,color:#fff
    style C fill:#7B42BC,stroke:#fff,color:#fff
    style D fill:#2496ED,stroke:#fff,color:#fff
    style E fill:#326CE5,stroke:#fff,color:#fff
    style F fill:#EF7B4D,stroke:#fff,color:#fff
    style G fill:#10B981,stroke:#fff,color:#fff
    style H fill:#FF9900,stroke:#232F3E,color:#232F3E
```

---

## 🗺️ Roadmap

> **Legend:** ⬜ Not started &nbsp;·&nbsp; 🟨 In progress &nbsp;·&nbsp; ✅ Completed

<details open>
<summary><h3>☁️ Phase 1: AWS Core Infrastructure</h3></summary>

| # | Module | What You'll Find | Status |
|:-:|--------|------------------|:------:|
| 01 | 🌍 [AWS Fundamentals](./01-aws-fundamentals) | Global infrastructure, account setup, root MFA, Free Tier | ⬜ |
| 02 | 💰 [Cost Monitoring](./02-cost-monitoring) | Budgets, Cost Explorer, Pricing Calculator | ⬜ |
| 03 | 🔑 [IAM](./03-iam) | Users, groups, roles, MFA, custom policies | ⬜ |
| 04 | 🐧 [Linux](./04-linux) | Commands, permissions, packages, Nginx/Apache | ⬜ |
| 05 | 🖥️ [Compute](./05-compute) | EC2, EBS, AMIs, CloudWatch, EventBridge, EFS | ⬜ |
| 06 | 🧰 [Systems Manager](./06-systems-manager) | Session Manager, Run Command, Parameter Store | ⬜ |
| 07 | ⚖️ [Load Balancing & Auto Scaling](./07-elb-asg) | ALB, NLB, target groups, scaling policies | ⬜ |
| 08 | 🌐 [Route 53](./08-route53) | DNS, routing policies, ACM, SSL | ⬜ |
| 09 | 🪣 [S3 Storage](./09-s3) | Versioning, lifecycle, replication, encryption | ⬜ |
| 10 | 🕸️ [VPC Networking](./10-vpc) | Subnets, NAT, peering, endpoints, Transit Gateway | ⬜ |
| 11 | 🗄️ [Databases](./11-databases) | RDS, Multi-AZ, read replicas, DynamoDB, caching | ⬜ |
| 12 | 🚚 [Migration](./12-migration) | AWS Database Migration Service | ⬜ |
| 13 | 🛡️ [Security Services](./13-security) | CloudTrail, Config, KMS, WAF, Shield, Secrets Manager | ⬜ |
| 14 | ⚡ [Serverless](./14-serverless) | Lambda, API Gateway, SNS, SQS, Cognito | ⬜ |
| 15 | 📜 [CloudFormation](./15-cloudformation) | Templates, parameters, nested stacks | ⬜ |
| 16 | 🏢 [Multi-Account](./16-organizations) | AWS Organizations, IAM Identity Center | ⬜ |

</details>

<details open>
<summary><h3>🔐 Phase 2: DevSecOps</h3></summary>

| # | Module | What You'll Find | Status |
|:-:|--------|------------------|:------:|
| 17 | 🔄 [DevOps Foundations](./17-devops-intro) | SDLC, Agile, DevOps lifecycle | ⬜ |
| 18 | 🌿 [Git & GitHub](./18-git-github) | Branching, merging, webhooks | ⬜ |
| 19 | 🏗️ [Terraform](./19-terraform) | State, modules, variables, drift, policy as code | ⬜ |
| 20 | 🐳 [Docker](./20-docker) | Dockerfiles, multi-stage builds, networking, Compose | ⬜ |
| 21 | 📦 [ECR](./21-ecr) | Registries, Trivy & Docker Scout image scanning | ⬜ |
| 22 | 🚢 [ECS](./22-ecs) | Tasks, services, ALB integration, deployments | ⬜ |
| 23 | ☸️ [Kubernetes on EKS](./23-eks) | Helm, ingress, HPA/VPA, RBAC, Prometheus, Grafana | ⬜ |
| 24 | 🤖 [GitHub Actions](./24-github-actions) | Pipelines to EC2, ECR, ECS & EKS | ⬜ |
| 25 | 🐙 [GitOps with ArgoCD](./25-argocd) | ArgoCD, Argo Rollouts, progressive delivery | ⬜ |
| 26 | 🔧 [AWS DevOps Tools](./26-aws-devops-tools) | CodePipeline, CodeBuild, CodeDeploy | ⬜ |

</details>

<details open>
<summary><h3>🤖 Phase 3: AIOps & AI on AWS</h3></summary>

| # | Module | What You'll Find | Status |
|:-:|--------|------------------|:------:|
| 27 | 🧠 [AI on AWS](./27-ai-on-aws) | LLMs, RAG, MCP, prompt engineering, AI chatbot | ⬜ |
| 28 | 📊 [AIOps](./28-aiops) | AI log analysis, DevOps & FinOps agents | ⬜ |

</details>

<details open>
<summary><h3>🏆 Capstone Projects</h3></summary>

| Project | Architecture | Status |
|---------|--------------|:------:|
| 🏛️ [Monolithic App](./capstone-projects/01-monolithic) | EC2 · ALB · ASG · RDS · Route 53 | ⬜ |
| ⚡ [Serverless App](./capstone-projects/02-serverless) | Lambda · API Gateway · DynamoDB · S3 | ⬜ |
| 🧩 [Microservices I](./capstone-projects/03-microservices-1) | Docker · EKS · GitHub Actions · ArgoCD | ⬜ |
| 🧩 [Microservices II](./capstone-projects/04-microservices-2) | Terraform · EKS · Monitoring · DevSecOps | ⬜ |

</details>

---

## 🛠️ Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=aws,terraform,docker,kubernetes,githubactions,linux,bash,python,git,nginx,grafana,prometheus&perline=6" />

</div>

<br/>

| Category | Tools |
|----------|-------|
| ☁️ **Cloud** | AWS |
| 🏗️ **Infrastructure as Code** | Terraform · CloudFormation |
| 📦 **Containers** | Docker · ECR · ECS · EKS · Helm |
| 🔁 **CI/CD & GitOps** | GitHub Actions · ArgoCD · CodePipeline |
| 🛡️ **Security** | IAM · KMS · WAF · Trivy · SonarQube · OWASP |
| 📈 **Observability** | CloudWatch · Prometheus · Grafana |
| 🤖 **AI** | LLMs · RAG · MCP · AI Agents |

---

## 📂 Repository Structure

```text
aws-cloud-engineering/
│
├── 📁 01-aws-fundamentals/
├── 📁 02-cost-monitoring/
├── 📁 ...
├── 📁 28-aiops/
├── 🏆 capstone-projects/
├── 🖼️ diagrams/
└── 📄 README.md
```

<details>
<summary><b>📁 Inside every module</b></summary>

```text
XX-module-name/
├── 📄 README.md        →  Concepts, architecture & step-by-step guide
├── 💻 code/            →  Terraform, CloudFormation, scripts, manifests
└── 📸 screenshots/     →  Proof of work & console references
```

</details>

---

## 🚀 Getting Started

<details>
<summary><b>✅ Prerequisites</b></summary>

<br/>

- [x] [AWS account](https://aws.amazon.com/free/) with **root MFA** turned on
- [x] [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) installed & configured
- [x] [Terraform](https://developer.hashicorp.com/terraform/install)
- [x] [Docker](https://docs.docker.com/get-docker/)
- [x] [kubectl](https://kubernetes.io/docs/tasks/tools/)

</details>

```bash
git clone https://github.com/bvssinfra1999/aws-cloud-engineering.git
cd aws-cloud-engineering
```

> [!WARNING]
> Some modules create **billable AWS resources**. Set up a budget alert first (Module 02) and always **destroy resources** when you're done.

---

## 👤 Author

<div align="center">

### Babburi Venkata Siva Sai Vardhan

**AI Engineer & Forward Deployed Engineer** · *Infra at the core*

[![GitHub](https://img.shields.io/badge/GitHub-bvssinfra1999-181717?style=for-the-badge&logo=github)](https://github.com/bvssinfra1999)

<br/>

⭐ **If this repo helps you, consider giving it a star!** ⭐

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:232F3E,50:FF9900,100:232F3E&height=120&section=footer" width="100%"/>

</div>
