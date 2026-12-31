# Smartovate GitOps

> GitOps repository for an Amazon EKS microservices platform, using Helm and Argo CD to describe application delivery and supporting platform capabilities.

<p align="center">
  <img alt="Amazon EKS" src="https://img.shields.io/badge/Amazon-EKS-FF9900?logo=amazoneks&logoColor=white">
  <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-1.31-326CE5?logo=kubernetes&logoColor=white">
  <img alt="Helm" src="https://img.shields.io/badge/Helm-3-0F1689?logo=helm&logoColor=white">
  <img alt="Argo CD" src="https://img.shields.io/badge/Argo_CD-ApplicationSet-EF7B4D?logo=argo&logoColor=white">
  <img alt="Linkerd" src="https://img.shields.io/badge/Linkerd-Service_Mesh-2BEDA7?logo=linkerd&logoColor=black">
  <img alt="AWS" src="https://img.shields.io/badge/AWS-Cloud-232F3E?logo=amazonaws&logoColor=white">
</p>

## Overview

Smartovate GitOps is the configuration repository for the EKSMEDZ microservices platform developed during a DevOps internship at [SMARTOVATE](https://smartovate.com).

It stores Helm charts and Kubernetes resources intended to describe application deployment, environment-specific configuration, progressive delivery, secrets integration, network controls, observability and backup scheduling on Amazon EKS.

This repository is the **desired-state configuration source** for the resources it manages. Actual cluster health, synchronization status, deployment success and production readiness must be verified against the target cluster; they cannot be inferred from Git files alone.

## Platform at a glance

| Capability | Repository implementation |
|---|---|
| Application workloads | Seven Spring Boot microservice Helm charts |
| Environments | dev, staging and prod values and namespace configuration |
| GitOps | Argo CD ApplicationSet with a matrix generator |
| Progressive delivery | Argo Rollouts canary template for visits-service |
| Service mesh | Linkerd configuration |
| Secrets integration | External Secrets Operator with AWS Secrets Manager |
| Workload isolation | Kubernetes NetworkPolicy manifests |
| Access control | Kubernetes RBAC manifests |
| Observability | Prometheus, Grafana, Loki and alert configuration |
| Backup | Velero values and scheduled backup manifest |
| AI incident analysis | Separate AI analyzer and Ollama Kubernetes manifests |

## Architecture

```mermaid
flowchart TB
    Git[Git repository: desired state]
    Argo[Argo CD ApplicationSet]
    Dev[eksmedz-dev]
    Stage[eksmedz-staging]
    Prod[eksmedz-prod]
    Services[Seven Helm-managed services]
    Rollouts[Argo Rollouts: visits canary]
    Mesh[Linkerd service mesh]
    Secrets[External Secrets Operator]
    AWS[AWS Secrets Manager]
    Obs[Prometheus / Grafana / Loki]
    Backup[Velero]

    Git --> Argo
    Argo --> Dev
    Argo --> Stage
    Argo --> Prod
    Dev --> Services
    Stage --> Services
    Prod --> Services
    Services --> Rollouts
    Services --> Mesh
    Secrets --> AWS
    Obs -. observes .-> Services
    Backup -. backs up configured resources .-> Services
```

The diagram is a logical overview of the repository's intended platform. It is not a live topology or proof that all components are installed and healthy.

## Application services

The ApplicationSet currently defines seven chart paths and combines them with three environment values, producing up to 21 Argo CD Applications when its prerequisites and reconciliation are satisfied.

| Service | Purpose |
|---|---|
| `config-server` | Centralized Spring configuration |
| `discovery-server` | Service discovery |
| `api-gateway` | API entry point and routing |
| `customers-service` | Customer domain service |
| `vets-service` | Veterinarian domain service |
| `visits-service` | Visit domain service; includes an Argo Rollout template |
| `admin-server` | Application administration and monitoring UI |

The AI incident analyzer is stored separately under `ai-incident-analyzer/` with its own deployment and Ollama StatefulSet manifests. It is not one of the seven chart paths in the current ApplicationSet.

## GitOps workflow

1. A change is proposed through a branch and pull request.
2. Reviewers inspect the manifests, environment values and security implications.
3. After merge, Argo CD observes the configured Git revision.
4. The ApplicationSet generates an Application for each service/environment combination.
5. Argo CD reconciles the desired manifests with the target cluster according to the configured sync policy.
6. For the visits service, the Rollout resource defines staged canary weights and an analysis template reference.

The ApplicationSet enables automated sync, pruning and self-healing. These settings describe controller behavior; they do not guarantee that every sync succeeds or that every environment is currently healthy.

## Repository structure

```text
smartovate-gitops/
├── admin-server/                 # Helm chart
├── api-gateway/                  # Helm chart
├── config-server/                # Helm chart
├── customers-service/            # Helm chart
├── discovery-server/             # Helm chart
├── vets-service/                 # Helm chart
├── visits-service/               # Helm chart + Rollout
├── ai-incident-analyzer/         # Analyzer and Ollama manifests
├── namespaces/                   # Environment namespace policies
├── monitoring/                   # Monitoring and alert configuration
├── velero/                       # Backup configuration
├── linkerd/                      # Service mesh notes/configuration
├── applicationset-eksmedz.yaml   # Service × environment generator
├── cluster-secret-store.yaml     # External Secrets store
├── external-secret-db.yaml       # Database secret mapping
├── network-policies.yaml         # Network policy resources
├── rbac.yaml                     # Viewer / developer / admin roles
└── rbac-developer-role.yaml      # Additional developer role manifest
```

## Documentation

- [Architecture](docs/architecture.md)
- [Deployment and operations](docs/deployment-guide.md)
- [Security model and review notes](docs/security.md)
- [Backup and disaster recovery](docs/disaster-recovery.md)
- [Contributing](CONTRIBUTING.md)

## Validation

Before applying a change, validate the affected Helm charts and Kubernetes manifests. A suggested local workflow is documented in [Deployment and operations](docs/deployment-guide.md).

No live cluster status is asserted here. To demonstrate a successful deployment, include dated Argo CD status, rollout status and relevant workload health evidence.

## Project context

Created during a two-month DevOps internship at SMARTOVATE (June–July 2026).

**Author:** Mohamed Ezzoghlami — Cloud / DevOps Engineering

