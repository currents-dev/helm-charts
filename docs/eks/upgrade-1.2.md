# Upgrading to Chart 1.2

This guide covers upgrading from chart `1.1.x` (images `2026-11-10-00x`) to `1.2.x` (images `2026-12-16-00x`). From `1.0.x`, upgrade to `1.1.x` first, following [Upgrading to Chart 1.1](./upgrade-1.1.md): this release's migrations need the key hashes images `2026-11-10-003` store.

For the general upgrade flow, see the [EKS Upgrade Guide](./upgrading.md).

## Upgrade Steps

1. Confirm that the release runs chart `1.1.x`: `helm list -n currents`.
2. Set a credential encryption key. The release after this one doesn't start without one:
   - **A Secret:** create the [credential encryption key](./upgrading.md#credential-encryption-key), set `currents.credentialsEncryption.secretName`, and back the key up apart from the database.
   - **An AWS KMS key:** set `currents.credentialsEncryption.kmsKeyId`, and give the service account's role `kms:Encrypt` and `kms:Decrypt` on the key, as in [AWS KMS Key](./quickstart.md#aws-kms-key).
3. With `toolbox.enabled`, delete the `currents-toolbox` Pod, or the upgrade fails on it.
4. Read [/v1 Rate Limits](#v1-rate-limits) if you rely on any rate limit from `1.1`. By default, `1.2` only logs requests over its limits.
5. Run the upgrade as in [Running the Upgrade](./upgrading.md#running-the-upgrade). If the index check stops it, see [MongoDB Index Builds](#mongodb-index-builds).
6. Until every pod runs `1.2`, don't create organization API keys, record keys or invite links, and don't change integrations. The `1.1` pods still serving refuse or can't read them: see [During the Rollout](#during-the-rollout).
7. [Check the upgrade](#check-the-upgrade).
8. Decide within 24 hours whether to keep `1.2`. After that, a rollback to `1.1.x` leaves every organization API key, record key and invite link refused. See [Rollback](#rollback) for what a rollback breaks before then.

Also in this release: test steps are stored in ClickHouse. Keep the step files under `<orgId>/steps/` in the bucket until the next feature release, because the dashboard reads the steps of tests recorded before the upgrade from them. See [Test Steps in ClickHouse](./quickstart.md#test-steps-in-clickhouse). The [CI OIDC token exchange](./quickstart.md#ci-oidc-token-exchange-optional) is new and off by default.

## Pre-Upgrade Migrations Job

`1.2` is the first chart with `currents-migrations`, a second `pre-upgrade` hook Job that runs after the index check and before any pod rolls. In this release it runs the five migrations listed under [In the Pre-Upgrade Job](#in-the-pre-upgrade-job). The `1.1` pods ignore what they add.

If a migration fails, the upgrade stops and no pod rolls. See [Database Migrations and Startup Tasks](./upgrading.md#database-migrations-and-startup-tasks) for reading its log and running the upgrade again.

## Check the Upgrade

### Check the Scheduler's Startup

The scheduler runs its startup tasks once: the new indexes, the migrations listed under [At Scheduler Start](#at-scheduler-start), the ClickHouse migrations, and the schedule of the migrations a day later. If MongoDB or ClickHouse can't be reached while it runs them, it logs the error and keeps running without the rest, and nothing runs them until the scheduler restarts. After the upgrade, look for its startup lines:

```bash
kubectl logs -n currents deploy/currents-scheduler \
  | grep -E 'Running startup tasks|lock held by another runner|Startup tasks complete'
```

The tasks finished when `Startup tasks complete` follows `Running startup tasks...` with no `lock held by another runner` between them. Otherwise, look at the rest of the log:

- **No error:** the tasks are still running. Index builds and migrations can take several minutes, so wait and check again.
- **An error, such as `ECONNREFUSED`:** fix the cause, wait 10 minutes for the migration lock to expire, then run `kubectl rollout restart -n currents deploy/currents-scheduler`.
- **`migrations: lock held by another runner, skipping this run`:** the scheduler skipped the MongoDB index builds and migrations, even if it also logged `Startup tasks complete`. A scheduler restarted while the tasks ran leaves the lock held. Wait 10 minutes and restart it again.

Then [check the migrations](#check-the-migrations), which shows whether each one ran.

### Check the Migrations

`migrate.js status` prints the migrations as JSON:

```bash
kubectl exec -n currents deploy/currents-scheduler -- \
  node /app/packages/mongo/dist/scripts/migrate.js status
```

After the upgrade, the migrations of the pre-upgrade Job and of the scheduler's start are `applied`, and the migrations a day later are `scheduled`, each with the time it is due. Without a credential key, `20261209-encrypt-stored-credentials` is listed under `pending` with `canRun: false` instead. A day later, run it again: they are `applied`. One still `scheduled` with a `lastError` failed. `lastError` holds only the error's name and code, and the scheduler log has the message. The scheduler tries it again every 10 minutes. With a KMS key, `20261209-encrypt-stored-credentials` logs `KMS is unavailable (AccessDeniedException)` while the role lacks `kms:Encrypt` on the key, and can't finish while webhook headers over 4 KB are stored.

## During the Rollout

Until the rollout replaces every pod, `1.1` and `1.2` pods serve side by side:

- Organization API keys, record keys and invite links created before the upgrade work on both: a `1.1` pod finds them by their value, and a `1.2` pod by the hash the migrations Job stored.
- One created on a `1.2` pod is stored only as its hash, so `1.1` pods refuse it. An API key gets `401`, a record key can't record runs through a `1.1` director pod, and an invite link doesn't open.
- With a credential key set, in a Secret or in AWS KMS, a `1.2` pod encrypts an integration credential it saves: a Slack or Teams webhook URL, webhook headers, or a GitHub, Bitbucket or GitLab token. `1.1` pods can't read it, so a notification a `1.1` pod sends for that hook or integration fails.

Wait for the rollout to finish before you create keys or invites, or change integrations.

## MongoDB Index Builds

The new indexes are on collections that are new or small, except `runs_circle_workspace` on `runs`. It holds only CircleCI runs, but building it reads every document in `runs`: about 45 minutes on 11 million runs. Until it exists, CircleCI re-runs aren't linked to the workflow they repeat, and the scheduler's later startup tasks wait.

The index check decides whether that matters for your install. With the default `indexes.preUpgrade.mode=gate`, it stops the upgrade before any pod rolls when the estimated build is over 10 minutes (`indexes.preUpgrade.thresholdSeconds`). If it does, upgrade with `--set indexes.preUpgrade.mode=build` and a `--timeout` above the estimate in the Job's log, or build the index first as in [Ways Forward](./upgrading.md#ways-forward).

## /v1 Rate Limits

The REST API under `/v1` counts requests per minute, per credential and per organization, by route tier:

| Tier | Per credential | Per organization |
|------|----------------|------------------|
| One test's executions, `test-results`, trace links | 1,000 | 2,000 |
| One spec file: `GET /v1/instances/{id}`, spec file executions | 1,000 | 2,000 |
| Test, spec file and error lists and metrics | 200 | 400 |
| `POST /v1/signature/test` and `/v1/signature/spec` | 3,000 | 6,000 |
| Other project reads | 600 | 1,200 |
| Other `GET` requests | 600 | 1,200 |
| Writes | 300 | 600 |

`V1_RATE_LIMIT_MODE` on the server sets what happens to a request over a limit:

- `log`, the default: the request is served, and the server logs `rate limit: would refuse`.
- `enforce`: the request gets `429` with `Retry-After`.
- `off`: nothing is counted.

`1.1` refused requests over four limits per organization: 600 an hour on the attachment routes, 300 share links an hour, 1,200 context links an hour and 300 affected specs requests a minute. The tiers above replace them, so with the default nothing is refused. `1.1` also read `V1_RATE_LIMIT_ENFORCED=true`, which `1.2` ignores.

Before you set `enforce`, search the server logs for `rate limit: would refuse` to check that your integrations stay under the limits. Then set it in your values:

```yaml
server:
  env:
    - name: V1_RATE_LIMIT_MODE
      value: enforce
```

## Audit Log

A day after the upgrade, the scheduler copies the history of each Action into the organization audit log, so the log includes Action changes made before the upgrade. The `auditLogs` collection has no expiry and grows with each audited change.

## Rollback

A rollback to `1.1.x` at once breaks what `1.2` stored in a form `1.1` can't read:

- organization API keys, record keys and invite links created on `1.2`, which `1.1` refuses;
- with a credential key set, integration credentials saved on `1.2`, which `1.1` can't read. Chart `1.1.x` passes neither key to the pods, and the `1.1` images can't decrypt values encrypted with KMS at all.

A day after the upgrade, the scheduler replaces each stored organization API key, record key, and invite and Jira link token with its hash, and with a credential key set, encrypts the credentials stored as plain text. From then on, a rollback leaves every organization API key, record key and invite link refused, and with a credential key set, the integrations that use stored credentials fail until you upgrade again.

If you upgrade to `1.2` again after a rollback, the migrations a day later that are already due run as the scheduler starts, while `1.1` pods are still serving. Until the rollout replaces those pods, they refuse organization API keys, record keys and invite links.

## Database Migrations

"A day later" is 24 hours after the `1.2` scheduler first starts. The credential encryption counts from the scheduler's first start with a credential key set. Until then, `migrate.js status` lists these migrations as `scheduled`.

### In the Pre-Upgrade Job

With `migrations.preUpgrade.enabled=false`, the scheduler runs these at start instead.

| Migration | What it does |
|---|---|
| `20261111-backfill-invite-token-hashes` | Stores a hash of each invite token |
| `20261111-backfill-jira-link-token-hashes` | Stores a hash of each Jira link token. Only an install that connected Jira has them |
| `20261118-revoke-assistant-api-keys` | Revokes the API keys of the assistant in Currents' hosted dashboard, and turns that assistant off. On-prem installs never had it, so nothing changes on them |
| `20261120-backfill-api-key-hashes-again` | Stores the hash of an organization API key created without one |
| `20261123-backfill-record-key-hashes-again` | Stores the hash of a record key created without one |

### At Scheduler Start

| Migration | What it does |
|---|---|
| `20261116-replace-oidc-trust-policy-unique-index` | Replaces the unique index on OIDC trust policies |
| `20261120-unset-scim-plaintext-secrets` | Removes the SCIM secret's plain text where its hash is stored |
| `20261208-archive-deleted-org-sticky-orgs` | Archives the SSO settings of deleted organizations and deletes their domain verifications |
| `20261209-add-slack-destination-id-index` | Builds the `slackProjectSettings` index for Slack delivery errors, if it's missing |

In ClickHouse, `097` creates `test_attempt_steps`, `098` and `103` add columns to `run_metric_v2`, and `102` creates `accessibility_results`. `099` to `101` are recorded as `skipped`.

### A Day Later

These replace or remove values the `1.1` pods read, so the scheduler waits until the rollout has replaced every pod.

| Migration | What it does |
|---|---|
| `20261118-hash-invite-tokens` | Replaces each invite token with its hash |
| `20261123-move-record-key-hashes-into-record-key` | Replaces each record key with its hash |
| `20261124-move-api-key-hashes-to-key` | Replaces each organization API key with its hash |
| `20261125-hash-jira-link-tokens` | Replaces each Jira link token with its hash |
| `20261125-unset-notification-hook-credentials` | Removes the hook credentials copied into delivered notifications |
| `20261126-move-api-key-hashes-to-key-again` | Replaces each API key created during the rollout with its hash |
| `20261126-unset-jira-web-trigger-urls` | Removes the stored Jira web trigger URLs |
| `20261209-backfill-action-history-to-audit-logs` | Copies the history of each Action into the audit log |
| `20261209-encrypt-stored-credentials` | Encrypts the credentials stored as plain text, a day after the first start with a credential key |

`20261125-unset-notification-hook-credentials` takes the longest, because it reads every document in `notifications`: about 80 seconds for 5 million notifications on a test install, and longer on slower disks. The others took a few seconds at most.
