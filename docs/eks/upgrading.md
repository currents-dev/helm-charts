# Upgrading Currents on EKS

This guide covers upgrading an existing Currents deployment installed with the Helm chart on EKS.

For reference, the Docker Compose environment has a separate upgrade flow: [Upgrading Currents On-Prem](https://github.com/currents-dev/docker/blob/main/docs/upgrading.md).

## Upgrade Guides by Version

A chart version that needs more than the steps on this page has its own guide. Read the guide for each version between yours and the target, then upgrade as described below.

| Upgrading to | From | Images | Guide |
|---|---|---|---|
| `1.2.x` | `1.1.x` | `2026-12-16-00x` | [Upgrading to Chart 1.2](./upgrade-1.2.md) |
| `1.1.x` | `1.0.x` | `2026-11-10-00x` | [Upgrading to Chart 1.1](./upgrade-1.1.md) |
| `1.0.x` | `0.8.x` | `2026-10-14-00x` | [Upgrading to Chart 1.0](./upgrade-1.0.md) |

## Before You Begin

1. Check the chart [CHANGELOG](https://github.com/currents-dev/helm-charts/blob/currents-1.2.0/CHANGELOG.md) for the target release.
2. Review any breaking changes and required values or secrets updates.
3. Read the guide for each chart version you pass, from [Upgrade Guides by Version](#upgrade-guides-by-version).

Infrastructure backups and third-party dependencies are customer-managed. See [Currents Service Dependencies](./dependencies.md) and [Support Policy](../support.md).

## How Versioning Works

Two versions matter during upgrades:

- **Chart version** (`version` in `Chart.yaml`) controls chart templates and defaults.
- **App image version** (`appVersion` / `currents.imageTag`) controls Currents service container images.

By default, `helm upgrade --install` without `--version` upgrades to the latest published chart. You can pin the chart version with `--version`.

## Upgrade Types

### Chart/Image Updates (No Config Changes)

Use this when release notes do not require values or secret changes:

```bash
kubectl config set-context --current --namespace=currents

helm upgrade --install currents currents \
  --repo https://currents-dev.github.io/helm-charts/ \
  -f currents-helm-config.yaml
```

To target a specific chart version:

```bash
helm upgrade --install currents currents \
  --repo https://currents-dev.github.io/helm-charts/ \
  --version 0.7.0 \
  -f currents-helm-config.yaml
```

### Updates with Values File Changes

Use this when release notes mention new or renamed values:

1. Compare your `currents-helm-config.yaml` with the latest chart values reference:
   - [Currents values.yaml](https://github.com/currents-dev/helm-charts/blob/currents-1.2.0/charts/currents/values.yaml)
   - [Configuration Reference](../configuration.md)
2. Add/update required values in your `currents-helm-config.yaml`.
3. Run `helm upgrade --install` with the updated file.

### Updates with New Secrets

Use this when release notes require new secrets:

1. Create any required Kubernetes secrets before the upgrade (for example auth, SMTP, SSO, storage).
2. Ensure your values file references those secret names and keys.
3. Run `helm upgrade --install`.

## Credential Encryption Key

`currents.credentialsEncryption.secretName` names the Secret that holds the key that encrypts integration credentials (Slack and Teams webhook URLs, webhook headers, and GitHub, Bitbucket, GitLab and Jira tokens). Without it, they are stored in MongoDB as plain text. The [CHANGELOG](https://github.com/currents-dev/helm-charts/blob/currents-1.2.0/CHANGELOG.md) says which chart version requires it. On AWS, you can use a KMS key instead: see [AWS KMS Key](./quickstart.md#aws-kms-key).

Create the Secret, add the value to `currents-helm-config.yaml`, and run the upgrade:

```sh
kubectl create secret generic currents-credentials-key --from-literal=keys="k1:$(openssl rand -base64 32)"
```

```yaml
currents:
  credentialsEncryption:
    secretName: currents-credentials-key
```

If you have already upgraded, add it and run `helm upgrade` again with the same chart version.

If `toolbox.enabled` is on, delete the `currents-toolbox` Pod before either upgrade. A running Pod's environment can't change, so the upgrade fails on it; the upgrade creates it again with the key.

- Credentials are encrypted when they are saved. Credentials saved before the key was set keep working, and the scheduler encrypts them a day after it first starts with the key.
- **Back the key up apart from the database.** If you lose it, every integration has to be reconnected.
- **Never remove a key from the list while values encrypted with it are stored.** See [Credential Encryption Key](./quickstart.md#credential-encryption-key) for rotation.

## Index Builds Before an Upgrade

A release that declares a new index builds it during the upgrade, and the upgrade is not finished until the build is. On a large `instances` collection that has taken about an hour.

Before any pod rolls, the chart runs a `pre-upgrade` hook Job, `currents-index-check`, that reads what the build would cost. It only reads. If the estimate is over `indexes.preUpgrade.thresholdSeconds` (600 by default), the Job fails and Helm stops the upgrade with the running release untouched:

```
Error: UPGRADE FAILED: pre-upgrade hooks failed: job currents-index-check failed: BackoffLimitExceeded
```

**Helm does not print the Job's output**, and the output is the part you need — the estimate, the collections and the indexes. Read it from the pod, which is kept for this:

```bash
kubectl logs -n currents job/currents-index-check
```

```
Index build estimated at 64 minutes, which is over the limit of 10 minutes.

  instances: 109.0 GB, about 62 minutes (createdAt_1)

Estimated at 30.0 MB/s, the built-in default — this deployment has recorded no index builds of its own, so the real build may be several times faster.
```

That last line matters. Until an upgrade has recorded a build, the estimate uses a deliberately slow rate, so a first upgrade can stop on a build that is really much quicker. Once a build has been recorded the estimate uses this deployment's own measured rate and the figure is worth trusting.

### Ways Forward

Build the indexes before the upgrade, while the running release keeps serving. Nothing is down for it, and the build records a measured rate that later estimates use.

The build has to come from the image you are upgrading **to**: the running release does not declare the new indexes, so running `sync-indexes` inside a current pod rebuilds what is already there. Render the same Job the hook would run, at the target version and under a name of its own, and apply it:

```bash
helm template currents currents \
  --repo https://currents-dev.github.io/helm-charts/ \
  --version <target-chart-version> \
  -f currents-helm-config.yaml \
  --set indexes.preUpgrade.mode=build \
  --set indexes.name=index-build \
  --show-only templates/indexes/pre-upgrade-job.yaml \
  | kubectl apply -n currents -f -

kubectl logs -n currents -f job/currents-index-build
```

`helm template` reads the chart and writes nothing to the cluster, so `--version` is what picks the image — pass the version you are about to upgrade to. A `currents.imageTag` pinned in your values file wins here exactly as it will during the upgrade. `--set indexes.name=index-build` gives the Job a name of its own, so it neither collides with `currents-index-check` nor deletes the failed check's log. The rendered Job still carries its `helm.sh/hook` annotations; outside of Helm they are ordinary annotations and `kubectl` ignores them.

Index builds read whole collections and saturate the secondaries the API reads from, so pick a quiet window. This is the same work the upgrade would do, moved to a time you choose rather than one Helm picks.

When the Job completes, remove it and upgrade as usual — the check finds nothing pending and passes:

```bash
kubectl delete job -n currents currents-index-build
```

Or accept the downtime and upgrade anyway:

```bash
helm upgrade --install currents currents \
  --repo https://currents-dev.github.io/helm-charts/ \
  -f currents-helm-config.yaml \
  --set indexes.preUpgrade.mode=off
```

Or have the hook build them as part of the upgrade. Helm waits for the whole build, so raise `--timeout` past the estimate — otherwise Helm gives up partway and marks the release failed:

```bash
helm upgrade --install currents currents \
  --repo https://currents-dev.github.io/helm-charts/ \
  -f currents-helm-config.yaml \
  --set indexes.preUpgrade.mode=build \
  --timeout 90m
```

To see what an upgrade would build without upgrading, run the plan against the running release:

```bash
kubectl exec -n currents deploy/currents-scheduler -- \
  node /app/packages/mongo/dist/scripts/migrate.js index-plan
```

This reports the indexes the running version declares, which says nothing about what a newer chart adds. For that, render the check Job the same way as the build above with `--set indexes.preUpgrade.mode=gate`: it reads the plan from the target image and leaves the database alone. It exits non-zero when the estimate is over the threshold, so the Job shows as failed even though the read succeeded; the log is the answer either way.

## Running the Upgrade

Recommended upgrade command:

```bash
kubectl config set-context --current --namespace=currents

helm upgrade --install currents currents \
  --repo https://currents-dev.github.io/helm-charts/ \
  -f currents-helm-config.yaml
```

Optional: if you use the Helm diff plugin, preview changes first:

```bash
helm diff upgrade currents currents \
  --repo https://currents-dev.github.io/helm-charts/ \
  -f currents-helm-config.yaml
```

Watch rollout:

```bash
kubectl get pods
kubectl rollout status deploy -l app.kubernetes.io/instance=currents --timeout=5m
```

## Version Checking

Check installed chart and app version:

```bash
helm list -n currents
```

Check applied values:

```bash
helm get values currents -n currents
```

Check running container images:

```bash
kubectl get pods -n currents -o custom-columns=NAME:.metadata.name,IMAGE:.spec.containers[*].image
```

## Database Migrations and Startup Tasks

After the index check, a second `pre-upgrade` hook Job, `currents-migrations`, runs the data migrations the new release needs before it serves anything, such as a hash of a credential the previous release stores in plaintext. Each upgrade runs only that release's migrations of this kind and skips the ones already applied, so it usually finishes in seconds. If one fails, Helm stops the upgrade with the running release untouched:

```
Error: UPGRADE FAILED: pre-upgrade hooks failed: job currents-migrations failed: BackoffLimitExceeded
```

The Job's log names the migration and the error:

```bash
kubectl logs -n currents job/currents-migrations
```

Fix the cause and run the upgrade again. Migrations that finished stay applied, so the next run starts at the one that failed. To upgrade without the Job, pass `--set migrations.preUpgrade.enabled=false`. The scheduler then runs those migrations at startup, and until it has, the new pods refuse what depends on them, such as API keys.

The scheduler component runs startup tasks (including the remaining migrations) on startup and logs `Startup tasks complete` when they finish. On a large dataset they can take several minutes. The scheduler pod reports ready while they run, so a finished `kubectl rollout status` doesn't mean the migrations are done.

Check scheduler logs during/after upgrades:

```bash
kubectl logs -n currents deploy/currents-scheduler --tail=200
```

If a migration fails, for example with a ClickHouse `Timeout error.` on a busy cluster, the scheduler logs the error and keeps running, but the remaining migrations don't run until it starts again. Restart it:

```bash
kubectl rollout restart deploy/currents-scheduler -n currents
```

Finished migrations are skipped, and an interrupted backfill skips the records it already updated, so a restart is safe to repeat.

## Rollback

If you need to rollback:

```bash
helm history currents -n currents
helm rollback currents <revision> -n currents
```

Migrations the upgrade ran stay applied after a rollback. The previous release ignores most of them. The upgrade guide for a version lists any it can't run alongside.

Then verify pod health:

```bash
kubectl get pods -n currents
```

## Troubleshooting

### Pods Do Not Start (CrashLoopBackOff / Pending)

```bash
kubectl get pods -n currents
kubectl describe pod <pod-name> -n currents
kubectl logs <pod-name> -n currents --all-containers --tail=200
```

### Upgrade Stopped by the Index Check

```
Error: UPGRADE FAILED: pre-upgrade hooks failed: job currents-index-check failed
```

Read the Job's log and pick a way forward: [Index Builds Before an Upgrade](#index-builds-before-an-upgrade).

If the log shows a connection error rather than an estimate, or the pod ran until the Job ended in `DeadlineExceeded`, MongoDB is not answering the chart's `currents.mongoConnection` secret — the same connection every service uses. Fix that before upgrading; the check is reporting a real problem, not getting in the way.

If the log is the `migrate` usage line instead:

```
Usage: node dist/scripts/migrate.js <up|status|sync-indexes|baseline|mark> [--dry-run]
```

then the image the Job ran predates the check and does not know `index-plan --gate`. This happens when `currents.imageTag` is pinned to a release older than the chart. Either unpin it, or skip the check for this upgrade:

```bash
helm upgrade --install currents currents \
  --repo https://currents-dev.github.io/helm-charts/ \
  -f currents-helm-config.yaml \
  --set indexes.preUpgrade.mode=off
```

If the Job ends in `DeadlineExceeded` and `kubectl logs` finds no pod, the pod was never created. `kubectl describe job currents-index-check -n currents` gives the reason. When it is a missing ServiceAccount:

```
error looking up service account currents/<name>: serviceaccount "<name>" not found
```

then this upgrade changes `serviceAccount.name`, turns on `serviceAccount.create`, or names an account that does not exist yet. The Job runs as that account and before the chart creates anything, so the account is not there. Run this one upgrade with the same `--set indexes.preUpgrade.mode=off`, and `--set migrations.preUpgrade.enabled=false` for `currents-migrations`, which runs as the same account; from the next upgrade both Jobs run as the new account.

The check stops the upgrade whenever it cannot reach a verdict, rather than assuming the build is short. An upgrade it blocks for a reason you have read and accepted costs one flag; one it waves through silently costs the hour it exists to warn you about.

### Connection Errors in Logs

If services report MongoDB/ClickHouse/Redis/object storage connection errors, dependencies may still be initializing. Restart the affected deployment:

```bash
kubectl rollout restart deploy/<deployment-name> -n currents
```

### Missing Secrets or Config

If pods fail with missing env var or secret errors:

```bash
kubectl get secrets -n currents
helm get values currents -n currents
```

Confirm secret names/keys match the values in [Configuration Reference](../configuration.md).

### Image Pull Errors

If pods fail with ECR pull errors, verify EKS IAM access for image pulls:

- [IAM Resources](./iam.md)

## Out of Scope

This guide covers upgrading Currents Helm chart releases and application images.

Upgrading third-party infrastructure (MongoDB operators, ClickHouse operators, storage platform, cluster components) is customer-managed. See:

- [Currents Service Dependencies](./dependencies.md)
- [Support Policy](../support.md)
