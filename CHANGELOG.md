# Changelog

## [Unreleased]

## [currents-1.2.0](https://github.com/currents-dev/helm-charts/releases/tag/currents-1.2.0) - 2026-12-30

Images `2026-12-16-001`: the organization audit log, credential encryption, balanced sharding for Playwright, the CI OIDC token exchange (off by default), and test steps in ClickHouse. Upgrade from `1.1.x` following [Upgrading to Chart 1.2](docs/eks/upgrade-1.2.md); from `1.0.x`, upgrade to `1.1.x` first.

### Security
- The images use MongoDB driver 6.22.0, for GHSA-77w5-j825-v4qm. Images `2026-11-10-003` use 6.20.0 and set a time limit on database operations: when a write ran out of time on a slow link to the database, the next operation on the same connection could receive the reply meant for it, possibly from another user's request.
- Sign-in with a code sent by email (`/api/auth/sign-in/email-otp`) is turned off. Nothing in the dashboard uses it; password sign-in, email verification and password reset don't change.
- The director answers `422` to a request for a run or instance that doesn't exist, instead of exiting.
- `webhooks` no longer writes Slack webhook URLs to its logs. Logs from earlier releases can still hold them, and anyone with the URL can post to its channel.
- axios is 1.22.0, for GHSA-6746-99mh-37fc and GHSA-26pv-57r2-4g6r.

