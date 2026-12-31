# Architecture

## Scope

This document describes the repository's declared application and platform structure. It does not claim that every manifest has been applied to a live EKS cluster.

## Desired-state delivery

`applicationset-eksmedz.yaml` combines two List generators:

- Seven service entries.
- Three environment entries: `dev`, `staging` and `prod`.

The matrix generator therefore describes up to 21 generated Argo CD Applications. Each application points to a service chart and selects `values.yaml` plus an environment-specific values file.

The current template targets the in-cluster Kubernetes API and creates workloads in `eksmedz-<environment>` namespaces. Confirm that the namespaces exist, that the chart paths and values files are valid, and that the Argo CD project permits these destinations before syncing.

## Workload layer

Seven services are represented as Helm charts:

- config-server
- discovery-server
- api-gateway
- customers-service
- vets-service
- visits-service
- admin-server

The separate `ai-incident-analyzer/` directory contains a deployment and an Ollama StatefulSet/service. It is not included in the seven-service ApplicationSet generator.

## Platform capabilities represented in Git

| Capability | Relevant paths | Operational note |
|---|---|---|
| GitOps | `applicationset-eksmedz.yaml` | Depends on Argo CD and ApplicationSet CRDs/controllers |
| Canary delivery | `visits-service/templates/rollout.yaml` | Requires Argo Rollouts and a valid AnalysisTemplate |
| Service mesh | `linkerd/` | Requires Linkerd installation and compatible injection/configuration |
| Secrets | `cluster-secret-store.yaml`, `external-secret-db.yaml` | Requires External Secrets Operator and AWS identity permissions |
| Network isolation | `network-policies.yaml` | Policies are namespaced; see security review |
| RBAC | `rbac.yaml`, `rbac-developer-role.yaml` | Review bindings and least privilege before applying |
| Monitoring | `monitoring/` | Requires compatible monitoring stack and scrape targets |
| Backup | `velero/` | Requires Velero, provider plugin, object storage and tested restore |

## Environment boundaries

The intended namespaces are `eksmedz-dev`, `eksmedz-staging` and `eksmedz-prod`. Environment-specific Helm values should be reviewed for image tags, replicas, resource requests/limits, ingress and secret references.

## Architecture decisions to record

For a reproducible operational handover, document:

- EKS cluster version, region and node group design.
- VPC/subnet layout and ingress/egress path.
- Argo CD version, installation mode and AppProject restrictions.
- Linkerd version and injection policy.
- External Secrets IAM role and AWS Secrets Manager naming conventions.
- Monitoring retention, alert routing and dashboard ownership.
- Velero storage location, backup schedule, retention and restore test results.

Never include secret values, kubeconfigs, access tokens or sensitive endpoints in this document.
