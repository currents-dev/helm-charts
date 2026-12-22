# Configuration Reference

![Version: 1.1.0](https://img.shields.io/badge/Version-1.1.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 2026-11-10-003](https://img.shields.io/badge/AppVersion-2026--11--10--003-informational?style=flat-square)

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| oci://registry-1.docker.io/bitnamicharts | redis | 20.2.1 |

The following table lists the configurable parameters of the `currents` chart and their default values:

## Values

### Required

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| currents.domains.appHost | string | `"currents-app.localhost"` | The host for the app |
| currents.domains.recordApiHost | string | `"currents-record.localhost"` | The host for the recording endpoint that the test reporters communicate with |
| currents.rootUser.password.secretName | string | `""` | The K8s secret containing the root user password, used for the first sign-in only. Templating fails when it is unset, because the server refuses to start without `ON_PREM_PASSWORD`. Generate one with `openssl rand -hex 16`. |
| currents.email.smtp.host | string | `""` | the SMTP server to use. Required unless `transporter` is `ses`. |
| currents.email.smtp.secretName | string | `""` | K8s secret to use for the SMTP username/password. Required unless `transporter` is `ses`. |
| currents.betterAuth.secretName | string | `""` | The K8s secret containing the secret the server signs session cookies with. Templating fails when it is unset, because the server refuses to start without `BETTER_AUTH_SECRET`. Generate one with `openssl rand -hex 32`. |
| currents.apiInternalToken.secretName | string | `""` | The K8s secret holding the token the director authenticates to the server with; both deployments read it. Templating fails when it is unset, because an empty `API_SECRET` leaves the director unable to cancel runs. Generate at least 32 random characters with `openssl rand -hex 32`. |
| currents.clickhouse.user.secretName | string | `""` | The k8s secret to use for the ClickHouse password |
| currents.clickhouse.user.secretPasswordKey | string | `""` | The k8s secret key to use to access the ClickHouse password |
| currents.clickhouse.user.secretAccessTokenKey | string | `""` | The k8s secret key to use to access the ClickHouse access token |
| currents.clickhouse.host | string | `""` | The ClickHouse host to use |
| currents.objectStorage.endpoint | string | `""` | The object storage endpoint to use |
| currents.objectStorage.secretName | string | `""` | The K8s secret to use for the object storage access key |
| currents.objectStorage.bucket | string | `""` | The object storage bucket to use |
| currents.mongoConnection.secretName | string | `""` | The K8s secret to use for the MongoDB connection string |
| currents.mongoConnection.key | string | `""` | The K8s secret key to use for the MongoDB connection string |
| currents.gitlab.state.secretName | string | `""` | The K8s secret to use for the GitLab state key |
| currents.gitlab.state.secretKey | string | `""` | The K8s secret key to use for the GitLab state key |
| currents.credentialsEncryption.secretName | string | `""` | The K8s secret that holds `CREDENTIALS_ENCRYPTION_KEYS`, the key that encrypts the integration credentials stored in MongoDB. Format: a comma-separated list of `<keyId>:<base64 32-byte key>`; the first key encrypts, and every key decrypts. Back it up apart from the database: without it every integration has to be reconnected |
| currents.credentialsEncryption.secretKey | string | `"keys"` | The K8s secret key that holds `CREDENTIALS_ENCRYPTION_KEYS` |
| redis.enabled | bool | `false` | Install Redis with the chart (the Bitnami Redis chart; see https://github.com/bitnami/charts/blob/main/bitnami/redis/ for its values). Suits installs recording up to about 100 runs a day. With hundreds of runs a day or very large runs, point the chart at a Redis you run instead (see Redis in docs/eks/dependencies.md). |

### Frequently Used

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| currents.domains.https | bool | `true` | Whether to use https or http |
| currents.rootUser.password.key | string | `"password"` | The K8s secret key for the root user password |
| currents.email.smtp.secretUserKey | string | `"username"` | The K8s secret key to use for the SMTP username |
| currents.email.smtp.secretPasswordKey | string | `"password"` | The K8s secret key to use for the SMTP password |
| currents.betterAuth.key | string | `"secret"` | The K8s secret key for the Better Auth secret |
| currents.apiInternalToken.key | string | `"token"` | The K8s secret key to use for the internal API token |
| currents.redis.connection | object | `{"key":"uri","readerKey":"","secretName":""}` | Read the connection URI from a K8s secret instead of composing it from the fields above. Needed for any Redis that requires credentials: the composed URI is rendered into the pod spec, so an AUTH token set that way would be readable by anyone who can describe a pod. Leave unset to use the bundled Redis. |
| currents.clickhouse.user.username | string | `"currents"` | The ClickHouse username to use |
| currents.clickhouse.tls.enabled | bool | `true` | Whether to use TLS for the ClickHouse connection |
| currents.objectStorage.secretIdKey | string | `"keyId"` | The K8s secret key to use for the object storage access key ID |
| currents.objectStorage.secretAccessKey | string | `"keySecret"` | The K8s secret key to use for the object storage secret access key |
| global.imagePullSecrets | list | `[]` | Reference to one or more secrets to be used when pulling images. [Pull an Image from a Private Registry](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/). |
| director.resources | object | `{}` | Resources to provide [Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) |
| director.ingress.enabled | bool | `false` (but can also be turned on by currents.ingress.enabled) | Whether to enable the director ingress |
| director.ingress.className | string | `""` | The ingress class to use |
| director.ingress.annotations | object | `{}` | Annotations to add to the ingress |
| director.ingress.hosts | list | see [values.yaml] for default values | The hosts to use for the ingress |
| director.ingress.tls | list | see [values.yaml] for default values | The TLS configuration for the ingress |
| server.resources | object | `{}` | Resources to provide [Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) |
| server.ingress.enabled | bool | `false` (but can also be turned on by currents.ingress.enabled) | Whether to enable the server ingress |
| server.ingress.className | string | `""` | The ingress class to use |
| server.ingress.annotations | object | `{}` | Annotations to add to the ingress |
| server.ingress.hosts | list | see [values.yaml] for default values | The hosts to use for the ingress |
| server.ingress.tls | list | see [values.yaml] for default values | The TLS configuration for the ingress |
| writer.resources | object | `{}` (defaults to global.resources) | Resources to provide [Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) |
| scheduler.resources | object | `{}` (defaults to global.resources) | Resources to provide [Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) |
| changestreams.resources | object | `{}` (defaults to global.resources) | Resources to provide [Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) |
| webhooks.resources | object | `{}` (defaults to global.resources) | Resources to provide [Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) |
| aiQueueWorker.resources | object | `{}` (defaults to global.resources) | Resources to provide [Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) |

### SAML SSO

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| currents.sso.saml.enabled | bool | `false` | Enable SAML SSO. Requires `issuer` and `metadataSecretName` below (a K8s secret holding your IdP metadata XML). Turns on email-first SSO login. |
| currents.sso.saml.issuer | string | `""` | SP entityID / audience presented to your IdP. A stable opaque identifier (e.g. `currents-onprem:your-org`), NOT a URL. Must match the Audience / SP Entity ID configured in your IdP. |
| currents.sso.saml.providerId | string | `"onprem-saml"` | Provider id; recommend your IdP service name (e.g. `okta`). Becomes the last path segment of the ACS URL, `https://<appHost>/api/auth/sso/saml2/sp/acs/<providerId>`. |
| currents.sso.saml.metadataSecretName | string | `""` | K8s secret holding the IdP metadata XML (and the SP key, when signing requests). Mounted read-only at /etc/currents/sso. See the SAML SSO guide for how to create it. |
| currents.sso.saml.metadataKey | string | `"idp-metadata.xml"` | The secret key (file name) of the IdP metadata XML |
| currents.sso.saml.defaultRole | string | `"member"` | Role granted to auto-provisioned SSO users |
| currents.sso.saml.allowedDomains | string | `""` | Comma-separated email domains allowed to sign in via SSO (optional allow-list) |
| currents.sso.saml.authnRequestsSigned | bool | `false` | Sign outbound AuthnRequests. Requires the SP key (below) in the same secret; upload the matching certificate to your IdP. |
| currents.sso.saml.spKeyKey | string | `"sp-key.pem"` | Secret key (file name) of the SP private key PEM (only when authnRequestsSigned=true) |
| currents.sso.saml.allowIdpInitiated | bool | `false` | Accept sign-ins started from the IdP (for example its app dashboard), which carry no request from Currents to match. Off: such a sign-in is refused, and users start from the Currents sign-in page. |

### Remote MCP and OAuth

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| currents.mcp.enabled | bool | `true` | Serve remote MCP at `/mcp`, so coding agents can use Currents tools over HTTP. Clients authenticate with an API key or personal access token, or with OAuth (below). Requests without a valid credential get a 401. |
| currents.mcp.origins | string | `""` | Other origins clients reach `/mcp` on, comma separated (e.g. `https://mcp.example.com`) |
| currents.oauth.enabled | bool | `true` | Let MCP clients sign in with a Currents account instead of a key. Serves `/api/auth/oauth2/*` and `/.well-known/oauth-*`; the issuer and token audience come from `domains.appHost`. Rendered only when `domains.https` is true, or `appHost` is `localhost` or a `*.localhost` name (for an evaluation without TLS): on any other http host the API would refuse to start, so OAuth stays off there. |
| currents.oauth.dynamicClientRegistration | bool | `true` | Let clients register themselves, the way to add a client without internet access |
| currents.oauth.clientIdMetadataDocuments | bool | `true` | Accept clients identified by a client ID metadata document: an https URL the API fetches. Hosts that resolve to private, loopback or link-local addresses are refused, so a client can't name a service inside the cluster. |

### CI OIDC Token Exchange

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| currents.oidcTokenExchange.enabled | bool | `false` | Let a CI job get a record key in exchange for the OIDC token its CI provider gives it, so no record key is stored as a CI secret. The job gets the key with `currents ci auth` (`@currents/cmd` 3.4.0 or later). The trust policy sets how long the key lasts: 6 hours by default, 15 minutes to 24 hours. Off by default. The director then needs outbound https access to the CI providers' public OIDC endpoints (GitHub Actions, GitLab.com, CircleCI, Buildkite, Bitbucket Pipelines, Google Cloud, Amazon EKS): it does not work without internet access, unless the issuers are self-managed ones listed in `extraIssuers`. See [CI OIDC Token Exchange](./eks/quickstart.md#ci-oidc-token-exchange-optional). |
| currents.oidcTokenExchange.audience | string | `""` | Required when `enabled` is true, with no default: templating fails when it is empty. A name for this install of the form `currents:record-key:<company>`: `currents ci auth exchange` stops on a name of another form. It is not a URL, so a change of DNS does not affect it. A token is accepted only when its audience is exactly this string, so the CI jobs have to ask for a token with it. Templating fails on `currents:record-key` or `currents:api` alone, the names Currents cloud uses, because a token made for the cloud would then be accepted. |
| currents.oidcTokenExchange.trustForwardedFor | bool | `false` | Count the requests of the record key and API token exchanges per client address by the last `X-Forwarded-For` entry. Set it to `true` only when a proxy or load balancer in front of the director appends the client's address to that header and passes on none that the caller wrote: otherwise a caller writes the header and gets a new count for each request. Off, the limit counts the address of the connection, which behind a proxy is the proxy's, so every caller shares 120 requests a minute. Rendered on the director whenever it is true, also with both exchanges off, because revoking an API token is served and counted then too. |
| currents.oidcTokenExchange.extraIssuers | list | `[]` | Self-managed GitLab and GitHub Enterprise Server instances whose jobs may exchange tokens, besides the cloud providers. A list of `provider=issuer` entries, at most 20, for example `gitlab=https://gitlab.acme.internal` and `github=https://ghes.acme.internal/_services/token`. The director and the server read it and refuse to start with an invalid value, so it is rendered on both while the list is not empty, whether or not `enabled` is true. Each issuer is `https`, with the host in lowercase and no user, password, trailing slash, query or fragment: templating fails otherwise. The director needs outbound https access to each host. For a certificate from an internal CA, set `NODE_EXTRA_CA_CERTS` on the director with `director.env`, `director.volumes` and `director.volumeMounts`. See [CI OIDC Token Exchange](./eks/quickstart.md#ci-oidc-token-exchange-optional). |

### CI OIDC API Tokens

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| currents.oidcApiTokens.enabled | bool | `false` | Let a CI job get an API token in exchange for the OIDC token its CI provider gives it, so no API key is stored as a CI secret. The trust policy sets how long the token lasts: 15 minutes by default, 5 minutes to 6 hours. Off by default. It is separate from `oidcTokenExchange.enabled`: either can be on without the other. The director needs the same outbound https access as for `oidcTokenExchange`, and uses `oidcTokenExchange.trustForwardedFor` and `oidcTokenExchange.extraIssuers`. See [CI OIDC API Tokens](./eks/quickstart.md#ci-oidc-api-tokens-optional). |
| currents.oidcApiTokens.audience | string | `""` | Required when `enabled` is true, with no default: templating fails when it is empty. A name for this install of the form `currents:api:<company>`. A token is accepted only when its audience is exactly this string. It must differ from `oidcTokenExchange.audience`: templating fails when both exchanges are on and the names are equal, and the director does not start with equal names, because a CI token made for recording could then be exchanged for an API token too. Templating fails on `currents:record-key` or `currents:api` alone, the names Currents cloud uses, because a token made for the cloud would then be accepted. |
| currents.oidcApiTokens.policiesEnabled | bool | `false` | Let organization admins add API token trust policies in the dashboard. Without it, the server refuses to create them; existing policies can still be listed and removed. Off by default. Turn it on once `enabled` is true, since a policy does nothing while the exchange is off. |

### Test Steps in ClickHouse

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| currents.testSteps.dualWriteFrom | string | `""` | Store test steps in ClickHouse for tests that start at or after this time, in object storage as well. An ISO 8601 timestamp with a timezone, for example `2026-12-01T00:00:00Z`. Empty keeps steps in object storage only. Set it to a time that has not come yet, after the pods have rolled. The director and the writer both get this value. See [Test Steps in ClickHouse](./eks/quickstart.md#test-steps-in-clickhouse-optional). |
| currents.testSteps.onlyFrom | string | `""` | Store test steps in ClickHouse only, and read them from there, for tests that start at or after this time. Same format as `dualWriteFrom`, and it wins when both match. Set it only after steps from `dualWriteFrom` show in the dashboard, and only when the writer, the server and `aiQueueWorker` reach ClickHouse: with ClickHouse unreachable, new steps are lost. |
| currents.testSteps.retentionDays | string | `""` | Days the writer keeps steps in ClickHouse, rounded up to 7, 14, 21, 30, 60, 90, 180 or 365. Empty keeps the default of 21. Applies to steps inserted after the writer restarts. To change it, scale the writer deployment to 0, wait until no writer pod is left (including Terminating ones), upgrade, then scale it back: writers rolled one at a time can store two versions of one test with different expiry dates. |

### App Content Storage

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| currents.appContentStorage.bucket | string | `""` | The bucket for context shares, organization logos and session files, separate from the artifact bucket. Unset, context sharing and logo editing are off and session file uploads answer 503. Create it with the lifecycle rules in [App content bucket](./eks/dependencies.md#app-content-bucket). |
| currents.appContentStorage.endpoint | string | `objectStorage.endpoint` | Endpoint browsers reach the bucket on: session files and logos use presigned URLs |
| currents.appContentStorage.internalEndpoint | string | `objectStorage.internalEndpoint` when `endpoint` is unset | Endpoint the pods reach the bucket on |
| currents.appContentStorage.region | string | `objectStorage.region` when `endpoint` is unset | The bucket's region |
| currents.appContentStorage.secretName | string | `objectStorage.secretName` | K8s secret holding the access key. Leave this and `objectStorage.secretName` unset to use the pod's IAM role (IRSA). |
| currents.appContentStorage.secretIdKey | string | `objectStorage.secretIdKey` | The K8s secret key for the access key ID |
| currents.appContentStorage.secretAccessKey | string | `objectStorage.secretAccessKey` | The K8s secret key for the secret access key |
| currents.appContentStorage.pathStyle | bool | `objectStorage.pathStyle` | Whether to use path style access |

### Other Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| currents.domains.traceLinkHost | string | `""` | A host of their own for trace links, which the API otherwise serves at `<appHost>/t`. Links then point at `<traceLinkHost>/t`, and the server ingress, when enabled, routes `/t` on this host to the server. The host needs DNS pointing at the ingress, and a TLS certificate when `https` is on. |
| currents.rootUser.email | string | `"admin@{{ .Values.currents.domains.appHost }}"` | The email address of the root user |
| currents.imageTag | string | `"2026-11-10-003"` | The image tag to use for the Currents images |
| currents.email.transporter | string | `"smtp"` | Which transport to send outgoing email through: `smtp` or `ses`. With `ses` the SMTP settings are ignored and no SMTP credentials are needed — the AWS SDK resolves credentials from the pod itself, so grant the Currents service account permission to send. See [Using IAM Roles for Sending Email with SES](./eks/iam.md#using-iam-roles-for-sending-email-with-ses). |
| currents.email.from | tpl/string | `""` | The email address to send from. Defaults to `currents.email.smtp.from` when unset, which is retained for compatibility. |
| currents.email.ses.region | string | `""` | The AWS region to send through. Required when `transporter` is `ses`, and the `from` address must be a verified identity in that region. |
| currents.email.smtp.port | int | `587` | The SMTP server port to use |
| currents.email.smtp.from | tpl/string | `"Currents Report <report@{{ .Values.currents.domains.appHost }}>"` | The email address to send from |
| currents.email.smtp.tls | bool | `false` | Whether the SMTP server uses TLS |
| currents.email.inviteFrom | tpl/string | `""` | The email address to send invitations from |
| currents.email.inviteExpirationDays | string | `""` | Number of days before invitation links expire |
| currents.email.reportsBcc | string | `""` | BCC address for automated report emails |
| currents.email.inviteBcc | string | `""` | BCC address for invitation emails |
| currents.email.linksBaseUrl | string | `""` | Base URL for links in emails (defaults to APP_BASE_URL if empty) |
| currents.ingress.enabled | bool | `false` | Whether to enable the both default ingresses (server, and director) |
| currents.redis.host | tpl | `{{ .Release.Name }}-redis-master` | set the redis hostname to talk to. The default names the bundled Redis's service, which only exists when `redis.enabled` is true — point this at your own server otherwise. |
| currents.redis.readerHost | tpl | `""` | hostname for read-only traffic. A managed Redis usually publishes a separate reader endpoint; leaving this empty sends reads to `host`, which is the primary. |
| currents.redis.port | int | `6379` | The port to connect on |
| currents.redis.tls.enabled | bool | `false` | Connect with `rediss://`. Set this for a managed Redis with encryption in transit. |
| currents.redis.connection.secretName | string | `""` | Secret holding the full URI, e.g. `rediss://:<auth-token>@host:6379` |
| currents.redis.connection.key | string | `"uri"` | Secret key for the primary URI |
| currents.redis.connection.readerKey | string | `""` | Secret key for the read-only URI. Defaults to `key` when unset. |
| currents.clickhouse.port | int | `8123` | The ClickHouse port to use |
| currents.objectStorage.internalEndpoint | string | `""` | The object storage internal endpoint to use (for internal communication) |
| currents.objectStorage.region | string | `""` | The region to use for the object storage |
| currents.objectStorage.pathStyle | bool | `false` | Whether to use path style access for the object storage |
| currents.logger.apiEndpoint | string | `""` | The coralogix API endpoint to use |
| currents.logger.apiSecretName | string | `""` | The k8s secret to use for the coralogix private key |
| currents.logger.apiSecretKey | string | `"apiKey"` | The k8s secret key to use for the coralogix private key |
| global.imagePullPolicy | string | `"IfNotPresent"` | The image pull policy to use for all images |
| global.additionalLabels | object | `{}` | Labels to apply to all resources. |
| global.podAnnotations | object | `{}` | This is for setting Kubernetes Annotations to a Pod |
| global.env | list | `[]` | Additional environment variables to pass to binary. |
| global.containerSecurityContext | dict | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"readOnlyRootFilesystem":true}` | Container Security Context to be set on the pods [Configure a Security Context for a Pod or Container](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/). |
| global.securityContext | dict | `{"fsGroup":1000,"fsGroupChangePolicy":"OnRootMismatch","runAsNonRoot":true,"runAsUser":1000,"seccompProfile":{"type":"RuntimeDefault"}}` | Pod Security Context. [Configure a Security Context for a Pod or Container](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/). |
| global.revisionHistoryLimit | string | `nil` | The number of old ReplicaSets to retain to allow rollback (if not set, the default Kubernetes value is set to 10). |
| global.priorityClassName | string | `""` | The optional priority class to be used for the currents pods. |
| global.volumes | list | `[]` | Additional volumes on every Deployment, the pre-upgrade migrations and index-check Jobs, and the toolbox pod. |
| global.volumeMounts | list | `[]` | Additional volumeMounts on every Deployment, the pre-upgrade migrations and index-check Jobs, and the toolbox pod. |
| global.nodeSelector | object | `{"kubernetes.io/os":"linux"}` | This default ensures that Pods are only scheduled to Linux nodes. It prevents Pods being scheduled to Windows nodes in a mixed OS cluster. |
| global.tolerations | list | `[]` |  |
| global.affinity | object | `{}` |  |
| director.name | string | `"director"` |  |
| director.replicas | int | `1` |  |
| director.image.registry | string | `"513558712013.dkr.ecr.us-east-1.amazonaws.com"` | The container registry to pull the manager image from. |
| director.image.repository | string | `"currents/on-prem/director"` | The container image for Currents Director. |
| director.image.tag | string | `""` | Override the image tag to deploy by setting this variable. |
| director.image.digest | string | `""` | Setting a digest will override any tag. |
| director.image.pullPolicy | string | `""` | default to the same as global.image.pullPolicy |
| director.lifecycle | object | `{"preStop":{"exec":{"command":["sleep","10"]}}}` | Container lifecycle hooks. The default `preStop` sleep keeps a pod that a rollout is replacing serving for 10 s while it is removed from the Service. Without it the pod stops at once, and requests that still reach it fail with connection resets. Set `null` to remove the hook. The sleep must stay shorter than the pod's termination grace period (30 s). |
| director.deploymentStrategy | object | `{}` | Deployment update strategy for Currents deployment. [Kubernetes documentation](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#strategy) |
| director.env | list | `[]` | Env variables to pass to the container |
| director.volumes | list | `[]` | Additional volumes on the output Deployment definition. |
| director.volumeMounts | list | `[]` | Additional volumeMounts on the output Deployment definition. |
| director.startupProbe | object | `{"failureThreshold":30,"httpGet":{"path":"/","port":"http"},"periodSeconds":10,"timeoutSeconds":5}` | Startup probe. While it is running the liveness and readiness probes are held off, so a slow start is not mistaken for an unhealthy container. |
| director.livenessProbe | object | `{"failureThreshold":6,"httpGet":{"path":"/","port":"http"},"periodSeconds":20,"timeoutSeconds":10}` | Liveness probe to check if the container is alive. `timeoutSeconds` is set explicitly: Kubernetes defaults it to 1 second, and a service that is merely busy answers more slowly than that under load, which turns a slow pod into a restarting one. |
| director.readinessProbe | object | `{"failureThreshold":3,"httpGet":{"path":"/","port":"http"},"periodSeconds":10,"timeoutSeconds":5}` | Readiness probe to check if the container is ready |
| director.nodeSelector | object | `{}` (defaults to global.nodeSelector) | [Node selector] |
| director.tolerations | list | `[]` (defaults to global.tolerations) | [Tolerations] for use with node taints |
| director.affinity | object | `{}` (defaults to the global.affinity preset) | Assign custom [affinity] rules to the deployment |
| director.service | object | `{"port":1234,"type":"ClusterIP"}` | This is for setting up a service [more information](https://kubernetes.io/docs/concepts/services-networking/service/) |
| server.name | string | `"server"` |  |
| server.replicas | int | `1` |  |
| server.image.registry | string | `"513558712013.dkr.ecr.us-east-1.amazonaws.com"` | The container registry to pull the manager image from |
| server.image.repository | string | `"currents/on-prem/api"` | The container image for Currents Server API |
| server.image.tag | string | `""` | Override the image tag to deploy by setting this variable |
| server.image.digest | string | `""` | Setting a digest will override any tag |
| server.image.pullPolicy | string | `""` | defaults to global.image.pullPolicy |
| server.lifecycle | object | `{"preStop":{"exec":{"command":["sleep","10"]}}}` | Container lifecycle hooks. The default `preStop` sleep keeps a pod that a rollout is replacing serving for 10 s while it is removed from the Service. Without it the pod stops at once, and requests that still reach it fail with connection resets. Set `null` to remove the hook. The sleep must stay shorter than the pod's termination grace period (30 s). |
| server.deploymentStrategy | object | `{}` | Deployment update strategy for Currents deployment |
| server.env | list | `[]` | Env variables to pass to the container |
| server.volumes | list | `[]` | Additional volumes on the output Deployment definition |
| server.volumeMounts | list | `[]` | Additional volumeMounts on the output Deployment definition |
| server.pm2HomeSizeLimit | string | `"256Mi"` | Size of the emptyDir backing PM2_HOME (`/home/node/.pm2`). It holds pm2's sockets and, for services started from an ecosystem file, its log files. Disk-backed on purpose: on a memory-backed volume those log files count against the pod's memory limit and the container is OOMKilled under load. |
| server.startupProbe | object | `{"failureThreshold":30,"httpGet":{"path":"/","port":"http"},"periodSeconds":10,"timeoutSeconds":5}` | Startup probe. While it is running the liveness and readiness probes are held off, so a slow start is not mistaken for an unhealthy container. |
| server.livenessProbe | object | `{"failureThreshold":6,"httpGet":{"path":"/","port":"http"},"periodSeconds":20,"timeoutSeconds":10}` | Liveness probe to check if the container is alive. `timeoutSeconds` is set explicitly: Kubernetes defaults it to 1 second, and a service that is merely busy answers more slowly than that under load, which turns a slow pod into a restarting one. |
| server.readinessProbe | object | `{"failureThreshold":3,"httpGet":{"path":"/","port":"http"},"periodSeconds":10,"timeoutSeconds":5}` | Readiness probe to check if the container is ready |
| server.nodeSelector | object | `{}` (defaults to global.nodeSelector) | [Node selector] |
| server.tolerations | list | `[]` (defaults to global.tolerations) | [Tolerations] for use with node taints |
| server.affinity | object | `{}` (defaults to the global.affinity preset) | Assign custom [affinity] rules to the deployment |
| server.service | object | `{"port":4000,"type":"ClusterIP"}` | This is for setting up a service [more information](https://kubernetes.io/docs/concepts/services-networking/service/) |
| writer.name | string | `"writer"` |  |
| writer.replicas | int | `1` |  |
| writer.image.registry | string | `"513558712013.dkr.ecr.us-east-1.amazonaws.com"` |  |
| writer.image.repository | string | `"currents/on-prem/writer"` |  |
| writer.image.tag | string | `""` | Override the image tag to deploy by setting this variable |
| writer.image.digest | string | `""` | Setting a digest will override any tag |
| writer.image.pullPolicy | string | `""` | defaults to global.image.pullPolicy |
| writer.deploymentStrategy | object | `{}` | Deployment update strategy for Currents deployment |
| writer.env | list | `[]` | Env variables to pass to the container |
| writer.volumes | list | `[]` | Additional volumes on the output Deployment definition |
| writer.volumeMounts | list | `[]` | Additional volumeMounts on the output Deployment definition |
| writer.pm2Instances | int | `2` | Node processes pm2 runs per writer pod. Each is single threaded, so a pod with more than one core does no more work until this is raised. Matches the value the hosted service runs. |
| writer.pm2HomeSizeLimit | string | `"256Mi"` | Size of the emptyDir backing PM2_HOME (`/home/node/.pm2`). It holds pm2's sockets and, for services started from an ecosystem file, its log files. Disk-backed on purpose: on a memory-backed volume those log files count against the pod's memory limit and the container is OOMKilled under load. |
| writer.startupProbe | object | `{"exec":{"command":["./node_modules/.bin/pm2","show","writer-service"]},"failureThreshold":30,"periodSeconds":10,"timeoutSeconds":15}` | Startup probe. While it is running the liveness and readiness probes are held off, so a slow start is not mistaken for an unhealthy container. |
| writer.livenessProbe | object | `{"exec":{"command":["./node_modules/.bin/pm2","show","writer-service"]},"failureThreshold":5,"periodSeconds":30,"timeoutSeconds":15}` | Liveness probe to check if the container is alive. The command forks a Node CLI, which cannot finish within the 1 second Kubernetes defaults `timeoutSeconds` to while the container is under CPU pressure. Timed-out probe processes then accumulate and make the pressure worse. |
| writer.readinessProbe | object | `{"exec":{"command":["./node_modules/.bin/pm2","show","writer-service"]},"failureThreshold":5,"periodSeconds":30,"timeoutSeconds":15}` | Readiness probe to check if the container is ready |
| writer.nodeSelector | object | `{}` (defaults to global.nodeSelector) | [Node selector] |
| writer.tolerations | list | `[]` (defaults to global.tolerations) | [Tolerations] for use with node taints |
| writer.affinity | object | `{}` (defaults to the global.affinity preset) | Assign custom [affinity] rules to the deployment |
| scheduler.name | string | `"scheduler"` |  |
| scheduler.image.registry | string | `"513558712013.dkr.ecr.us-east-1.amazonaws.com"` | The container registry to pull the manager image from |
| scheduler.image.repository | string | `"currents/on-prem/scheduler"` | The container image for Currents Server API |
| scheduler.image.tag | string | `""` | Override the image tag to deploy by setting this variable |
| scheduler.image.digest | string | `""` | Setting a digest will override any tag |
| scheduler.image.pullPolicy | string | `""` | defaults to global.image.pullPolicy |
| scheduler.startup.persistence | object | See [values.yaml] for default values | Persistence settings used to optimize startup tasks (avoid rerun startup tasks on restart) |
| scheduler.deploymentStrategy | object | `{"type":"Recreate"}` | Deployment update strategy for Currents deployment. [Kubernetes documentation](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#strategy) |
| scheduler.env | list | `[]` | Env variables to pass to the container |
| scheduler.volumes | list | `[]` | Additional volumes on the output Deployment definition |
| scheduler.volumeMounts | list | `[]` | Additional volumeMounts on the output Deployment definition |
| scheduler.pm2HomeSizeLimit | string | `"256Mi"` | Size of the emptyDir backing PM2_HOME (`/home/node/.pm2`). It holds pm2's sockets and, for services started from an ecosystem file, its log files. Disk-backed on purpose: on a memory-backed volume those log files count against the pod's memory limit and the container is OOMKilled under load. |
| scheduler.startupProbe | object | `{"exec":{"command":["./node_modules/.bin/pm2","show","dist"]},"failureThreshold":30,"periodSeconds":10,"timeoutSeconds":15}` | Startup probe. While it is running the liveness and readiness probes are held off, so a slow start is not mistaken for an unhealthy container. |
| scheduler.livenessProbe | object | `{"exec":{"command":["./node_modules/.bin/pm2","show","dist"]},"failureThreshold":5,"periodSeconds":30,"timeoutSeconds":15}` | Liveness probe to check if the container is alive. The command forks a Node CLI, which cannot finish within the 1 second Kubernetes defaults `timeoutSeconds` to while the container is under CPU pressure. Timed-out probe processes then accumulate and make the pressure worse. |
| scheduler.readinessProbe | object | `{"exec":{"command":["./node_modules/.bin/pm2","show","dist"]},"failureThreshold":5,"periodSeconds":30,"timeoutSeconds":15}` | Readiness probe to check if the container is ready |
| scheduler.nodeSelector | object | `{}` (defaults to global.nodeSelector) | [Node selector] |
| scheduler.tolerations | list | `[]` (defaults to global.tolerations) | [Tolerations] for use with node taints |
| scheduler.affinity | object | `{}` (defaults to the global.affinity preset) | Assign custom [affinity] rules to the deployment |
| changestreams.name | string | `"change-streams"` |  |
| changestreams.image.registry | string | `"513558712013.dkr.ecr.us-east-1.amazonaws.com"` | The container registry to pull the manager image from. |
| changestreams.image.repository | string | `"currents/on-prem/change-streams"` | The container image for Currents Change Streams Image |
| changestreams.image.tag | string | `""` | Override the image tag to deploy by setting this variable |
| changestreams.image.digest | string | `""` | Setting a digest will override any tag |
| changestreams.image.pullPolicy | string | `""` | defaults to global.image.pullPolicy |
| changestreams.deploymentStrategy | object | `{"type":"Recreate"}` | Deployment update strategy for Currents deployment. [Kubernetes documentation](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#strategy) |
| changestreams.env | list | `[]` | Env variables to pass to the container |
| changestreams.volumes | list | `[]` | Additional volumes on the output Deployment definition |
| changestreams.volumeMounts | list | `[]` | Additional volumeMounts on the output Deployment definition |
| changestreams.nodeSelector | object | `{}` (defaults to global.nodeSelector) | [Node selector] |
| changestreams.tolerations | list | `[]` (defaults to global.tolerations) | [Tolerations] for use with node taints |
| changestreams.affinity | object | `{}` (defaults to the global.affinity preset) | Assign custom [affinity] rules to the deployment |
| webhooks.name | string | `"webhooks"` |  |
| webhooks.image.registry | string | `"513558712013.dkr.ecr.us-east-1.amazonaws.com"` |  |
| webhooks.image.repository | string | `"currents/on-prem/webhooks"` |  |
| webhooks.image.tag | string | `""` | Override the image tag to deploy by setting this variable |
| webhooks.image.digest | string | `""` | Setting a digest will override any tag |
| webhooks.image.pullPolicy | string | `""` | defaults to global.image.pullPolicy |
| webhooks.deploymentStrategy | object | `{"type":"Recreate"}` | Deployment update strategy for Currents deployment. [Kubernetes documentation](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#strategy) |
| webhooks.env | list | `[]` | Env variables to pass to the container |
| webhooks.volumes | list | `[]` | Additional volumes on the output Deployment definition |
| webhooks.volumeMounts | list | `[]` | Additional volumeMounts on the output Deployment definition |
| webhooks.pm2HomeSizeLimit | string | `"256Mi"` | Size of the emptyDir backing PM2_HOME (`/home/node/.pm2`). It holds pm2's sockets and, for services started from an ecosystem file, its log files. Disk-backed on purpose: on a memory-backed volume those log files count against the pod's memory limit and the container is OOMKilled under load. |
| webhooks.startupProbe | object | `{"exec":{"command":["./node_modules/.bin/pm2","show","dist"]},"failureThreshold":30,"periodSeconds":10,"timeoutSeconds":15}` | Startup probe. While it is running the liveness and readiness probes are held off, so a slow start is not mistaken for an unhealthy container. |
| webhooks.livenessProbe | object | `{"exec":{"command":["./node_modules/.bin/pm2","show","dist"]},"failureThreshold":5,"periodSeconds":30,"timeoutSeconds":15}` | Liveness probe to check if the container is alive. The command forks a Node CLI, which cannot finish within the 1 second Kubernetes defaults `timeoutSeconds` to while the container is under CPU pressure. Timed-out probe processes then accumulate and make the pressure worse. |
| webhooks.readinessProbe | object | `{"exec":{"command":["./node_modules/.bin/pm2","show","dist"]},"failureThreshold":5,"periodSeconds":30,"timeoutSeconds":15}` | Readiness probe to check if the container is ready |
| webhooks.nodeSelector | object | `{}` (defaults to global.nodeSelector) | [Node selector] |
| webhooks.tolerations | list | `[]` (defaults to global.tolerations) | [Tolerations] for use with node taints |
| webhooks.affinity | object | `{}` (defaults to the global.affinity preset) | Assign custom [affinity] rules to the deployment |
| aiQueueWorker.enabled | bool | `false` | Run the AI queue worker, which runs the AI tasks (explanations, chat) from the `ai-bmq` queue. Off by default: it needs an LLM endpoint in `env`. Turn it on before an organization admin grants AI consent in settings; without it, those tasks stay queued. Turning it on also sets `AI_QUEUE_WORKER_ENABLED` on the scheduler, which builds the AI collections' MongoDB indexes. |
| aiQueueWorker.name | string | `"ai-queue-worker"` |  |
| aiQueueWorker.replicas | int | `1` |  |
| aiQueueWorker.image.registry | string | `"513558712013.dkr.ecr.us-east-1.amazonaws.com"` |  |
| aiQueueWorker.image.repository | string | `"currents/on-prem/ai-queue-worker"` |  |
| aiQueueWorker.image.tag | string | `""` | Override the image tag to deploy by setting this variable |
| aiQueueWorker.image.digest | string | `""` | Setting a digest will override any tag |
| aiQueueWorker.image.pullPolicy | string | `""` | defaults to global.image.pullPolicy |
| aiQueueWorker.deploymentStrategy | object | `{"type":"Recreate"}` | Deployment update strategy for Currents deployment. [Kubernetes documentation](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#strategy) |
| aiQueueWorker.env | list | `[]` | Env variables to pass to the container. The LLM settings go here or in `global.env`: `LLM_PROVIDER_URL`, `LLM_API_KEY`, and optionally `LLM_MODEL`, `AI_QUEUE_CONCURRENCY` (default 5). |
| aiQueueWorker.volumes | list | `[]` | Additional volumes on the output Deployment definition |
| aiQueueWorker.volumeMounts | list | `[]` | Additional volumeMounts on the output Deployment definition |
| aiQueueWorker.pm2HomeSizeLimit | string | `"256Mi"` | Size of the emptyDir backing PM2_HOME (`/home/node/.pm2`). It holds pm2's sockets and, for services started from an ecosystem file, its log files. Disk-backed on purpose: on a memory-backed volume those log files count against the pod's memory limit and the container is OOMKilled under load. |
| aiQueueWorker.startupProbe | object | `{"exec":{"command":["./node_modules/.bin/pm2","show","dist"]},"failureThreshold":30,"periodSeconds":10,"timeoutSeconds":15}` | Startup probe. While it is running the liveness and readiness probes are held off, so a slow start is not mistaken for an unhealthy container. |
| aiQueueWorker.livenessProbe | object | `{"exec":{"command":["./node_modules/.bin/pm2","show","dist"]},"failureThreshold":5,"periodSeconds":30,"timeoutSeconds":15}` | Liveness probe to check if the container is alive. The command forks a Node CLI, which cannot finish within the 1 second Kubernetes defaults `timeoutSeconds` to while the container is under CPU pressure. Timed-out probe processes then accumulate and make the pressure worse. |
| aiQueueWorker.readinessProbe | object | `{"exec":{"command":["./node_modules/.bin/pm2","show","dist"]},"failureThreshold":5,"periodSeconds":30,"timeoutSeconds":15}` | Readiness probe to check if the container is ready |
| aiQueueWorker.nodeSelector | object | `{}` (defaults to global.nodeSelector) | [Node selector] |
| aiQueueWorker.tolerations | list | `[]` (defaults to global.tolerations) | [Tolerations] for use with node taints |
| aiQueueWorker.affinity | object | `{}` (defaults to the global.affinity preset) | Assign custom [affinity] rules to the deployment |
| toolbox.enabled | bool | `false` | Create the toolbox pod and its scratch PVC. Leave disabled for normal installs — with this off, nothing in this section renders. |
| toolbox.name | string | `"toolbox"` |  |
| toolbox.persistence | object | See [values.yaml] for default values | Scratch space for artifacts and the import state file. Size it at ~1.5x the export's total bytes (manifest totals.exportedBytes + clickhouseTotals.exportedBytes). |
| toolbox.env | list | `[]` | Additional environment variables for toolbox containers. |
| toolbox.clickhouseRequestTimeoutMs | int | `3600000` | ClickHouse client per-request socket timeout (ms) for the import. |
| toolbox.clickhouseInsertBlockRows | int | `65536` | Rows per block the import inserts into ClickHouse. Each block is aggregated by `test_metric_v2`'s two materialized views, so this sets the insert's peak memory on the ClickHouse server: measured against the real schema, 1M rows (the ClickHouse default) peaks at ~3.1 GiB and 65536 at ~1.3 GiB. Lower it if ClickHouse has less than 8 GiB or an insert fails with MEMORY_LIMIT_EXCEEDED. |
| toolbox.resources | object | `{}` | Resource limits for the toolbox containers. A large import is IO-bound; give it enough memory to stream comfortably. |
| toolbox.nodeSelector | object | `{}` (defaults to global.nodeSelector) | [Node selector] for the toolbox pod |
| toolbox.tolerations | list | `[]` (defaults to global.tolerations) | [Tolerations] for use with node taints |
| toolbox.affinity | object | `{}` (defaults to the global.affinity preset) | Assign custom [affinity] rules to the pod |
| indexes.name | string | `"index-check"` |  |
| indexes.preUpgrade.mode | string | `"gate"` | What to do before any pod rolls.  `gate` reads the plan and refuses the upgrade when the estimated build is over `thresholdSeconds`, leaving the running release untouched. Nothing is written, and it finishes in seconds.  `build` builds the indexes first and waits. `helm upgrade` is held open for the whole build, so raise `--timeout` past the estimate or Helm gives up partway and marks the release failed.  `off` renders no hook. Use it to proceed once you have read the estimate and accepted the downtime. |
| indexes.preUpgrade.thresholdSeconds | int | `600` | Estimated build time, in seconds, that `gate` refuses to upgrade over. At the built-in rate that is about 18 GB of collection to scan; on a deployment that has recorded its own builds and measured a faster disk, considerably more. Until the first build is recorded the estimate is deliberately pessimistic, so a first upgrade can stop on a build that turns out to be quick — the Job's log says when that is the case. |
| indexes.preUpgrade.timeoutSeconds | int | `300` | How long `gate` may take before the upgrade fails anyway. Reading the plan is a handful of `listIndexes` and `$collStats` calls, so overrunning this means MongoDB is not answering. Without it a hook holds `helm upgrade` open indefinitely. Not applied to `build`. |
| indexes.env | list | `[]` | Additional environment variables for the pre-upgrade Job. |
| indexes.resources | object | `{}` | Resource limits for the pre-upgrade Job. It reads index metadata and collection stats, so it needs very little. |
| indexes.nodeSelector | object | `{}` (defaults to global.nodeSelector) | [Node selector] for the pre-upgrade Job |
| indexes.tolerations | list | `[]` (defaults to global.tolerations) | [Tolerations] for use with node taints |
| indexes.affinity | object | `{}` (defaults to the global.affinity preset) | Assign custom [affinity] rules to the pod |
| migrations.name | string | `"migrations"` |  |
| migrations.preUpgrade.enabled | bool | `true` | Run the pre-upgrade migration Job. With `false`, the scheduler runs these migrations at startup, and the new pods refuse what depends on them until it has. |
| migrations.env | list | `[]` | Additional environment variables for the pre-upgrade migration Job. |
| migrations.resources | object | `{}` | Resource limits for the pre-upgrade migration Job. |
| migrations.nodeSelector | object | `{}` (defaults to global.nodeSelector) | [Node selector] for the pre-upgrade migration Job |
| migrations.tolerations | list | `[]` (defaults to global.tolerations) | [Tolerations] for use with node taints |
| migrations.affinity | object | `{}` (defaults to the global.affinity preset) | Assign custom [affinity] rules to the pod |
| serviceAccount.create | bool | `true` | Specifies whether a service account should be created |
| serviceAccount.name | string | If not set and create is true, a name is generated using the fullname template | The name of the service account to use. |
| serviceAccount.annotations | object | `{}` | Optional additional annotations to add to the Service Account. Templates are allowed for both keys and values. |
| serviceAccount.automount | bool | `true` | Automatically mount a ServiceAccount's API credentials? |
| redis.image.repository | string | `"redis/redis-stack-server"` |  |
| redis.image.tag | string | `"7.2.0-v15"` |  |
| redis.commonConfiguration | string | `"loadmodule /opt/redis-stack/lib/rejson.so\nstop-writes-on-bgsave-error no"` | Redis server configuration. Setting this replaces the whole value, so keep these lines when adding your own. Redis snapshots to disk on its default `save` schedule: it holds in-progress runs and queued jobs that nothing recreates after a restart. With the Redis default of `stop-writes-on-bgsave-error yes`, one failed snapshot (a full disk, or the snapshot's fork killed for memory) makes Redis reject every write and ingestion stops until a snapshot succeeds. Keep writes on and watch `rdb_last_bgsave_status` in `INFO persistence` instead. |
| redis.architecture | string | `"standalone"` |  |
| redis.auth.enabled | bool | `false` |  |
| redis.master.resourcesPreset | string | `"none"` |  |
| redis.master.resources | object | `{"requests":{"cpu":"500m","memory":"1Gi"}}` | Requests without limits, deliberately. With neither, the Redis pod is BestEffort and is the first thing the kubelet evicts under node memory pressure, which drops every service's queue connection at once. No limit is set so a queue backlog cannot turn into an OOMKill instead. Size this to your queue depth, plus headroom for snapshots: the forked process that writes one can grow to the size of the dataset under heavy writes. |
| redis.replica.resourcesPreset | string | `"none"` |  |
| redis.sentinel.resourcesPreset | string | `"none"` |  |
| redis.metrics.resourcesPreset | string | `"none"` |  |
| redis.volumePermissions.resourcesPreset | string | `"none"` |  |
| redis.sysctl.resourcesPreset | string | `"none"` |  |
| maintenance.clickhouseRestoreMode | bool | `false` | Suppress change-stream-driven ClickHouse sync while an organization's ClickHouse data is restored from an external export (see scripts/org-import in the currents repo). Enable it together with `toolbox.enabled` for a Mongo + ClickHouse restore, then turn both off again.  Without it, restoring documents into Mongo makes change-streams re-derive ClickHouse rows on top of the ones the import writes directly, permanently double-counting the hourly materialized views.  Leave this OFF for a Mongo-only restore: there, change-streams re-deriving the restored documents is exactly how ClickHouse gets populated.  NOTE: while this is on, NO org gets new ClickHouse metrics — the install keeps recording to Mongo while dashboards quietly stop updating. It is not a setting to leave enabled. |

[values.yaml]: https://github.com/currents-dev/helm-charts/blob/main/charts/currents/values.yaml