### Upgrade Notes
- **Set `currents.credentialsEncryption.secretName` to a Secret holding a credential encryption key, and back the key up apart from the database.** It encrypts the integration credentials stored in MongoDB (Slack and Teams webhook URLs, webhook headers, and GitHub, Bitbucket, GitLab and Jira tokens) when they are saved. Without it they are stored as plain text, and a later chart release does not start. Set it before the upgrade, or afterwards with `helm upgrade` again on the same chart version; with `toolbox.enabled`, delete the `currents-toolbox` Pod first, or the upgrade fails on it. Credentials saved before the key was set keep working, and are encrypted a day after the first start with the key. If you lose the key, every integration has to be reconnected; never remove a key from the list while values encrypted with it are stored. See [Credential Encryption Key](docs/eks/upgrading.md#credential-encryption-key). On AWS, `currents.credentialsEncryption.kmsKeyId` can name a KMS key of your own instead, which the pods use through the service account's role: see [AWS KMS Key](docs/eks/quickstart.md#aws-kms-key).
- **Upgrade from `1.1.x`.** From `1.0.x`, upgrade to `1.1.x` first: this release's migrations need the key hashes images `2026-11-10-003` store.
- **Every upgrade runs a second `pre-upgrade` hook Job, `currents-migrations`, after the index check.** It runs the migrations the new images need before any pod rolls, and if one fails, the upgrade stops there. See [Pre-Upgrade Migrations Job](docs/eks/upgrade-1.2.md#pre-upgrade-migrations-job).
- **Check that the scheduler finished its startup tasks.** If MongoDB or ClickHouse can't be reached as it starts, it keeps running without its migrations until it restarts. Read its log as in [Check the Scheduler's Startup](docs/eks/upgrade-1.2.md#check-the-schedulers-startup) before you restart it: a missing `Startup tasks complete` can also mean the tasks are still running, and restarting the scheduler then makes the next start skip the migrations.
- **If the index check stops the upgrade, build the `runs_circle_workspace` index before the pods roll.** By default the check stops it when the estimated build is over 10 minutes. The index holds only CircleCI runs, but building it reads every document in `runs`: about 45 minutes on 11 million runs. Upgrade with `--set indexes.preUpgrade.mode=build` and a `--timeout` above the estimate. The other new indexes, including one on `slackProjectSettings` for Slack delivery errors, are on new or small collections. See [MongoDB Index Builds](docs/eks/upgrade-1.2.md#mongodb-index-builds).
- **Organization API keys, record keys and invite links created before the upgrade keep working throughout the rolling upgrade, from old and new pods.** Until every pod runs `1.2`, don't create new ones or change integrations: `1.1` pods refuse a key or invite link created on a `1.2` pod, and with a credential key set, can't read an integration credential a `1.2` pod saved. See [During the Rollout](docs/eks/upgrade-1.2.md#during-the-rollout).
- **Decide within 24 hours whether to keep `1.2`.** A rollback to `1.1.x` at once breaks the keys, invite links and credentials created or saved on `1.2`. A day after the upgrade, the scheduler replaces each stored organization API key, record key, and invite and Jira link token with its hash, and from then on a rollback leaves all of them refused. See [Rollback](docs/eks/upgrade-1.2.md#rollback).
- **The attachment, share link, context link and affected specs limits of `1.1` are logged, not enforced.** `/v1` rate limits apply by tier, and by default a request over one is served and logged. `V1_RATE_LIMIT_ENFORCED` is no longer read: to refuse requests over the limits, set `V1_RATE_LIMIT_MODE=enforce` in `server.env` after checking the logs. See [/v1 Rate Limits](docs/eks/upgrade-1.2.md#v1-rate-limits).
- **The organization audit log includes Action changes made before the upgrade.** They are copied about a day after the upgrade, once every pod runs the new release. The `auditLogs` collection has no expiry and grows with each audited change.

### Added
- **The organization audit log**, in the organization settings.
- **Balanced sharding for Playwright.** A build that opts in with `balancedSharding: true` or `CURRENTS_BALANCED_SHARDING=true` gets shards balanced by the tests' past durations. It needs `@currents/playwright` 2.10.0 or later and Playwright 1.62 or later. Builds that don't opt in keep Playwright's split.
- The `currents-migrations` pre-upgrade Job, on by default: `migrations.preUpgrade.enabled`, with `migrations.env`, `resources`, `nodeSelector`, `tolerations` and `affinity`. See [Database Migrations and Startup Tasks](docs/eks/upgrading.md#database-migrations-and-startup-tasks).
- `currents.credentialsEncryption.secretName` and `secretKey` (default `keys`) pass `CREDENTIALS_ENCRYPTION_KEYS` from a Secret to every deployment and to the pre-upgrade Jobs. See [Credential Encryption Key](docs/eks/quickstart.md#credential-encryption-key).
- `currents.oidcTokenExchange` turns on the director's CI OIDC token exchange, which gives a CI job a record key in exchange for the OIDC token of its CI provider. It is off by default. `audience` is required when it is on: a name of the form `currents:record-key:<company>`, which the CI jobs ask for as the audience of their token; templating fails on `currents:record-key` or `currents:api` alone, the names Currents cloud uses. Jobs get the key with `currents ci auth` from `@currents/cmd` 3.4.0 or later. The director needs outbound https access to the CI providers (or the listed self-managed instances), and `trustForwardedFor` has to be set deliberately. See [CI OIDC Token Exchange](docs/eks/quickstart.md#ci-oidc-token-exchange-optional).
- `currents.oidcTokenExchange.extraIssuers` lists self-managed GitLab and GitHub Enterprise Server instances whose jobs may exchange tokens, as `provider=issuer` entries. The chart renders `OIDC_EXTRA_ISSUERS` on the director and the server when the list is not empty, and both refuse to start with an invalid entry. The director needs outbound https access to each listed host, and `NODE_EXTRA_CA_CERTS` for a certificate from an internal authority. It needs the images of a release that includes self-hosted issuers.
- `currents.oidcApiTokens` turns on the director's CI OIDC API token exchange, which gives a CI job an API token in exchange for the OIDC token of its CI provider. `enabled` and `audience` go to the director, `policiesEnabled` to the server, so admins can add API token trust policies in the dashboard. All three are off by default, and `audience` is required when `enabled` is true, must differ from `oidcTokenExchange.audience`, and must not be `currents:record-key` or `currents:api` alone. It needs the images of a release that includes the API token exchange. See [CI OIDC API Tokens](docs/eks/quickstart.md#ci-oidc-api-tokens-optional).
- `currents.testSteps.retentionDays`: days the `writer` keeps test steps in ClickHouse (default 21). See [Changing the retention](docs/eks/quickstart.md#changing-the-retention) before you change it.
- `currents.credentialsEncryption.kmsKeyId` encrypts the integration credentials with an AWS KMS key. The chart passes it as `CREDENTIALS_KMS_KEY_ID` to every deployment and to the pre-upgrade Jobs, and the pods call KMS with the service account's credentials (IRSA). See [AWS KMS Key](docs/eks/quickstart.md#aws-kms-key).

### Changed
- Test steps are stored in ClickHouse, in the `test_attempt_steps` table, and kept for `currents.testSteps.retentionDays` days (21 by default); step files are no longer written to object storage. The dashboard keeps showing the steps of tests recorded with images `2026-07-15-001` to `2026-11-10-003`, read from their files under `<orgId>/steps/` in the object storage bucket, until the next on-prem feature release; AI and MCP show no steps for them. Keep those files until then. Steps of tests recorded with `2026-01-26-001` or older, which were stored in MongoDB, no longer show. See [Test Steps in ClickHouse](docs/eks/quickstart.md#test-steps-in-clickhouse).

- `/v1` rate limits are set by tier: one test, one spec file, list and metrics queries, signatures, other reads, and writes. The separate limits on attachments, context links, share creation and affected specs are replaced by the writes tier. Limits are logged, not enforced, unless `server.env` sets `V1_RATE_LIMIT_MODE=enforce`. See [/v1 Rate Limits](docs/eks/upgrade-1.2.md#v1-rate-limits).
- A job retried with "Rerun failed jobs" on Azure DevOps gets a run of its own, shared with the jobs retried with it, instead of joining the first run. It needs `@currents/playwright` 1.23.0 or later.

### Fixed
- `volumes` and `volumeMounts`, per deployment and in `global`, render. They failed templating with `did not find expected key`, except on `changestreams`, whose mounts landed in `env`, and a `director.volumes` set without mounts rendered as a second container.
- `global.volumes` and `global.volumeMounts` also reach the pre-upgrade migrations and index-check Jobs and the toolbox pod, as `global.env` does.
- Deleting a run deletes the files attached to the run through `currents.objectStorage.internalEndpoint` when it is set, so it works when the pods can't reach the public storage endpoint.
- The `writer` no longer exits when results arrive without a duration.

### Features
- [`fdc847c`](https://github.com/currents-dev/helm-charts/commit/fdc847cf525bd16345402e1ba5d776fa04b7f2e7) feat: add values to turn on ClickHouse test steps storage (#81)
- [`67b31e6`](https://github.com/currents-dev/helm-charts/commit/67b31e6c647fdffcd196118ca1b26a9cfe4b9e31) feat: run the migrations the new release needs before it serves in a pre-upgrade Job [ENG-2403] (#85)
- [`c22cb67`](https://github.com/currents-dev/helm-charts/commit/c22cb67f37553d34b2e2c924e17ca46f4785904a) feat: pass the credential encryption key from a Secret to every pod [ENG-2686] (#86)
- [`0dae793`](https://github.com/currents-dev/helm-charts/commit/0dae793a2c299ad65bcd3594454298206b10a1b0) feat: add the values of the CI OIDC exchange for record keys and API tokens, off by default [P-ENG-146] (#82)
- [`6ffd2cc`](https://github.com/currents-dev/helm-charts/commit/6ffd2cc13bf99daf3949867a49e9f5ece1ff7b7e) feat: store all test steps in ClickHouse and remove the steps rollout values [ENG-2245] (#84)
- [`f6cc914`](https://github.com/currents-dev/helm-charts/commit/f6cc914d27a2366de119be8579acebf37f311949) feat: encrypt integration credentials with an AWS KMS key [ENG-2276] (#89)

### Bug Fixes
- [`15b1edd`](https://github.com/currents-dev/helm-charts/commit/15b1edd7fbfd9ca9ce5cd4fac6ef38c056f57670) fix: render volumes and volumeMounts on every deployment (#87)


## [currents-1.1.0](https://github.com/currents-dev/helm-charts/releases/tag/currents-1.1.0) - 2026-11-13

Images `2026-11-10-003`: trace links served by the API, AI tasks in an optional `ai-queue-worker` deployment, and a pre-upgrade check of the MongoDB index builds. Upgrade from `1.0.x` following [Upgrading to Chart 1.1](docs/eks/upgrade-1.1.md); from `0.8.x`, follow [Upgrading to Chart 1.0](docs/eks/upgrade-1.0.md) as well.

### Upgrade Notes
- **`director` and `server` pods keep serving for 10 seconds after a rollout starts replacing them** (a `preStop` sleep), so requests that reach a pod while it leaves the Service no longer fail with connection resets. The hook acts on the pod being replaced, so the upgrade to this release still replaces `1.0` pods without it; reporters retry the few resets that causes. Set `director.lifecycle` or `server.lifecycle` to `null` to remove it.
- **AI tasks run in the new `ai-queue-worker` deployment, off by default.** If you set `AI_QUEUE_WORKER_ENABLED=true` on `webhooks` to run AI tasks, AI stops at this upgrade until you set `aiQueueWorker.enabled: true` and move the `LLM_*` settings to `aiQueueWorker.env`. See [AI Queue Worker](docs/eks/upgrade-1.1.md#ai-queue-worker).
- **Every upgrade first runs a `pre-upgrade` hook Job, `currents-index-check`,** which stops the upgrade if the new release's MongoDB index builds are estimated over `indexes.preUpgrade.thresholdSeconds` (600 by default). See [Pre-Upgrade Index Check](docs/eks/upgrade-1.1.md#pre-upgrade-index-check).
- **The scheduler builds six MongoDB indexes and runs five migrations when it starts, which takes seconds.** None of the indexes is on `instances`, `runs` or `testRecord`. On a test install with 3.1 million `instances`, startup finished 18 seconds after the scheduler started. Only the `orchestrationSession` index grows with your history, and the chart's pre-upgrade index check stops the upgrade if it would take longer than the threshold. See [MongoDB Index Builds](docs/eks/upgrade-1.1.md#mongodb-index-builds).
- **Organization API keys, record keys and the SCIM secret get a stored hash.** A key whose value another document also holds is left without one, and the scheduler logs a warning with the documents' ids. See [Keys Left Without a Hash](docs/eks/upgrade-1.1.md#keys-left-without-a-hash) for how to resolve them.

### Added
- **Trace links.** The API answers them at `https://<appHost>/t`, so agents can read a failed test's Playwright trace. Size the server pod for the trace work: see [Trace Links](docs/eks/quickstart.md#trace-links).
- `currents.domains.traceLinkHost` serves trace links on a host of their own, at `https://<traceLinkHost>/t`, and adds that host to the server ingress.

### Features
- [`b55402d`](https://github.com/currents-dev/helm-charts/commit/b55402d4c2d0d6a076147729588226ad455e625c) feat: add the ai-queue-worker deployment [ENG-2181] (#74)
- [`01a19fe`](https://github.com/currents-dev/helm-charts/commit/01a19fe5a38afa126d00a1103c4405917203c328) feat: check what an upgrade's index builds cost before any pod rolls [ENG-1881] (#72)
- [`1c5df53`](https://github.com/currents-dev/helm-charts/commit/1c5df533751875d3fa1856e10372d44fd727df2b) feat: serve trace links on a host of their own, and document trace links on-prem [ENG-2113] (#78)

### Bug Fixes
- [`a76f65f`](https://github.com/currents-dev/helm-charts/commit/a76f65fea17b4187c3d2f4929bf82548edd8a17b) fix: fail templating when a required secret name is unset (#73)
- [`10f9a1d`](https://github.com/currents-dev/helm-charts/commit/10f9a1d6006ca42085399265e69e1d69afb49337) fix: give the pre-upgrade index check AI_QUEUE_WORKER_ENABLED when the AI worker is on [ENG-2181] (#76)
- [`93dfa00`](https://github.com/currents-dev/helm-charts/commit/93dfa000eb14664f8ea87b73566363c7c97dfae4) fix: keep director and server pods serving for 10 s while a rollout replaces them [ENG-2184] (#77)


## [currents-1.0.1](https://github.com/currents-dev/helm-charts/releases/tag/currents-1.0.1) - 2026-10-27

Images `2026-10-14-002`, a patch on `1.0.0` with no values changes. Upgrade to it from `1.0.0`, or straight from `0.8.x` following [Upgrading to Chart 1.0](docs/eks/upgrade-1.0.md): the `1.0.0` breaking changes and upgrade notes still apply.

### Bug Fixes
- [`f2fd600`](https://github.com/currents-dev/helm-charts/commit/f2fd60098cc5b3423b24878a7e69a9e3d0af5c8e) fix: update the images to 2026-10-14-002 so accounts created before 1.0.0 sign in again [ENG-1851] (#66)

  On `1.0.0`, users who signed in before the upgrade were refused: SAML sign-ins with `account_not_linked`, the root admin's password with `INVALID_EMAIL_OR_PASSWORD`. `1.0.1` signs them in with no change to the database, and the scheduler's startup migration drops the `account_issuer_accountId_uidx` index `1.0.0` created. See [Sign-In After the Upgrade](docs/eks/upgrade-1.0.md#sign-in-after-the-upgrade).

### Security
- The `2026-10-14-002` images run Node.js 24.22.1, which fixes [CVE-2026-111497](https://nvd.nist.gov/vuln/detail/CVE-2026-111497): an out-of-bounds write in the Brotli decoder of `node:zlib`, through which crafted Brotli data can corrupt memory and possibly run code. The `2026-10-14-001` images that `1.0.0` deploys run Node.js 24.22.0 without the fix.


## [currents-1.0.0](https://github.com/currents-dev/helm-charts/releases/tag/currents-1.0.0) - 2026-10-14

Images `2026-10-14-001`, the first Currents on-prem feature release since `2026-07-26`, and the chart's first major version. It breaks SAML SSO sign-in until you update your identity provider, so read [Upgrading to Chart 1.0](docs/eks/upgrade-1.0.md) before you upgrade. From 1.0.0 the chart follows semantic versioning (see [Chart Versions](docs/README.md#chart-versions)).

### Breaking Changes
- **The SAML SSO ACS URL moves** from `https://<appHost>/api/auth/sso/saml2/callback/<providerId>` to `https://<appHost>/api/auth/sso/saml2/sp/acs/<providerId>`. The old path answers `404`, so SSO sign-in fails from the upgrade until your IdP sends assertions to the new URL. In your IdP's SAML app:
  - set the Single Sign-On / ACS URL (Entra ID: Reply URL) to the new URL;
  - set the Recipient and Destination URLs to the same URL, since Currents rejects an assertion addressed to any other. In Okta, leaving "Use this for Recipient URL and Destination URL" checked does this;
  - leave the Audience / SP Entity ID as it is: it still equals `currents.sso.saml.issuer`.

  The root admin's email and password sign-in keeps working throughout.
- **SAML sign-ins started from the IdP are refused** (an Okta tile, the Entra My Apps portal) unless `currents.sso.saml.allowIdpInitiated` is `true`. Sign-ins started from the Currents sign-in page work either way.
- **`currents.sso.saml.spCertKey` is removed.** The API never read the certificate it pointed to. Signed AuthnRequests need only `spKeyKey`; upload the matching certificate to your IdP. Remove the value from your values file.

### Upgrade Notes
- **Create the app content bucket first** and set `currents.appContentStorage.bucket`. Without it, context sharing and logo editing are off and session file uploads answer `503`. Its lifecycle rules must be scoped to the share prefixes, because the bucket also holds logos and session files. See [App content bucket](docs/eks/dependencies.md#app-content-bucket).
- **The scheduler builds new MongoDB indexes, then runs migrations, when it starts.**
  - On `instances` it first drops the indexes `0.8.x` reads a run's spec files with, so those reads have no index until the build finishes.
  - The builds load every replica set member, and on a large database they take hours.
  - Estimate the time for your install, and on a large database build the indexes before upgrading, in a maintenance window. See [MongoDB Index Builds](docs/eks/upgrade-1.0.md#mongodb-index-builds).
  - The migrations take about a minute per 100,000 runs.
  - The scheduler pod reports ready before all this finishes, so wait for `Startup tasks complete` in its log, and restart it if a migration logs an error (see [Database Migrations and Startup Tasks](docs/eks/upgrading.md#database-migrations-and-startup-tasks)).
- **SAML SSO requires a signed assertion.** A response whose `Assertion` isn't signed is refused with `SAML_ASSERTION_SIGNATURE_REQUIRED`, even when the response itself is signed. In Okta, set Assertion Signature to Signed. See [SAML SSO](docs/eks/upgrade-1.0.md#saml-sso).
- **Upgrade to `1.0.1` or later.** On `1.0.0`, users who signed in before the upgrade can't sign in. See [Sign-In After the Upgrade](docs/eks/upgrade-1.0.md#sign-in-after-the-upgrade).
- **Back up MongoDB and ClickHouse before upgrading.** `helm rollback` returns the chart and images to `0.8.x` but doesn't undo the migrations.

### Added
- `currents.appContentStorage.*`: the app content bucket for context shares, organization logos and session files. Unset fields fall back to `currents.objectStorage`, so one endpoint and secret can serve both buckets.
- `currents.mcp.enabled`, `currents.mcp.origins`: remote MCP at `https://<appHost>/mcp`, for coding agents using a Currents API key, a personal access token or an OAuth sign-in.
- `currents.oauth.enabled`, `currents.oauth.dynamicClientRegistration`, `currents.oauth.clientIdMetadataDocuments`: the OAuth provider that lets MCP clients sign in with a Currents account.
- `currents.sso.saml.allowIdpInitiated`: accept SAML sign-ins started from the IdP.
- The images add remote MCP, personal access tokens, context sharing, session files and run attachments. See the [Docker Compose changelog](https://github.com/currents-dev/docker/blob/on-prem/2026-10-14-001/on-prem/CHANGELOG.md#2026-10-14-001---2026-10-14) for everything in `2026-10-14-001`.

### Changed
- **Remote MCP and the OAuth provider are on after the upgrade.** `/mcp` answers `401` without a valid credential. OAuth turns on only with `currents.domains.https: true`, or an `appHost` of `localhost` or a `*.localhost` name. Set `currents.mcp.enabled: false` or `currents.oauth.enabled: false` to keep either off.
- **Dependency guidance:** the in-cluster MongoDB, ClickHouse and RustFS setups in the dependencies guide are for evaluation. The Redis the chart can install suits installs up to about 100 runs a day; above that, run your own, and drain its queues before switching (see [Redis](docs/eks/dependencies.md#redis)).
- The docs for chart `0.8.x` stay published at [0.8/docs](https://currents-dev.github.io/helm-charts/0.8/docs/).

### Commits
- [`4da2922`](https://github.com/currents-dev/helm-charts/commit/4da29225402946cf068bd2ebadcaa547730c7e53) feat: expose the app-content bucket, MCP and OAuth [ENG-1740] (#59)
- [`f64819e`](https://github.com/currents-dev/helm-charts/commit/f64819e303516c1cff5cc60f58d2e16c9760e68b) feat: add currents.sso.saml.allowIdpInitiated, the new SAML ACS URL and a 1.0 upgrade guide [ENG-1736] (#61)


## [currents-0.8.1](https://github.com/currents-dev/helm-charts/releases/tag/currents-0.8.1) - 2026-10-07


### Bug Fixes
- [`a2ee577`](https://github.com/currents-dev/helm-charts/commit/a2ee577c872c5b75728427c4dde63e9c1961d24b) fix: update the images to 2026-07-26-006, so the director returns an error instead of restarting when Redis rejects a write, the writer no longer fills its PM2_HOME volume with log files, the dashboard no longer sends errors to Currents' Sentry, and two Redis caches expire sooner
- [`a2ee577`](https://github.com/currents-dev/helm-charts/commit/a2ee577c872c5b75728427c4dde63e9c1961d24b) fix: keep the bundled Redis accepting writes when a snapshot fails [ENG-1707] (#56)


## [currents-0.8.0](https://github.com/currents-dev/helm-charts/releases/tag/currents-0.8.0) - 2026-09-16


### Features
- [`dc36a35`](https://github.com/currents-dev/helm-charts/commit/dc36a35b3ee48a9545d5d68600e9c987bf2e4ef7) feat: allow an external Redis, with credentials from a secret (#54)


## [currents-0.7.5](https://github.com/currents-dev/helm-charts/releases/tag/currents-0.7.5) - 2026-09-09


### Bug Fixes
- [`910a572`](https://github.com/currents-dev/helm-charts/commit/910a572f324aed82806971258599a311615671a5) fix: Bring in new patched images to fix a IRSA memory leak
- [`910a572`](https://github.com/currents-dev/helm-charts/commit/910a572f324aed82806971258599a311615671a5) fix: stop the default probes and pm2 log storage from restarting pods (#52)


## [currents-0.7.4](https://github.com/currents-dev/helm-charts/releases/tag/currents-0.7.4) - 2026-08-13


### Bug Fixes
- [`a999e30`](https://github.com/currents-dev/helm-charts/commit/a999e301c82246f5ab35aae77e13427a97fe1b25) fix: bump version to 0.7.4 and update app version to 2026-07-26-003 (#50)


## [currents-0.7.3](https://github.com/currents-dev/helm-charts/releases/tag/currents-0.7.3) - 2026-08-12


### Other
- [`e1eb2c1`](https://github.com/currents-dev/helm-charts/commit/e1eb2c10bfed1a4dbb5a1329f99c2945453242ed) chore: bump version to 0.7.3 and update app version to 2026-07-26-002 (#48)


## [currents-0.7.2](https://github.com/currents-dev/helm-charts/releases/tag/currents-0.7.2) - 2026-08-02


### Bug Fixes
- [`cd03b76`](https://github.com/currents-dev/helm-charts/commit/cd03b761370a9f75a0d52cb98f5012eedf79a935) fix: expose the ses email transporter so smtp isn't hardcoded (#46)


## [currents-0.7.1](https://github.com/currents-dev/helm-charts/releases/tag/currents-0.7.1) - 2026-07-28


### Features
- [`00cb7eb`](https://github.com/currents-dev/helm-charts/commit/00cb7eb80bfda08281269a3bdde4874520d1282f) feat: Add a data importer for bringing cloud data into onPrem (#44)
- [`021d5b5`](https://github.com/currents-dev/helm-charts/commit/021d5b52677ab563e35b74e2ee5a9cb999181de4) feat: bump image to the July 26 2026 release to include data importer


## [currents-0.7.0](https://github.com/currents-dev/helm-charts/releases/tag/currents-0.7.0) - 2026-07-15


### Features
- [`ad3c86d`](https://github.com/currents-dev/helm-charts/commit/ad3c86d398787e36f790457c8a72edbde2acbe5c) [ENG-715] feat: Update workflows and add SAML SSO support (#42)
- Bump to the July 15 2026 image release of Currents


## [currents-0.6.0](https://github.com/currents-dev/helm-charts/releases/tag/currents-0.6.0) - 2026-03-26


### Features
- [`5b1e3f9`](https://github.com/currents-dev/helm-charts/commit/5b1e3f91c7e2de4f7e93823dd596010136d5cbed) Replace elasticsearch with clickhouse in the EKS setup docs (#38)
- [`be331f0`](https://github.com/currents-dev/helm-charts/commit/be331f0f74091f1240c7a06a3542f801588f3f8f) Swap minio for rustfs (#39)
- [`6b5ff24`](https://github.com/currents-dev/helm-charts/commit/6b5ff24b89ec2696b5fbc8ea6da79f69fabe60c9) Better auth (#40)


## [currents-0.5.0](https://github.com/currents-dev/helm-charts/releases/tag/currents-0.5.0) - 2025-10-02

- [`4857485`](https://github.com/currents-dev/helm-charts/commit/485748546cfbcd966b73feb951cd24f3d224f3fd) fix: typo in iam doc permissions (#35)
- [`dfc5f11`](https://github.com/currents-dev/helm-charts/commit/dfc5f112de338861878399548529f9a56f0c5d46) feat: Update the image tag to 2025-10-02-001 (#36)
  - Support for Tagging tests in Currents Actions ([details](https://currents.featurebase.app/changelog/action-engine-update-label-add-tags-error-condition))
  - A refreshed, more polished UI that brings consistent components, fonts and sizing among all the pages
  - Security updates to dependencies

## [currents-0.4.0](https://github.com/currents-dev/helm-charts/releases/tag/currents-0.4.0) - 2025-06-10

- Update to the `2025-06-10-001` image version. Bringing in May 2025 updates.
  - Batched Orchestration support ([details]((https://changelog.currents.dev/changelog/more-effective-ci-orchestration-currentsplaywright1130)))
  - Error Explorer Improvements ([details](https://changelog.currents.dev/changelog/error-explorer-improvements))
  - Improved Integrations UI ([details](https://changelog.currents.dev/changelog/improved-integrations))

## [currents-0.3.0](https://github.com/currents-dev/helm-charts/releases/tag/currents-0.3.0) - 2025-04-23

New release supports using IAM service account roles for EKS

- [`9032de5`](https://github.com/currents-dev/helm-charts/commit/9032de5fa3bd814cb1cfe4600d4d747feafe01b2) feat: Update the image tag to 2025-04-23-001 (#29)

## [currents-0.2.1](https://github.com/currents-dev/helm-charts/releases/tag/currents-0.2.1) - 2025-04-17

- [`6572449`](https://github.com/currents-dev/helm-charts/commit/65724496022119dd21084e36a2ea57d69275e2cb) fix: enable s3 region to be configured (#25)

## [currents-0.2.0](https://github.com/currents-dev/helm-charts/releases/tag/currents-0.2.0) - 2025-04-09

- [`f45ae1d`](https://github.com/currents-dev/helm-charts/commit/f45ae1d6b3239ba9e6b2383c8e30b507dc7e1670) fix: Point to the director url in the dashboard (#17)
- [`1412b80`](https://github.com/currents-dev/helm-charts/commit/1412b80a26c12f854b94261341c70bfe0c8caa78) [CSR-2410] feat: Simplify number of places domains need to be specified (#15)

## [currents-0.1.1](https://github.com/currents-dev/helm-charts/releases/tag/currents-0.1.1) - 2025-04-04

- [`5e4279e`](https://github.com/currents-dev/helm-charts/commit/5e4279e1344e8e5ec47812ffd1891ff0cd1630ea) feat: Expose the SMTP settings (#8)
- [`720d9fb`](https://github.com/currents-dev/helm-charts/commit/720d9fb255867ff3201322ffa215a2a0e7ff4793) fix: Assign the es indexes (#7)
- [`173734c`](https://github.com/currents-dev/helm-charts/commit/173734cfab8b4f35667d9df0c8388be6d1d2a33a) fix: add webhooks service to heml chart (#5)
- [`3eeca3c`](https://github.com/currents-dev/helm-charts/commit/3eeca3c217fa9af7d5ed8205572faa2b334be0ea) Merge pull request #4 from currents-dev/chore/move-user-config

## [currents-0.1.0](https://github.com/currents-dev/helm-charts/releases/tag/currents-0.1.0) - 2025-03-27

- [`ece5a9d`](https://github.com/currents-dev/helm-charts/commit/ece5a9dbe3b3402503a6b73cee75e692bb7ec6f1) feat: initial chart
