# Upgrading to Chart 1.2

This guide covers upgrading from chart `1.1.x` (images `2026-11-10-00x`) to `1.2.x` (images `2026-12-16-00x`). From `1.0.x`, upgrade to `1.1.x` first, following [Upgrading to Chart 1.1](./upgrade-1.1.md): this release's migrations need the key hashes images `2026-11-10-003` store.

For the general upgrade flow, see the [EKS Upgrade Guide](./upgrading.md).

## What Changes

| Change | Action |
|--------|--------|
| [Credential encryption key](./upgrading.md#credential-encryption-key) | Set `currents.credentialsEncryption.secretName` in this upgrade: the release after this one does not start without a key |
| [Pre-upgrade migrations Job](#pre-upgrade-migrations-job) | None. If it stops the upgrade, read its log |
| [Organization API keys during the rollout](#organization-api-keys-during-the-rollout) | None |
| [New MongoDB indexes](#mongodb-index-builds) | On a large install, build `runs_circle_workspace` before the pods roll |
| [Database migrations](#database-migrations) | None. Once the migrations a day later have run, a rollback to `1.1.x` leaves keys refused |
| [Scheduler startup](#check-the-schedulers-startup) | After the upgrade, check the scheduler's log for `Startup tasks complete` |
| [Test steps in ClickHouse](./quickstart.md#test-steps-in-clickhouse) | Keep the step files under `<orgId>/steps/` in the bucket until the next feature release |
| [CI OIDC token exchange](./quickstart.md#ci-oidc-token-exchange-optional) | None: off by default |
| [/v1 rate limits](#v1-rate-limits) | None: logged, not enforced, unless you set `V1_RATE_LIMIT_MODE` |

## Pre-Upgrade Migrations Job

`1.2` is the first chart with `currents-migrations`, a second `pre-upgrade` hook Job that runs after the index check and before any pod rolls. In this release it runs five migrations: four store a hash of invite and Jira link tokens and of keys created without one, and one revokes the API keys the assistant created. The `1.1` pods ignore what they add.

If a migration fails, the upgrade stops and no pod rolls. See [Database Migrations and Startup Tasks](./upgrading.md#database-migrations-and-startup-tasks) for reading its log and running the upgrade again.

## Organization API Keys During the Rollout

Organization API keys keep working while the rollout replaces pods: a `1.1` pod finds a key by its value, and a `1.2` pod by its hash, which the migrations Job stored. A day after the upgrade, when no `1.1` pod is left, the scheduler replaces each stored key with its hash.

One case still fails during the rollout: a key that a `1.2` pod creates is stored as its hash, so a `1.1` pod refuses it until that pod is replaced.

## MongoDB Index Builds

The new indexes are on collections that are new or small, except `runs_circle_workspace` on `runs`. It holds only CircleCI runs, but building it reads every document in `runs`: about 45 minutes on 11 million runs. Until it exists, CircleCI re-runs aren't linked to the workflow they repeat, and the scheduler's later startup tasks wait.

The index check counts it. If the check stops the upgrade, upgrade with `--set indexes.preUpgrade.mode=build` and a `--timeout` above the estimate in the Job's log, or build it first as in [Ways Forward](./upgrading.md#ways-forward).

## Database Migrations

| Migration | When | What it does |
|---|---|---|
| `20261111-backfill-invite-token-hashes` | `currents-migrations` | Stores a hash of each invite token |
| `20261111-backfill-jira-link-token-hashes` | `currents-migrations` | Stores a hash of each Jira link token |
| `20261118-revoke-assistant-api-keys` | `currents-migrations` | Revokes the API keys the assistant created, and turns the assistant off |
| `20261120-backfill-api-key-hashes-again` | `currents-migrations` | Stores the hash of an organization API key created without one |
| `20261123-backfill-record-key-hashes-again` | `currents-migrations` | Stores the hash of a record key created without one |
| `20261116-replace-oidc-trust-policy-unique-index` | Scheduler start | Replaces the unique index on OIDC trust policies |
| `20261120-unset-scim-plaintext-secrets` | Scheduler start | Removes the SCIM secret's plain text where its hash is stored |
| `20261208-archive-deleted-org-sticky-orgs` | Scheduler start | Archives the SSO settings of deleted organizations and deletes their domain verifications |
| `20261209-add-slack-destination-id-index` | Scheduler start | Builds the `slackProjectSettings` index for Slack delivery errors, if it's missing |
| `20261118-hash-invite-tokens` | A day later | Replaces each invite token with its hash |
| `20261123-move-record-key-hashes-into-record-key` | A day later | Replaces each record key with its hash |
| `20261124-move-api-key-hashes-to-key` | A day later | Replaces each organization API key with its hash |
| `20261125-hash-jira-link-tokens` | A day later | Replaces each Jira link token with its hash |
| `20261125-unset-notification-hook-credentials` | A day later | Removes the hook credentials copied into delivered notifications |
| `20261126-move-api-key-hashes-to-key-again` | A day later | Replaces each API key created during the rollout with its hash |
| `20261126-unset-jira-web-trigger-urls` | A day later | Removes the stored Jira web trigger URLs |
| `20261209-backfill-action-history-to-audit-logs` | A day later | Copies the history of each Action into the audit log |
| `20261209-encrypt-stored-credentials` | A day after the first start with a key | Encrypts the credentials stored as plain text |

The migrations a day later replace or remove values the `1.1` pods read, so the scheduler runs them a day after it first starts, when the rollout has replaced every pod. `migrate.js status` lists them as `scheduled` until then. With `migrations.preUpgrade.enabled=false`, the scheduler runs the first five at start too.

In ClickHouse, `097` creates `test_attempt_steps`, `098` and `103` add columns to `run_metric_v2`, and `102` creates `accessibility_results`. `099` to `101` are recorded as `skipped`.

### Check the Scheduler's Startup

The scheduler runs its startup tasks once: the new indexes, the migrations marked "Scheduler start", the ClickHouse migrations, and the schedule of the migrations a day later. If MongoDB or ClickHouse can't be reached while it runs them, it logs the error and keeps running without the rest, and nothing runs them until the scheduler restarts. After the upgrade, check that its log has `Startup tasks complete`:

```bash
kubectl logs deploy/currents-scheduler | grep -F 'Startup tasks complete'
```

If the line is missing, restart the scheduler with `kubectl rollout restart deploy/currents-scheduler` and check again.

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

By default (`log`) a request over a limit is served, and the server logs `rate limit: would refuse`. To refuse it with `429` and `Retry-After`, set `V1_RATE_LIMIT_MODE` on the server; `off` counts nothing:

```yaml
server:
  env:
    - name: V1_RATE_LIMIT_MODE
      value: enforce
```

Before you set `enforce`, search the server logs for `rate limit: would refuse` to check that your integrations stay under the limits.

## Rollback

A rollback to `1.1.x` works until the migrations a day after the upgrade have run. After that, the `2026-11-10-003` pods refuse organization API keys, record keys and invite links, whose stored values are hashes they don't compare.

Chart `1.1.x` doesn't pass `CREDENTIALS_ENCRYPTION_KEYS` to the pods, so after a rollback the `2026-11-10-003` pods can't read the credentials this release encrypted, and the integrations that use them fail until you upgrade again.
