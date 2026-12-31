# Deployment and Operations Guide

## Prerequisites

Before using this repository, confirm that the target cluster has:

- Amazon EKS and a working `kubectl` context.
- Helm 3.
- Argo CD with the ApplicationSet controller and required CRDs.
- Argo Rollouts if the visits-service Rollout is to be reconciled.
- Linkerd if the service mesh configuration is enabled.
- External Secrets Operator and AWS identity permissions for Secrets Manager.
- The monitoring and Velero components required by the manifests.

Versions and installation methods should be pinned and recorded by the platform owner.

## 1. Verify cluster context

```bash
kubectl config current-context
kubectl get nodes
kubectl get namespaces
```

Confirm that the selected context is the intended cluster before applying anything.

## 2. Review namespaces

The ApplicationSet targets:

- `eksmedz-dev`
- `eksmedz-staging`
- `eksmedz-prod`

Review the namespace resources under `namespaces/` and confirm they exist before syncing. Avoid applying production changes from an unreviewed local context.

## 3. Validate Helm charts

Run from the repository root:

```bash
for chart in admin-server api-gateway config-server customers-service discovery-server vets-service visits-service; do
  helm lint "$chart"
  for env in dev staging prod; do
    helm template "$chart" "$chart" \
      -f "$chart/values.yaml" \
      -f "$chart/values-$env.yaml" \
      --namespace "eksmedz-$env" >/dev/null
  done
done
```

This checks chart rendering locally. It does not prove that the rendered resources will be accepted by the live cluster or that containers will start successfully.

## 4. Validate Kubernetes manifests

Use a schema-aware validator such as kubeconform against the rendered output and standalone YAML resources. Ensure the validator knows the CRD schemas for Argo Rollouts, External Secrets and any other custom resources.

Example for standard Kubernetes manifests:

```bash
kubectl apply --dry-run=client -f namespaces/
```

Client-side dry run is not a substitute for server-side validation against the target cluster. Do not apply the whole repository blindly: inspect CRDs, namespaces, RBAC and cluster-scoped resources first.

## 5. Review Argo CD generation

Inspect the ApplicationSet:

```bash
kubectl -n argocd get applicationset eksmedz-services
kubectl -n argocd get applications
```

The expected generated Application names follow `<service>-<environment>`. Compare the generated list with the seven chart paths and three environments.

## 6. Observe reconciliation

```bash
argocd app list
argocd app get visits-service-dev
kubectl get pods -n eksmedz-dev
kubectl get rollouts -n eksmedz-dev
```

Replace example names/namespaces as appropriate. Confirm both Argo CD sync status and Kubernetes workload readiness; one does not guarantee the other.

## 7. Progressive delivery

The visits-service chart defines an Argo Rollout with canary weights. Before relying on automated analysis, verify that the referenced AnalysisTemplate exists, its metric provider is reachable, thresholds are appropriate, and failure/rollback behavior has been exercised in a non-production environment.

## Operational safety

- Prefer pull requests and peer review for all desired-state changes.
- Pin container images by immutable digest where practical.
- Do not commit credentials or rendered Secret values.
- Do not manually patch resources managed by Argo CD except during a documented emergency procedure.
- Confirm the target context and namespace before any command that changes cluster state.
- Capture the actual command output and date when documenting successful deployment.
