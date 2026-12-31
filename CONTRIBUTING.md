# Contributing

Thanks for helping improve Smartovate GitOps.

## Workflow

1. Create a focused branch from the agreed base branch.
2. Keep changes limited to one logical concern.
3. Validate Helm rendering and Kubernetes manifests affected by the change.
4. Open a pull request and describe the operational impact.
5. Request review from the repository maintainers before merge.

Suggested branch names:

- `feat/<topic>`
- `fix/<topic>`
- `docs/<topic>`
- `chore/<topic>`

## GitOps-specific review checklist

- [ ] Target cluster, namespace and environment are explicit.
- [ ] Helm templates render with all intended environment values.
- [ ] Image tags are immutable or have a documented promotion strategy.
- [ ] Resource requests/limits and probes are appropriate.
- [ ] RBAC and NetworkPolicy changes follow least privilege.
- [ ] Secret values are not committed.
- [ ] Custom resources have their required CRDs/controllers.
- [ ] Rollback and recovery impact is understood.
- [ ] Documentation and operational evidence are updated.

## Pull requests

Describe what changed, why it changed, which environments are affected, how it was validated and how to roll it back. Never report a check as passing unless it was actually run.

## Security

Do not publish kubeconfigs, cloud credentials, tokens, private keys, real secret values or sensitive production topology. Report suspected credential exposure to the maintainers and rotate affected credentials promptly.
