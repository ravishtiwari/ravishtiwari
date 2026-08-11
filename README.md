
<div align="center">

# Ravish Tiwari

**Solutions Architect** · Cloud · DevOps / DevSecOps · MLOps

*Analyze the problem first. Then pick the tool.*

<!-- [![Résumé](https://img.shields.io/badge/Résumé-PDF-E95420?style=for-the-badge&logoColor=white)]() -->
[![Medium](https://img.shields.io/badge/Writing-Medium-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@ravishtiwari)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-326CE5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ravishtiwari)
[![Email](https://img.shields.io/badge/Email-Reach_out-F8C200?style=for-the-badge&logoColor=000000&logo=maildotru&logoColor=white)](mailto:ravishktiwari@hotmail.com)

</div>

---

AWS Certified Solutions Architect and DevOps Architect with **15+ years in IT**, building production cloud systems for clients across Europe and the US. I work end to end, from PreSales and architecture through delivery and operations, across **AWS, GCP, Azure, and Azure Stack**, with deep recent focus on **GenAI / LLMOps** infrastructure. A genuine polyglot who treats **cost and reliability as first-class design constraints**, and chooses the tool that fits the problem rather than forcing a familiar stack onto it.

<!-- > **Colour theme:** Material Design 3 dark — Ubuntu orange `#E95420` (primary) · Kubernetes blue `#326CE5` (secondary) · Tux yellow `#F8C200` (tertiary) · Ubuntu/Podman purple-dark surface `#120A1E`
-->
```text
ROLE      Solutions / DevOps / MLOps Architect
BASE      India - remote-first
CLOUDS    AWS, GCP, Azure
STACK     Python, Go, PHP, Node.js, Ruby on Rails, Angular
FOCUS     GenAI / LLMOps /MLOps, IaC, Serverless, Kubernetes
CERTS     AWS CSA, AWS CDA, CKA, Azure AZ-301, Zend ZCE
```

---

## 🏛  Solutions Architecture

> Architecture is the set of decisions that are expensive to reverse. I make them deliberately, with cost and reliability weighed up front.

- **400M-document serverless re-architecture** — re-platformed a high-GPU SageMaker Elasticsearch seeding workload onto AWS Lambda, delivered the whole pipeline as Terraform IaC, and mentored data scientists in moving notebooks to Lambda. **Seeded 400M+ searchable documents in under 30 minutes (was ~6 hours), at 2,000+ Lambda concurrency.**
- **Multi-account / multi-project landing zones** — organization-scale account (AWS) and project (GCP) architecture as the foundation for workloads and guardrails.
- **Multi-tenant SaaS platform** — re-architected a Node.js / React product so one deployment serves many customers at a fraction of the cost, with the UI decoupled to S3 + CDN. PreSales through to customer deployment.
- **Monolith to serverless / microservices migration** — UI to static S3, REST platform to API Gateway, partner APIs to Lambda, partner auth to Amazon Cognito, decoupled piece by piece.
- **PreSales solutioning** — translated customer pain points, constraints, and feasibility into custom multi-cloud solutions across AWS, GCP, Azure, and Azure Stack.

## ☁️  Cloud & MLOps

> Multi-cloud here means training on TPUs in one cloud and serving on GPUs in another, because that is what the workload and the bill demanded.

- **LLM inference at scale** — multi-GPU Llama2-based serving on GKE with vLLM and FastAPI on A100 / L4 GPUs, GPU autoscaling via KubeRay.
- **Generative media** — SDXL text-to-image inference on GKE (JAX pipeline on Cloud TPU + L4 GPUs); large image models hosted on Cloud TPU v5e.
- **Gemma3 LoRA on Vertex AI** — fine-tuned model inference; fine-tuned Llama2-based models on custom datasets with ML teams.
- **Multi-cloud ML training** — PyTorch / TensorFlow on SageMaker, EC2 Deep-Learning VMs, GCP Compute and TPU v3; automated provisioning and **training cost tracking for ROI**.
- **MLOps lifecycle** — training-to-inference pipelines across AWS and GCP, with experiment tracking (Weights & Biases) on Kubernetes.
- **Cloud Management Platform** — multi-tenant SaaS on AWS for FinOps visibility; event-driven architecture (Lambda, SQS, DynamoDB) with Terraform IaC, tracking cost and usage across teams.
- **Serverless ML APIs** — served pickle models as Lambda REST APIs with on-demand loading, and made Python apps AWS IAM role-aware.

## 🔁  DevOps & DevSecOps

> A pipeline should make the secure, repeatable path the easy one. Security gates and IaC belong inside the build, not in a checklist bolted on after it.

- **Enterprise DevSecOps pipeline** — declarative Jenkinsfile on Azure with Ansible deployments and **SonarQube, Nexus IQ, HP Fortify, and HP WebInspect** gates; artifacts to Nexus and a Docker registry, deploying to AKS.
- **HA Kubernetes on Azure** — kubeadm-bootstrapped HA cluster with an external etcd cluster, HPA autoscaling, and Prometheus / Grafana monitoring.
- **Org-wide Terraform module factory** — naming / tagging factory for enforcement, a network factory, Go-based unit tests, per-module docs, and AWS / GCP boilerplates to drive **IaC adoption at scale**.
- **Event-driven scheduled jobs** — CloudWatch + SNS + SQS + Lambda + DynamoDB, with CloudWatch alarms wired to Slack via Lambda.
- **Dockerized services on ECS** — Bitbucket to Jenkins to ECR CI/CD with automated deployments, as part of broader app modernization.

## ⌨️  Development

> A polyglot toolbox (Go, Python, Node, Rails, PHP) means the language is a choice that fits the problem, not a constraint I carry into it.

- **Hybrid mobile app** — iOS / Android application **featured in Time Magazine's 2017 list**, API on AWS, deployment automation via Jenkins and Fastlane.
- **FullBridge platform** — Technical Lead for a Ruby on Rails web application, owning architecture and delivery with the engineering team.
- **Open API platform for partners** — AWS API Gateway + Lambda REST with CodePipeline CI/CD, lowering customer AWS spend.
- **Reporting & background jobs** — reading-list conversion platform with notification-driven report delivery and customizable background-job workers.

---

## 🧰  Tech Toolbox

**Cloud Platforms**

<img src="badges/badge_aws.svg" height="40" alt="AWS" /> <img src="badges/badge_gcp.svg" height="40" alt="Google Cloud" /> <img src="badges/badge_azure.svg" height="40" alt="Azure" />

**AI / ML & GenAI**

<img src="badges/badge_vertex_ai.svg" height="40" alt="Vertex AI" /> <img src="badges/badge_sagemaker.svg" height="40" alt="SageMaker" /> <img src="badges/badge_pytorch.svg" height="40" alt="PyTorch" /> <img src="badges/badge_tensorflow.svg" height="40" alt="TensorFlow" /> <img src="badges/badge_vllm.svg" height="40" alt="vLLM" /> <img src="badges/badge_wandb.svg" height="40" alt="Weights and Biases" />

**Inferencing Platforms**

`RayServe` · `KubeRay` · `KServe` · `TGI` · `vLLM` · `SGLang`

**MLOps & Observability**

`LangFuse` · `Evidently` · `Weights & Biases` · `NVIDIA NeMo`

**Containers & Orchestration**

<img src="badges/badge_kubernetes.svg" height="40" alt="Kubernetes" /> <img src="badges/badge_docker.svg" height="40" alt="Docker" />

**IaC & Automation**

<img src="badges/badge_terraform.svg" height="40" alt="Terraform" /> <img src="badges/badge_ansible.svg" height="40" alt="Ansible" />

**CI/CD**

<img src="badges/badge_jenkins.svg" height="40" alt="Jenkins" /> <img src="badges/badge_github_actions.svg" height="40" alt="GitHub Actions" />

**Languages & Frameworks**

<img src="badges/badge_go.svg" height="40" alt="Go" /> <img src="badges/badge_python.svg" height="40" alt="Python" /> <img src="badges/badge_nodejs.svg" height="40" alt="Node.js" /> <img src="badges/badge_rails.svg" height="40" alt="Ruby on Rails" /> <img src="badges/badge_php.svg" height="40" alt="PHP" />

**Serverless & APIs**

<img src="badges/badge_lambda.svg" height="40" alt="AWS Lambda" /> <img src="badges/badge_fastapi.svg" height="40" alt="FastAPI" />

**Monitoring & Security**

<img src="badges/badge_prometheus.svg" height="40" alt="Prometheus" /> <img src="badges/badge_grafana.svg" height="40" alt="Grafana" /> <img src="badges/badge_sonarqube.svg" height="40" alt="SonarQube" />

`Trivy` · `PaloAlto Prisma`

---

## ✍️  Recent Writing

Practitioner notes for engineers, where the argument is settled by measurement, not opinion.

| # | Article | Published |
|---|---------|-----------|
| 1 | [FastAPI vs Fiber: A Benchmark, Not an Opinion](https://ravishtiwari.medium.com/fastapi-vs-fiber-a-benchmark-not-opinion-da1848c6caae) | Jan 2026 |
| 2 | [Optimise Docker Images: From GBs to MBs](https://ravishtiwari.medium.com/optimise-docker-images-from-gbs-to-mbs-4645ccea6be6) | Sep 2025 |
| 3 | [Is GenAI Taking Our Jobs? A Reality Check](https://ravishtiwari.medium.com/is-genai-going-to-take-our-jobs-2996874a345a) | Apr 2025 |
| 4 | [Running Large Models in Production (Part 2)](https://ravishtiwari.medium.com/running-large-models-in-production-c56f77e9486d) | Nov 2024 |
| 5 | [Optimise Large Models in Production (Part 3)](https://ravishtiwari.medium.com/improve-large-model-inference-in-production-8e195e81de86) | Jul 2024 |

More on [medium.com/@ravishtiwari](https://medium.com/@ravishtiwari)

---

## 🎓  Certifications

| Certification | Issuer |
|---|---|
| Solutions Architect, Associate | AWS |
| Developer, Associate | AWS |
| Certified Kubernetes Administrator (CKA) | CNCF |
| AZ-301, Solutions Architect (Design) | Microsoft Azure |
| Certified PHP Engineer (ZCE) | Zend |

---

## 📬  Connect

- Email: [ravishktiwari@hotmail.com](mailto:ravishktiwari@hotmail.com)
- Medium: [medium.com/@ravishtiwari](https://medium.com/@ravishtiwari)
- LinkedIn: [linkedin.com/in/ravishtiwari](https://www.linkedin.com/in/ravishtiwari)
<!-- Site: [your-domain.com](https://your-domain.com) -->

  <!-- <div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=ravishtiwari&show_icons=true&hide_border=true&theme=tokyonight" height="160" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=ravishtiwari&layout=compact&hide_border=true&theme=tokyonight" height="160" />
  </div> -->