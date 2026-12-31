# Security Model and Review Notes

## Security controls represented in the repository

| Area | Current repository evidence | Review focus |
|---|---|---|
| Secret delivery | External Secrets resources reference AWS Secrets Manager | Verify IRSA/workload identity, IAM scope, store readiness and namespace placement |
| Network controls | NetworkPolicy resources | Verify policies are deployed in the workload namespaces and allow only required traffic |
| Kubernetes authorization | Viewer, developer and admin RBAC resources | Remove unused bindings and keep privileges least-privileged |
| Service-to-service security | Linkerd configuration | Verify proxy injection and mTLS policy on actual workloads |
| Image provenance | Image references in Helm values | Prefer immutable digests and add scanning/signing verification in CI |

## Important configuration review findings

These findings come from static inspection of the repository manifests. They are not proof of a live exploit or a runtime test.

### 1. NetworkPolicy namespace scope

The current `network-policies.yaml` resources are declared in the `default` namespace (or omit a namespace, which also defaults to `default`). Kubernetes NetworkPolicies are namespaced resources. The ApplicationSet deploys application workloads into `eksmedz-dev`, `eksmedz-staging` and `eksmedz-prod`.

Therefore, the current policies in `default` do not automatically protect those workload namespaces. Create and validate a policy set for each target namespace (or use a controlled templating approach) before claiming those environments are default-deny protected.

### 2. ExternalSecret namespace

The current `external-secret-db.yaml` declares its ExternalSecret in `default`. ExternalSecret creates its target Secret in the same namespace as the ExternalSecret. If application pods in the environment namespaces consume this Secret, equivalent ExternalSecret resources or another deliberate secret distribution design are required in those namespaces.

### 3. RBAC review

The repository contains both `rbac.yaml` and `rbac-developer-role.yaml`. They define developer role resources with overlapping names and different permissions. Review which file is authoritative before applying both. The cluster-wide viewer binding and cluster-admin binding should be retained only if they are intentional, documented and appropriately restricted.

### 4. ApplicationSet project

The ApplicationSet uses the Argo CD `default` project. For a production-oriented deployment, define a dedicated AppProject with restricted source repositories, destinations and resource kinds.

## Security checklist

- [ ] NetworkPolicies are installed in every workload namespace.
- [ ] Required ingress and egress are explicitly allowed and tested.
- [ ] External Secrets is ready and the AWS IAM role follows least privilege.
- [ ] Secret resources exist in the same namespaces as consuming pods.
- [ ] RBAC has been reviewed for unnecessary cluster-wide permissions.
- [ ] Argo CD uses a dedicated AppProject with restricted destinations.
- [ ] Images are pinned by digest and scanned before promotion.
- [ ] Linkerd mTLS and authorization policies are verified on live workloads.
- [ ] No kubeconfigs, tokens, private keys or real credentials are committed.
- [ ] Security claims are backed by deployment evidence.
