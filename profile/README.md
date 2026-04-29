# FinBank Banking Platform

> A production-grade banking application demonstrating end-to-end DevOps practices — from infrastructure provisioning to GitOps deployment across multiple environments on AWS.

---

## What is FinBank?

FinBank is a full-stack banking platform built to demonstrate **real-world DevOps engineering** at MNC scale. It's not a toy project — it implements the same patterns used by companies like Hexaware, TCS, and Infosys for deploying and managing production applications.

### The Application
- **User management** — Registration, authentication, KYC verification
- **Account operations** — Savings, Current, Fixed Deposit account management
- **Fund transfers** — NEFT, RTGS, IMPS, UPI with transaction tracking
- **Analytics** — Real-time dashboards for registrations, transfers, and account activity

### The DevOps
- **Infrastructure as Code** — AWS resources provisioned entirely through Terraform
- **CI/CD** — Jenkins pipelines with 6 stages (build, test, scan, push, deploy)
- **GitOps** — ArgoCD auto-syncs from Git to Kubernetes across dev, staging, and prod
- **Secrets Management** — Zero secrets in Git, ESO + IRSA + AWS Secrets Manager
- **Production Hardening** — HPA auto-scaling, PDB for availability, ResourceQuotas

---

## Repositories

| Repository | Description | Tech |
|-----------|-------------|------|
| [**Infra_FinBank**](https://github.com/IndiaFinBank/Infra_FinBank) | Terraform, Helm charts, Jenkinsfiles, Ingress configs | Terraform, Helm, Jenkins |
| [**FinBank-backend**](https://github.com/IndiaFinBank/FinBank-backend) | Core banking REST API (18 endpoints) | Spring Boot, Java 17 |
| [**FinBank-frontend**](https://github.com/IndiaFinBank/FinBank-frontend) | Web application UI | React 18, Vite |
| [**FinBank-analytics**](https://github.com/IndiaFinBank/FinBank-analytics) | Real-time analytics microservice | FastAPI, Python 3.11 |

> Start with [**Infra_FinBank**](https://github.com/IndiaFinBank/Infra_FinBank) — it's the DevOps heart of the project with the complete architecture, deployment guide, and CI/CD documentation.

---

## Architecture at a Glance

```
Developer → Git Push → Jenkins CI/CD → ECR → ArgoCD GitOps → EKS Cluster
                                                                  │
                                              ┌───────────────────┼───────────────────┐
                                              │                   │                   │
                                          Dev (ALB)         Staging (ALB)        Prod (ALB)
                                              │                   │                   │
                                          finsecure_db    finbank_staging_db   finbank_prod_db
```

**AWS Services Used:** EKS, RDS MySQL, ECR, ElastiCache Redis, ALB, S3, DynamoDB, Secrets Manager, IAM (IRSA/OIDC)

---

## Built By

**Anshu** — DevOps Engineer transitioning from tech support to infrastructure engineering.  
This project documents the complete journey from zero to production-grade DevOps.

GitHub: [@anshujee](https://github.com/anshujee) | YouTube: [DevOps Jee](https://youtube.com/@DevOpsJee)
