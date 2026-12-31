# Backup and Disaster Recovery

## Scope

The repository includes Velero configuration and a scheduled backup manifest. The existence of these files does not prove that backups are completing or that a restore is possible.

## Components to protect

Define the backup scope with the platform owner. Consider:

- Kubernetes namespace resources and application configuration.
- PersistentVolumeClaims and persistent volume snapshots, where supported.
- Stateful application data and external databases.
- Required secrets and the process for securely re-provisioning them.
- Helm values, Argo CD configuration and repository revision references.

A Kubernetes resource backup alone may not protect external database contents or all cloud-managed resources.

## Verify backup configuration

Before relying on the schedule, confirm:

1. Velero is installed and healthy.
2. The AWS provider plugin and identity permissions are configured.
3. A valid BackupStorageLocation is available.
4. Snapshot support and storage class behavior are understood.
5. The schedule selects the intended namespaces and resources.
6. Retention and expiration meet the recovery objectives.

Useful commands:

```bash
velero backup-location get
velero schedule get
velero backup get
velero backup describe <backup-name> --details
```

## Restore test

Perform restore exercises in an isolated test namespace or non-production cluster first.

```bash
velero restore create <restore-name> --from-backup <backup-name>
velero restore describe <restore-name>
velero restore logs <restore-name>
```

Validate application readiness and data integrity after restore. Record the test date, backup identifier, restore duration, errors and any manual recovery steps.

## Recovery objectives

The project team should define and approve:

- Recovery Point Objective (RPO): maximum acceptable data loss.
- Recovery Time Objective (RTO): maximum acceptable service restoration time.
- Backup frequency and retention.
- Ownership and escalation contacts.
- Database recovery procedure.
- DNS/ingress and certificate recovery procedure.

Do not claim a recovery objective until it has been measured in a restore exercise.
