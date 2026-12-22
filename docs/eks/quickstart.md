# Quickstart: Installing Currents on EKS

The QuickStart for installing the Currents Helm Chart on EKS runs through the commands to get the Currents App setup. This includes installing dependencies like MongoDB, ClickHouse, and RustFS into your Kubernetes namespace.

## Accessing Currents Docker Images

Your EKS Nodes must have been given IAM permissions to pull images from Current's Private ECR repositories. [See how](./iam.md).

## Prerequisites

- Have an supported EKS cluster running
  * SSD based StorageClass
  * An ALB IngressClass setup
- The ability to register two new subdomains for Currents
  * The `app` is the endpoint for serving the web frontend and REST API endpoints.
  * The `director` is the endpoint the test reporters communicate with.
- TLS certificates for the Currents subdomains (can be a wildcard)
- Have access to the cluster via your local kubectl
- Have Helm installed locally
- *recommended*: An Object Storage bucket for Currents like S3 or Cloudflare

## Setup Namespace

Create a namespace: `currents` to contain the resources related to the Currents install.

```sh
kubectl create namespace currents
kubectl ns currents
```

## 3rd Party Dependencies

Currents depends on several third-party services that are not bundled with the Helm chart. You are responsible for allocating resources, installing, and maintaining these services. The in-cluster setups in the dependencies guide are for evaluation. The Redis this quickstart installs with the chart suits installs recording up to about 100 runs a day; see [Redis](./dependencies.md#redis) for larger ones.

See [Currents Service Dependencies](./dependencies.md).



## Install the Currents Helm chart

Configure and install the Currents Helm Chart once all the services are ready.

1. Create required secrets for authentication and internal API
   ```sh
   # Better Auth secret (64 characters recommended)
   kubectl create secret generic currents-better-auth --from-literal=secret=$(head -c 512 /dev/urandom | LC_ALL=C tr -cd 'a-zA-Z0-9' | head -c 64)

   # Internal API secret (for service-to-service auth)
   kubectl create secret generic currents-api-internal-token --from-literal=token=$(head -c 512 /dev/urandom | LC_ALL=C tr -cd 'a-zA-Z0-9' | head -c 64)

   # Root user password (used for initial admin account)
   # IMPORTANT: Save this password - you'll need it to log in the first time
   kubectl create secret generic currents-root-user --from-literal=password=$(head -c 512 /dev/urandom | LC_ALL=C tr -cd 'a-zA-Z0-9' | head -c 32)

   # To retrieve the generated password later:
   # kubectl get secret currents-root-user -o jsonpath='{.data.password}' | base64 -d

   # Credential encryption key: encrypts the integration credentials stored in MongoDB
   # IMPORTANT: Back it up apart from the database - see Credential Encryption Key below
   kubectl create secret generic currents-credentials-key --from-literal=keys="k1:$(openssl rand -base64 32)"
   ```

2. Create a config file for the Currents Helm Charts values

   Be sure to customize the following:
   - `global.ingressClassName`
   - `currents.domains`
   - `currents.email.from`
   - `currents.email.host`
   - `currents.objectStorage.endpoint`
   - `currents.objectStorage.bucket`
   - `currents.appContentStorage.bucket` (see [App content bucket](./dependencies.md#app-content-bucket))
   - `director.ingress.annotations`
   - `director.ingress.hosts`
   - `server.ingress.annotations`
   - `server.ingress.hosts`

   Also see the full [Configuration Reference](../configuration.md)

   Here is the sample config file

   `currents-helm-config.yaml`
   ```yaml
   global:
     imagePullPolicy: IfNotPresent
     # Place the ingressClass name for your alb IngressClass here
     ingressClassName: alb-currents

   currents:
     domains:
       https: true
       # This is the domain you want to access the app via the webbrowser
       appHost: currents.eks.currents-sandbox.work
       # This is the domain used to reach the director, called from the test reporters
       recordApiHost: currents-record.eks.currents-sandbox.work
     email:
       smtp:
         # The domain in the from address needs to be one your SMTP server is authorized to send from
         from: "Currents Report <report@eks.example.com>"
         # Enter your SMTP host
         host: smtp.mailgun.org
         secretName: currents-email-smtp
     objectStorage:
       # Enter your storage provider endpoint
       endpoint: https://s3.us-east-1.amazonaws.com
       # Enter your bucket name
       bucket: currents-my-org-name
       # Enter your region
       region: us-east-1

       # AUTHENTICATION CONFIGURATION:
       # Option 1: For IAM role-based authentication (recommended for AWS)
       # If using IAM roles for S3 access, REMOVE the secretName line completely

       # Option 2: For secret key-based authentication
       # If using secret keys, you MUST create this secret before installation
       secretName: currents-storage-user

       # NOTE: Choose either IAM (remove secretName) OR secret-based authentication.
       # Do NOT leave secretName in your configuration if you haven't created the secret.

       # Option 3: For RustFS deployed in the same K8s namespace
       # Use the following settings instead if you setup RustFS
       # secretName: currents-rustfs-user
       # secretIdKey: RUSTFS_ACCESS_KEY
       # secretAccessKey: RUSTFS_SECRET_KEY
       # Set the endpoint to your RustFS route
       # endpoint: https://storage.eks.example.com
       # internalEndpoint: http://rustfs-svc:9000
       # bucket: currents
       # pathStyle: true
     # Context shares, organization logos and session files. Endpoint and
     # credentials default to the objectStorage ones above.
     appContentStorage:
       bucket: currents-app-content-my-org-name

     gitlab:
       state:
         secretName: currents-gitlab-key
         secretKey: gitlab-key.pem
     betterAuth:
       secretName: currents-better-auth
     rootUser:
       password:
         secretName: currents-root-user
     apiInternalToken:
       secretName: currents-api-internal-token
     credentialsEncryption:
       secretName: currents-credentials-key
     mongoConnection:
       secretName: mongodb-currents-currents-user
       key: connectionString.standardSrv
     clickhouse:
       user:
         secretName: clickhouse-currents-pass
         secretPasswordKey: password
       tls:
         enabled: false
       host: clickhouse-clickhouse

   director:
     ingress:
       enabled: true
       annotations:
         # Set to 'internet-facing' to expose to the public
         alb.ingress.kubernetes.io/scheme: internal
         alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS": 443}]'
         alb.ingress.kubernetes.io/group.name: currents
         # Set the ARN a resource managed by aws certificate manager, that matches the DNS host
         alb.ingress.kubernetes.io/certificate-arn: "arn:aws:acm:"
         alb.ingress.kubernetes.io/target-type: ip
       hosts:
         # Set the Director DNS name, often called the RECORD API
         - host: "{{ .Values.currents.domains.recordApiHost }}"
           paths:
             - path: /
               pathType: Prefix
   server:
     ingress:
       enabled: true
       annotations:
         # Set to 'internet-facing' to expose to the public
         alb.ingress.kubernetes.io/scheme: internal
         alb.ingress.kubernetes.io/listen-ports: '[{"HTTPS": 443}]'
         alb.ingress.kubernetes.io/group.name: currents
         # Set the ARN a resource managed by aws certificate manager, that matches the DNS host
         alb.ingress.kubernetes.io/certificate-arn: "arn:aws:acm:"
         alb.ingress.kubernetes.io/target-type: ip
       hosts:
         # Set the server DNS name, often called APP
         - host: "{{ .Values.currents.domains.appHost }}"
           paths:
             - path: /
               pathType: Prefix

   redis:
     enabled: true
   ```

   See the full available configuration values here: https://github.com/currents-dev/helm-charts/blob/main/charts/currents/values.yaml

3. Install the chart
   ```sh
   helm upgrade --install currents currents --repo https://currents-dev.github.io/helm-charts/ -f currents-helm-config.yaml 
   ```

## Configure Service Account Access

If you are using S3 Object Storage and plan to use IAM roles to grant the Pods access rather than a secret, now is the time to follow [Setting up IAM Roles for Accessing Object Storage](./iam.md#iam-resources-for-accessing-currents-docker-images)

## Configure DNS

The Helm install step will have created a new load balancer which you can find in your ec2/LoadBalancers from the AWS console. 

Configure your DNS to point the domains we used for Currents at the newly created balancer.


## Use Currents

After following all the above steps, you should now be able to access the Currents Dashboard on the DNS you attached to the `server`.

And you can have Currents Test reporters access the `director` DNS by setting the `CURRENTS_API_URL` when you call them.

For example:
```sh
CURRENTS_API_URL=https://currents-record.eks.example.com npx pwc --key <your-key> --project-id <your projectid>
```

## Upgrade Existing Installations

When you need to move to a newer Currents release, follow the dedicated [EKS Upgrade Guide](./upgrading.md). Read the guide for each chart version you pass first: see [Upgrade Guides by Version](./upgrading.md#upgrade-guides-by-version).

## Credential Encryption Key

`currents.credentialsEncryption.secretName` names the Secret that holds `CREDENTIALS_ENCRYPTION_KEYS`, which encrypts the integration credentials Currents stores in MongoDB: Slack and Teams webhook URLs, webhook headers, and GitHub, Bitbucket, GitLab and Jira tokens. The chart passes it to every deployment and to the pre-upgrade Jobs. With it set, credentials are stored encrypted as `enc:v1:<keyId>:...` when they are saved; credentials saved before you set it keep working, and the scheduler encrypts them a day after it first starts with the key. Without it, credentials are stored as plain text, and a later chart release does not start.

The value is a comma-separated list of `<keyId>:<base64 32-byte key>`. The first key encrypts, and every key in the list decrypts. To move to a new key, put it first, under an id the list doesn't use yet, and keep the old ones after it. Then restart the pods, which read the Secret only when they start. This adds `k2` to the front of the current list:

```sh
kubectl create secret generic currents-credentials-key --dry-run=client -o yaml \
  --from-literal=keys="k2:$(openssl rand -base64 32),$(kubectl get secret currents-credentials-key -o jsonpath='{.data.keys}' | base64 -d)" \
  | kubectl apply -f -
kubectl rollout restart deployment -l app.kubernetes.io/instance=currents
```

- **Back the key up apart from the database**, for example in your secret manager. A database backup restored without its key has unreadable credentials, and every integration has to be reconnected. Keep every key that was in the list when a backup was taken, for as long as you keep that backup.
- **Never remove a key from the list while values encrypted with it are stored.** Notifications that need such a value fail at once, without a retry, until the key is back in the list. Without the key, the integration has to be reconnected.
- A malformed value fails every credential save and every notification that reads an encrypted credential, and the pods still start.

## AI Explanations and Chat

The `ai-queue-worker` deployment runs the AI tasks (test explanations, chat) from the `ai-bmq` Redis queue. It is off by default, because it needs an LLM endpoint you provide. `webhooks` does not run AI tasks.

AI stays off for an organization until an admin grants AI consent in its settings. Turn the worker on first: AI tasks requested without it wait in the queue and never finish.

To turn it on, set `aiQueueWorker.enabled: true` and the LLM endpoint in `aiQueueWorker.env`. The chart then also has the scheduler build the MongoDB indexes for the AI collections, including the ones that expire old AI sessions. The worker uses the image `currents/on-prem/ai-queue-worker`, so your nodes need pull access to that repository too (see [IAM Resources](./iam.md)).

```yaml
aiQueueWorker:
  enabled: true
  env:
    - name: LLM_PROVIDER_URL
      value: https://llm.example.com/v1
    - name: LLM_API_KEY
      valueFrom:
        secretKeyRef:
          name: currents-llm
          key: api-key
```

Optional settings go in the same list: `LLM_MODEL`, `LLM_EXPLANATION_MODEL`, `LLM_REASONING_EFFORT`, `LLM_EXPLANATION_REASONING_EFFORT`, `EXPLANATION_TRACE_TOOLS`, `AI_QUEUE_CONCURRENCY` (default `5`) and `LOG_LEVEL`. To give the LLM settings to every service instead, put them in `global.env`.

If you set `AI_QUEUE_WORKER_ENABLED=true` on `webhooks` to run AI tasks, AI stops at this upgrade until you turn the worker on as above. Remove the variable from `webhooks` and move the `LLM_*` settings to `aiQueueWorker.env`. On `webhooks` that variable now only starts the Slack AI answer worker; set `SLACK_AI_CALLBACK_WORKER_ENABLED=true` there instead.

## Remote MCP and OAuth

Remote MCP is served at `https://<appHost>/mcp`. MCP clients authenticate with a Currents API key or personal access token, or sign in with a Currents account through the OAuth provider. Both are on by default; turn them off with `currents.mcp.enabled: false` and `currents.oauth.enabled: false`.

OAuth needs `currents.domains.https: true`. With `https: false`, the chart leaves OAuth off unless `appHost` is `localhost` or a `*.localhost` name, which is enough for an evaluation but not for a real setup. See [Remote MCP and OAuth](../configuration.md#remote-mcp-and-oauth) for the values.

The API checks each OAuth access token against its own signing keys, fetched from `https://<appHost>/api/auth/jwks`. If the server pod cannot reach or trust that URL (split DNS, an internal CA), every token is rejected at `/mcp`; point the API at itself instead:

```yaml
server:
  env:
    - name: OAUTH_JWKS_URL
      value: http://localhost:4000/api/auth/jwks
```

## Trace Links

The API answers trace links at `https://<appHost>/t`, with no values to set. A trace link gives an agent read access to one failed test's Playwright trace: its summary, frames, page snapshots, network requests and an animation of the failure. Agents get the links in context shares and from MCP, and reach them at the same address as the dashboard.

To serve trace links on a host of their own, set `currents.domains.traceLinkHost`. Links then point at `https://<traceLinkHost>/t`, and the server ingress routes `/t` on that host to the server. Point the host's DNS at the ingress, and add it to `server.ingress.tls` when TLS ends at the ingress:

```yaml
currents:
  domains:
    traceLinkHost: traces.example.com
server:
  ingress:
    tls:
      - secretName: currents-tls
        hosts:
          - "{{ .Values.currents.domains.appHost }}"
          - traces.example.com
```

Trace work runs on worker threads in the server pod, one job per thread, so it doesn't slow the rest of the API. The threads follow the pod's CPU limit, or the node's CPUs if it has none:

| CPU limit | Threads |
|-----------|---------|
| 1 | One, for reads and renders |
| 2–3 | One for reads, one for renders |
| 4 or more | Two for reads, one for renders |

In testing, a server pod with 2 CPUs and 2 GiB answered about 2 agent investigations per second, with animations under 1.5 s at the 95th percentile and the rest of the API still answering in 2–3 ms. A busy hour of 10 failing runs uses about a sixth of that. The test ran on Apple Silicon; x86 cloud vCPUs render more slowly, so take it as an upper bound.

- Memory peaked at 0.8–1.0 GiB under load, plus up to 128 MiB of cached trace answers per pod. The cache size is fixed.
- For more animations, add server replicas: each pod has one render thread. For many quick reads, give the pod 4 CPUs.
- Past capacity, trace requests answer `503` with `Retry-After: 5`, and agents retry.

```yaml
server:
  resources:
    requests:
      cpu: "2"
      memory: 2Gi
    limits:
      cpu: "2"
      memory: 2Gi
```

To get a trace link and read it with an agent, see [Read a Trace with an Agent](./read-a-trace.md).

## CI OIDC Token Exchange (Optional)

A CI job can get a record key from the OIDC token its CI provider gives it, so no record key is stored as a CI secret. The job runs `currents ci auth` (`@currents/cmd` 3.4.0 or later) with `CURRENTS_API_URL` set to the director, and passes the key it prints to the reporter as `CURRENTS_RECORD_KEY`; the reporters do not exchange a token themselves. The job names its trust policy with `--oidc-policy-id` (or `CURRENTS_OIDC_POLICY_ID`), and `currents ci auth` refuses to exchange without it. An organization admin adds a policy for each repository or owner in the dashboard, and a job with no matching policy is refused. The key works for the whole organization and lasts 6 hours unless the policy sets another lifetime, from 15 minutes to 24 hours. `currents ci auth revoke` revokes it before then; the job steps the dashboard shows in a policy's details run it when the job ends.

The exchange is off. Turn it on once the requirements below are met. It needs the images of a release that includes the exchange. While it is off, `POST /oidc/token` and `POST /oidc/revoke` answer 404, and keys already issued work until they expire; removing the trust policy that issued them deletes them.

```yaml
currents:
  oidcTokenExchange:
    enabled: true
    audience: currents:record-key:<company>  # required, see Audience
    # trustForwardedFor: true                # see Client addresses
    # extraIssuers:                          # see Self-managed GitLab and GitHub Enterprise Server
    #   - gitlab=https://gitlab.acme.internal
```

- **Network.** The director checks a token with the CI provider's public signing keys, which it fetches over https through the provider's OpenID Connect discovery document. The director pods need outbound access to the providers you use: GitHub Actions (`token.actions.githubusercontent.com`), GitLab.com (`gitlab.com`), CircleCI (`oidc.circleci.com`), Buildkite (`agent.buildkite.com`), Bitbucket Pipelines (`api.bitbucket.org`), Google Cloud (`www.googleapis.com`) and Amazon EKS (the cluster's issuer, `oidc.eks.<region>.amazonaws.com`). An EKS policy trusts one service account of one cluster and issues record keys only. It does not work on an install without internet access, unless the only issuers are self-managed ones you list in `extraIssuers`. For each listed instance the director pods need outbound https access to its host, which can be private or internal; only the listed hosts are fetched. Behind an egress proxy, give the director `HTTPS_PROXY`, `NODE_USE_ENV_PROXY=1` and `NO_PROXY` for the hosts it reaches directly, with `director.env`: Node.js ignores `HTTPS_PROXY` without `NODE_USE_ENV_PROXY=1`, and the exchange then answers 503 `OIDC_KEYS_UNAVAILABLE`.
- **Self-managed GitLab and GitHub Enterprise Server.** List the issuers in `extraIssuers`, one `provider=issuer` entry each, at most 20: `gitlab=` followed by the URL of the GitLab instance, and `github=` followed by `https://<host>/_services/token` for GitHub Enterprise Server. The issuer is compared with the `iss` claim of the token as an exact string, so write it `https`, with the host in lowercase, no default port, and no user, password, trailing slash, query or fragment. An issuer of a cloud provider, an issuer listed twice, an unknown provider and more than 20 entries are refused. The chart renders `OIDC_EXTRA_ISSUERS` on the director and the server whenever the list is not empty, even when `enabled` is false, and both refuse to start with an entry they cannot use: check `kubectl logs` of both after you change it. A trust policy stores the issuer it was made for and matches only tokens of that issuer, because a self-hosted instance chooses its own owner and project IDs, which can equal IDs on GitLab.com or github.com. The dashboard form for adding a policy has a Server selector that lists them. This part needs the images of a release that includes self-hosted issuers.
- **Internal certificate authority.** When a listed instance uses a certificate from your own authority, give the director that authority with `NODE_EXTRA_CA_CERTS`, the path of a PEM file in the container. Only the director fetches signing keys. Keep the authority's certificate in a ConfigMap or a Secret, mount it into the director, and point the variable at it:

  ```yaml
  director:
    env:
      - name: NODE_EXTRA_CA_CERTS
        value: /etc/currents/ca/ca.pem
    volumes:
      - name: internal-ca
        configMap:
          name: internal-ca   # holds the key ca.pem
    volumeMounts:
      - name: internal-ca
        mountPath: /etc/currents/ca
        readOnly: true
  ```

  Node.js adds the file to its built-in authorities; it does not replace them. Without the file, the exchange answers 503 `OIDC_KEYS_UNAVAILABLE`, `currents ci auth` retries for about 50 seconds and then says "Could not fetch the signing keys of the CI provider to verify the OIDC token", and the director logs `unable to verify the first certificate` for the issuer.
- **Audience.** `audience` is required and has no default: templating fails while it is empty. Pick a name for your install of the form `currents:record-key:<company>`, and `currents:api:<company>` for `currents.oidcApiTokens.audience`; they are not URLs, so a change of DNS does not affect them. `currents ci auth exchange` tells a record key from an API token by the audience of the token, and with a name of another form it stops with "The audience of the OIDC token is not currents:api or currents:record-key". Templating fails on `currents:record-key` or `currents:api` alone: those are the names Currents cloud uses, so a token made for the cloud would be accepted. The job steps the dashboard shows in a policy's details use those names, so put yours in their place:
  - Where `currents ci auth` requests the token itself, with `--oidc-provider` (GitHub Actions, CircleCI, Buildkite, Google Cloud), set `CURRENTS_OIDC_AUDIENCE` for a record key, or `CURRENTS_OIDC_API_AUDIENCE` for an API token, to your name, or pass `--audience`. For example, on GitHub Actions, in the step that runs the tests: `CURRENTS_RECORD_KEY=$(npx @currents/cmd ci auth get-record-key --oidc-provider github-actions --audience currents:record-key:<company> --oidc-policy-id <policy-id>)`, then `export CURRENTS_RECORD_KEY`.
  - Where the job gets the token from its provider and `currents ci auth exchange` reads it, set your name as the audience the job asks for: `aud` of a GitLab CI `id_tokens` entry named `CURRENTS_OIDC_TOKEN`, `oidc.audiences` on Bitbucket Pipelines, and the `audience` of the projected service account token on EKS. For example, on GitLab: `CURRENTS_RECORD_KEY=$(npx @currents/cmd ci auth exchange --oidc-policy-id <policy-id>)`, then `export CURRENTS_RECORD_KEY`.
- **Client addresses.** The director counts at most 120 requests a minute from one address before it checks a token. By default it counts the address of the connection, which behind an ingress or load balancer is that proxy's, so every caller shares the 120. Set `trustForwardedFor: true` only when the proxy in front of the director appends the client's address to `X-Forwarded-For` and passes on none that the caller wrote: otherwise a caller writes the header and gets a new count for each request, so the limit does nothing. Check what your ingress controller and load balancer write before setting it.
- **Indexes.** The scheduler creates the indexes of `recordKeys`, `oidcApiTokens` and `oidcTrustPolicies` that the exchange needs when it starts, with the other indexes the release declares, so there is nothing to build by hand, and the [pre-upgrade index check](./upgrade-1.1.md#pre-upgrade-index-check) covers them like the rest. Record keys and API tokens from the exchange expire after the lifetime of their policy, and the TTL indexes on `expiresAt` remove their documents later.
- **Limits.** The director also counts at most 600 keys a minute for one organization. When Redis is down it refuses the requests.

See [CI OIDC Token Exchange](../configuration.md#ci-oidc-token-exchange) for the values.

## CI OIDC API Tokens (Optional)

A CI job can also get an API token from the OIDC token its CI provider gives it, so no API key is stored as a CI secret. The trust policy sets how long the token is valid: 15 minutes by default, 5 minutes to 6 hours. An organization admin adds an API token trust policy in the dashboard for one repository or project (for Google Cloud, one service account); it cannot trust a whole owner. A job without a matching policy is refused. This is separate from the record key exchange above: either can be on without the other. The job gets the token with `currents ci auth` as for a record key, naming the API policy by its ID, and passes it as `CURRENTS_API_KEY`.

| Value | Env var | Service | What it does |
|-------|---------|---------|--------------|
| `currents.oidcApiTokens.enabled` | `OIDC_API_TOKEN_EXCHANGE_ENABLED` | `director` | Turns on `POST /oidc/api/token`. Off, it answers 404. Revoking a token works either way. |
| `currents.oidcApiTokens.audience` | `OIDC_API_TOKEN_AUDIENCE` | `director` | The audience a CI token must have. Required when `enabled` is true; no default. |
| `currents.oidcApiTokens.policiesEnabled` | `OIDC_API_POLICIES_ENABLED` | `server` | Lets admins add API token trust policies in the dashboard. Off, the server refuses to add them; existing ones can still be listed and removed. |

```yaml
currents:
  oidcApiTokens:
    enabled: true
    audience: currents:api:<company>  # required, differs from oidcTokenExchange.audience
    policiesEnabled: true
```

All three are off by default and render nothing while off. The images have to include the API token exchange.

- **Audience.** Pick a name for your install of the form `currents:api:<company>`; it is not a URL. With the exchange on and no audience, the director answers 503 `OIDC_NOT_CONFIGURED`; the chart refuses to render that. It must differ from `currents.oidcTokenExchange.audience`: templating fails when both exchanges are on with the same name, and the director does not start with equal names, because a CI token requested for recording could then be exchanged for an API token. The CI job asks for a token with this audience, as described under [Audience](#ci-oidc-token-exchange-optional) above, with `CURRENTS_OIDC_API_AUDIENCE` where `currents ci auth` requests the token.
- **Routing.** `currents ci auth` calls `/oidc/api/token` and `currents ci auth revoke` calls `/oidc/api/revoke`, on the director host with the `/oidc` prefix kept. The default director ingress does this; a custom proxy must pass the path on unchanged.
- **Shared settings.** The API token exchange uses `currents.oidcTokenExchange.extraIssuers` for self-managed GitLab and GitHub Enterprise Server, and `currents.oidcTokenExchange.trustForwardedFor` for counting requests per address. Both apply with `currents.oidcTokenExchange.enabled` off. The network requirements of [CI OIDC Token Exchange](#ci-oidc-token-exchange-optional) apply to the director here too.
- **Policies.** Set `policiesEnabled` together with `enabled`. A policy does nothing while the exchange is off.
- **REST API URL.** A job that runs REST commands, such as `currents api` and `currents run get`, also needs `CURRENTS_REST_API_URL` set to the address of your API, without `/v1`: when `CURRENTS_API_URL` names your director, the CLI refuses REST commands without it.

See [CI OIDC API Tokens](../configuration.md#ci-oidc-api-tokens) for the values.

## Test Steps in ClickHouse (Optional)

Currents can keep the steps of each test attempt in ClickHouse instead of object storage. It is off by default: until you set a time below, steps stay in object storage.

| Value | Env var | Service | What it does |
|-------|---------|---------|--------------|
| `currents.testSteps.dualWriteFrom` | `STEPS_CLICKHOUSE_DUAL_WRITE_FROM` | `director`, `writer` | Tests that start at or after this time write their steps to ClickHouse and to object storage. Dashboard and AI read them from object storage once Redis no longer has them. |
| `currents.testSteps.onlyFrom` | `STEPS_CLICKHOUSE_ONLY_FROM` | `director`, `writer` | Tests that start at or after this time write steps to ClickHouse only, and read them from there. It wins over `dualWriteFrom` when both match. |
| `currents.testSteps.retentionDays` | `STEPS_RETENTION_DAYS` | `writer` | Days steps stay in ClickHouse: 7, 14, 21, 30, 60, 90, 180 or 365. Other values round up. Default `21`. Applies to steps inserted after the writer restarts. See [Changing the retention](#changing-the-retention). |

Both times are ISO 8601 with a timezone, such as `2026-12-01T00:00:00Z`. The chart gives the two times to the `director` and the `writer` from the same values, so they cannot differ. Pods read them at startup, so set a time that has not come yet, and wait for the rollout to finish before it does. A pod still on the old value chooses the storage differently for tests that start after the new time. Tests that started before the time you set keep their steps in object storage. Steps in ClickHouse are deleted after the retention period.

The chart has no separate test-record ingestion service: the `director` does that work.

To turn it on:

1. Upgrade to images that include this feature. The scheduler creates the `test_attempt_steps` table in ClickHouse when it starts, and the table stays empty until you set a time.
2. Check that `writer`, `server` and `ai-queue-worker` reach ClickHouse. The chart gives every pod `CLICKHOUSE_URL` and the credentials from `currents.clickhouse`, so this holds unless you override them in `global.env` or a service's `env`. The `server` and `ai-queue-worker` read steps from ClickHouse, and the `writer` inserts them:

   ```sh
   kubectl exec deploy/<fullname>-writer -- env | grep CLICKHOUSE_
   kubectl exec deploy/<fullname>-server -- env | grep CLICKHOUSE_
   kubectl exec deploy/<fullname>-ai-queue-worker -- env | grep CLICKHOUSE_
   ```

   `<fullname>` is the release name if it contains `currents`, and `<release>-currents` otherwise.

3. Set `dualWriteFrom` to a future time, and `retentionDays` if 21 days is not right, then upgrade the release:

   ```yaml
   currents:
     testSteps:
       dualWriteFrom: "2026-12-01T00:00:00Z"
       retentionDays: 30
   ```

4. After that time, run tests, then query `test_attempt_steps` in ClickHouse directly for tests that started after it:

   ```sql
   SELECT record_id, attempt, step_count
   FROM default.test_attempt_steps
   WHERE started_at >= toDateTime64('2026-12-01 00:00:00', 3, 'UTC')
   ORDER BY started_at DESC
   LIMIT 20
   ```

   Every completed attempt that has steps must have a row, and its `step_count` must match the steps in its object storage file, `<orgId>/steps/<runId>/<recordId>/<attempt>.json.gz`. The dashboard reads object storage for these tests, so it does not show whether ClickHouse has them.
5. Set `onlyFrom` to a future time:

   ```yaml
   currents:
     testSteps:
       dualWriteFrom: "2026-12-01T00:00:00Z"
       onlyFrom: "2026-12-08T00:00:00Z"
   ```

Do not set `onlyFrom` unless the `writer`, the `server` and the `ai-queue-worker` reach ClickHouse. Without it the writer cannot insert steps and nothing else holds them, so the steps of those tests are lost. The dashboard and AI show no steps when the `server` or `ai-queue-worker` cannot read them.

### Changing the retention

To change `retentionDays`, stop all writers, then start them with the new value. Writers rolled one at a time can store two versions of one test with different expiry dates.

```sh
kubectl scale deploy -l app.kubernetes.io/component=writer --replicas=0
# Wait until no writer pod is left, including Terminating ones, so in-flight inserts finish
kubectl get pods -l app.kubernetes.io/component=writer
helm upgrade <release> <chart> -f currents-helm-config.yaml
kubectl scale deploy -l app.kubernetes.io/component=writer --replicas=<writer.replicas>
```

### Going back

To go back, set both times to empty. New tests then write steps to object storage. Tests already stored in ClickHouse are still read from there.

## Enable SAML SSO (optional)

Delegate sign-in to your SAML 2.0 identity provider (Okta, Microsoft Entra ID, etc.). Users sign in **email-first** — they enter their email, are redirected to your IdP to authenticate, and are auto-provisioned into your organization on return. SMTP must be configured (used for provisioning and invitations).

1. **Create the SAML app in your IdP.** Using Okta as the example, set:
   - **Single Sign-On / ACS URL:** `https://<appHost>/api/auth/sso/saml2/sp/acs/okta`
     — the last segment is your `providerId`; `<appHost>` is your `currents.domains.appHost`.
     Use the same URL as the Recipient and Destination. In Okta, leave "Use this for Recipient URL and Destination URL" checked (the default) and both follow the Single Sign-On URL. Currents rejects an assertion whose Recipient or Destination is any other URL.
   - **Audience / SP Entity ID:** `currents-onprem:your-org` — a stable opaque identifier, **not a URL**.
   - **Name ID format:** `Persistent`
   - **Application username:** Email

   Then download the app's **IdP metadata XML** (it contains the IdP sign-on URL, entity ID, and signing certificate).

2. **Create a secret from the metadata file:**
   ```sh
   kubectl create secret generic currents-sso-saml --from-file=idp-metadata.xml=./idp-metadata.xml
   ```

3. **Enable SSO in your values file** (`currents-helm-config.yaml`, under `currents:`):
   ```yaml
   currents:
     sso:
       saml:
         enabled: true
         # Must match the Audience / SP Entity ID in your IdP (opaque, not a URL)
         issuer: "currents-onprem:your-org"
         # Your IdP name; the last path segment of the ACS callback URL
         providerId: okta
         metadataSecretName: currents-sso-saml
         # Optional:
         # defaultRole: member
         # allowedDomains: "acme.com,acme.io"
         # Accept sign-ins started from the IdP's app dashboard
         # allowIdpInitiated: true
   ```

4. **Apply:**
   ```sh
   helm upgrade --install currents currents --repo https://currents-dev.github.io/helm-charts/ -f currents-helm-config.yaml
   ```

Sign in from the dashboard by entering your email — you'll be redirected to your IdP. New SSO users join your organization automatically with the role from `defaultRole` (default `member`); the root admin continues to sign in with email + password.

A sign-in started from the IdP's app dashboard (an Okta tile, the Entra My Apps portal) is refused unless `allowIdpInitiated` is `true`. Currents can't match it to a request of its own, so leave it off unless your users need the tile.

Once SSO is on, Currents serves its SP metadata at `https://<appHost>/api/auth/sso/saml2/sp/metadata?providerId=okta` (with your `providerId`), for IdPs that import it.

To rotate the IdP signing certificate, replace the secret with the refreshed metadata and restart the server pod:
```sh
kubectl create secret generic currents-sso-saml --from-file=idp-metadata.xml=./idp-metadata.xml \
  --dry-run=client -o yaml | kubectl apply -f -
kubectl rollout restart deploy -l app.kubernetes.io/component=server
```

See the [Configuration Reference](../configuration.md#saml-sso) for all SSO values.