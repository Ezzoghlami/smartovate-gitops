# EKSMEDZ — GitOps Repository

> Production-grade GitOps configuration for a 7-microservice platform running on Amazon EKS, deployed and reconciled automatically by ArgoCD.

This repository is the **GitOps source of truth** for the EKSMEDZ project: every Helm chart, Kubernetes manifest and configuration file here is continuously synced onto the cluster by ArgoCD. Nothing in production is ever changed by hand — a `git push` is the only way to change the state of the platform.

📄 Built during a 2-month DevOps internship at [SMARTOVATE](https://smartovate.com). Full write-up (architecture, incidents, decisions) in the [internship report](#) *(add link here)*.

---

## 🏗️ Architecture

A cloud-native application composed of **7 Spring Boot microservices** (based on [Spring PetClinic](https://github.com/spring-petclinic/spring-petclinic-microservices)), deployed across **3 environments** (dev / staging / prod) on Amazon EKS:

| Service | Role |
|---|---|
| `config-server` | Centralized configuration (Spring Cloud Config) |
| `discovery-server` | Service discovery (Netflix Eureka) |
| `api-gateway` | Public entry point / routing |
| `customers-service` | Customer management |
| `vets-service` | Veterinarian management |
| `visits-service` | Visit management (deployed as an Argo Rollout — canary) |
| `admin-server` | Spring Boot Admin monitoring UI |
| `ai-incident-analyzer` | Self-hosted LLM (Ollama) service that generates root-cause incident analysis from Prometheus + Loki data |

## ⚙️ What's automated in this repo

- **GitOps deployment** — an ArgoCD `ApplicationSet` (matrix generator) deploys all 7 services across all 3 environments automatically (`applicationset-eksmedz.yaml`)
- **Multi-environment configuration** — per-service, per-environment Helm `values-{env}.yaml` files, with `ResourceQuota` / `LimitRange` per namespace (`namespaces/`)
- **Progressive delivery** — canary rollout strategy with automated, metrics-based rollback via Argo Rollouts
- **Service mesh** — Linkerd injection config for automatic mTLS between services (`linkerd/`)
- **Secrets management** — secrets pulled from AWS Secrets Manager via External Secrets Operator, never stored in Git (`cluster-secret-store.yaml`, `external-secret-db.yaml`)
- **Security** — Network Policies enforcing default-deny with explicit allow rules (`network-policies.yaml`), RBAC with Viewer/Developer/Admin profiles (`rbac.yaml`, `rbac-developer-role.yaml`)
- **HTTPS** — cert-manager + Let's Encrypt issuers for automated TLS certificates (`letsencrypt-*-issuer.yaml`)
- **Reliability** — scheduled Velero backups with disaster-recovery configuration (`velero/`)
- **Observability** — Prometheus, Grafana, Loki and CloudWatch Container Insights configuration (`monitoring/`)

## 🧰 Tech Stack

**Orchestration:** Amazon EKS, Kubernetes 1.31
**Packaging:** Helm 3
**GitOps:** ArgoCD (ApplicationSet)
**Progressive delivery:** Argo Rollouts
**Service mesh:** Linkerd
**Security:** External Secrets Operator, AWS Secrets Manager, Network Policies, RBAC
**Ingress / TLS:** ingress-nginx, cert-manager, Let's Encrypt
**Observability:** Prometheus, Grafana, Loki, CloudWatch Container Insights
**Backup / DR:** Velero
**AI:** Ollama (self-hosted LLM) for automated incident triage

> Infrastructure provisioning (VPC, EKS cluster, node groups, ECR) is managed separately as Terraform IaC.

## 📁 Repository Structure

```
smartovate-gitops/
├── admin-server/              # Helm chart (values.yaml, values-{env}.yaml, templates/)
├── api-gateway/
├── config-server/
├── customers-service/
├── discovery-server/
├── vets-service/
├── visits-service/            # deployed as a Rollout (canary)
├── ai-incident-analyzer/
├── namespaces/                # ResourceQuota / LimitRange per environment
├── monitoring/                # Prometheus / Grafana / Loki config
├── velero/                    # Backup schedules
├── linkerd/                   # Service mesh injection config
├── applicationset-eksmedz.yaml
├── network-policies.yaml
├── rbac.yaml / rbac-developer-role.yaml
├── cluster-secret-store.yaml / external-secret-db.yaml
└── letsencrypt-prod-issuer.yaml / letsencrypt-staging-issuer.yaml
```

## 🔄 GitOps Flow

```
git push → ArgoCD detects change → Sync → EKS cluster reconciled
```

Every environment (`eksmedz-dev`, `eksmedz-staging`, `eksmedz-prod`) is `Healthy` and `Synced` by default, with `selfHeal` enabled — any manual `kubectl` change is automatically reverted to match Git.

---

**Author:** Mohamed Ezzoghlami — DevOps / Cloud Engineering
Internship at SMARTOVATE (June–July 2026)
