# SEMOSS-deployment
## Kubernetes deployment guide

SEMOSS can be deployed as a service running in a Kubernetes cluster on a cloud provider. The SEMOSS deployment requires the following infrastructure resources:

- Storage bucket.
- Database (PostgreSQL)
- Kubernetes cluster

The Following diagram details the Kubernetes and cloud provider resources that will be created (exmaple for Azure).

<div align="center">
  <a href="img/kubernetes-deployment-azure.png">
    <img alt="SEMOSS Kubernetes deployment architecture (Azure example)" width="840" src="img/kubernetes-deployment-azure.png">
  </a>
  </br>
</div>

Before deploying the SEMOSS container, ensure that the pod has access to both the storage bucket (e.g., S3, Azure Blob, Google Bucket) and the database. Once the necessary policies are in place, the pods and services can be deployed to the Kubernetes cluster.

The details of these cloud resources are passed to the SEMOSS pods as environment variables. These are centralized in the [`semoss-config-and-secrets.yml`](./semoss-config-and-secrets.yml) manifest — a `ConfigMap` for non-sensitive settings and a `Secret` for credentials — which the SEMOSS `Deployment` consumes via `envFrom` rather than inlining every variable.

## Repository layout

| File | Purpose |
|:-----|:--------|
| [`namespace.yml`](./namespace.yml) | Creates the `semoss` namespace |
| [`semoss-config-and-secrets.yml`](./semoss-config-and-secrets.yml) | `ConfigMap` (non-sensitive settings) + `Secret` (credentials), consumed by the SEMOSS pod via `envFrom` |
| [`semoss-deployment.yml`](./semoss-deployment.yml) | SEMOSS `Deployment` |
| [`semoss-service.yml`](./semoss-service.yml) | SEMOSS `Service` (ClusterIP) |
| [`semoss-ingress.yml`](./semoss-ingress.yml) | NGINX `Ingress` |
| `redis-statefulset.yml` / `redis-headless-service.yml` / `redis-config-configmap.yml` / `sentinel-statefulset.yml` / `redis-sentinel-service.yml` / `sentinel-config-configmap.yml` | Redis + Sentinel coordination backend (**default** — HA) |
| `zookeeper-statefulset.yml` / `zookeeper-headless-service.yml` / `zookeeper-service.yml` | ZooKeeper coordination backend (alternative — 3-node ensemble) |
| [`kustomization.yaml`](./kustomization.yaml) | Aggregates all manifests for `kubectl apply -k .` |
| [`deploy.sh`](./deploy.sh) | Staged deploy that waits for each dependency to be Ready before the next |
| [`example/`](./example/) | Filled-in, self-contained runnable stacks (single-node + HA) |
| [`optional-services/`](./optional-services/) | Add-on services not in the base deploy: [unoserver](./optional-services/semoss-maintained/unoserver/) and the [node-builder](./optional-services/semoss-maintained/node-builder/) under `semoss-maintained/`, and [SearXNG](./optional-services/third-party/searxng/) under `third-party/`. See [Optional services](#optional-services) |
| [`legacy/`](./legacy/) | Superseded manifests kept for reference (e.g. the old ZooKeeper `Deployment`) |

## Quick deploy

There are two ways to bring up the whole stack in dependency order. Both read their configuration from [`semoss-config-and-secrets.yml`](./semoss-config-and-secrets.yml), so edit that file first — fill in the database, storage, image, and auth placeholders.

> **Prerequisites:** an external PostgreSQL database and a storage bucket must already exist (see [Database configuration](#database-configuration)), and an NGINX ingress controller should be installed (see [Ingress service](#ingress-service)).

**Option A — declarative, one command (Kustomize):**
```
kubectl apply -k .
```
Creates objects in a dependency-friendly order (Namespace → ConfigMap/Secret → Services → workloads → Ingress). It does **not** wait for readiness between objects; SEMOSS retries its connections until the database and coordination backend are up.

**Option B — staged, with readiness gating:**
```
./deploy.sh                            # Redis + Sentinel backend (default)
CLUSTER_BACKEND=zookeeper ./deploy.sh  # ZooKeeper ensemble instead
TIMEOUT=300s ./deploy.sh               # override the per-stage readiness timeout
```
Applies each stage and blocks on `kubectl rollout status` until the coordination backend is Ready before starting SEMOSS.

Both default to the **Redis + Sentinel** coordination backend. To use **ZooKeeper** instead, see [Cluster coordination backend](#cluster-coordination-backend-redis-or-zookeeper). Whichever backend you choose in the manifests must match the one enabled in `semoss-config-and-secrets.yml`.

The sections below walk through the same resources individually for manual / customized deploys.

## Database configuration

SEMOSS uses eight PostgreSQL databases. In production, put them on four database servers for independent scaling:

| Server | Databases on it |
|:---|:---|
| Core (shared) | `security`, `localmaster`, `scheduler`, `themes`, `prompt_hub` |
| User tracking | `user_tracking` |
| Model logs | `model_logs` |
| Audit logs | `audit_logs` |

**Create each one as its own database.** On the core server, run `CREATE DATABASE` once for each of the five databases. Don't create one database and add five schemas to it. SEMOSS never queries across these databases, and each one uses the `public` schema of its own database.

**Put `user_tracking`, `model_logs` and `audit_logs` on their own servers.** These databases will grow with usage and do not prune by default. With separate servers, you can size, scale and set retention for each one without affecting the core databases or each other.

**Consider a separate server for `scheduler` if you schedule heavily.** If your instance runs a lot of scheduled jobs, the `scheduler` database can get busy enough to slow down the other core databases. In that case, give it its own server, the same as the log databases, and point `CUSTOM_SCHEDULER_CONNECTION_URL` at that host.

For dev or smoke tests, one server holding all eight databases is fine. The [example configurations](#example-configurations) work this way.

You can rename the databases to fit your naming standards. If you do, update `CUSTOM_<db>_DATABASE` and the database name in `CUSTOM_<db>_CONNECTION_URL` to match. Each `CONNECTION_URL` must also use the host of the server that database is on (see [Using managed / SaaS dependencies](#using-managed--saas-dependencies)).

If you are using a PostgreSQL database, you can use [psql](https://www.postgresql.org/docs/current/app-psql.html) to create the databases.
<details>
  <summary>psql installation:</summary>

- Install psql [Ubuntu](https://www.postgresql.org/download/linux/ubuntu/):
```
apt install postgresql
```
- Install psql [Amazon Linux 2023](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToPostgreSQLInstance.html):
``` 
sudo dnf update -y
sudo dnf install postgresql -y
```

</details>

<details>
  <summary>psql example:</summary>

> **Note:** An AWS RDS is used in the following commands, please check your cloud provider for instructions on how to connect to the database.

1.- Connect to the core server.
```
psql -h semoss-core.xxxxxxx.us-east-1.rds.amazonaws.com -p 5432 -U myuser -d postgres
```
2.- Once connected, create the five core databases.
```
CREATE DATABASE security;
CREATE DATABASE localmaster;
CREATE DATABASE scheduler;
CREATE DATABASE themes;
CREATE DATABASE prompt_hub;
```
3.- To confirm the databases have been created:
```
\l
```
4.- To exit from the database
```
\q
```
5.- Repeat steps 1–4 for each log server, creating only that server's database. For example, connect to the model logs server:
```
psql -h semoss-model-logs.xxxxxxx.us-east-1.rds.amazonaws.com -p 5432 -U myuser -d postgres
```
and run:
```
CREATE DATABASE model_logs;
```
Do the same for `user_tracking` and `audit_logs` on their servers. If you gave `scheduler` its own server, create it there instead of on the core server.

</details>


Once SEMOSS pods are launched, they will connect to the databases and initialize tables upon its first launch.

## Ingress service
We use a load balancer to expose the SEMOSS application, and a way to control the load balancer creation in a cloud environment is by using [Ingress Controllers](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/). The [Ingress-NGINX](https://github.com/kubernetes/ingress-nginx) Ingress controller is recommended to externally expose the SEMOSS service.

The Ingress-Nginx can launch a load balancer and manage it using [annotations](https://kubernetes.github.io/ingress-nginx/user-guide/nginx-configuration/annotations/). The instructions on how to deploy the Ingress controller in the cloud environment can be found in the project's [guide](https://kubernetes.github.io/ingress-nginx/deploy/) page.

> **Note:** The Ingress-NGINX controller can use annotations from a cloud provider's controller, such as the [AWS Load Balancer Controller](https://github.com/kubernetes-sigs/aws-load-balancer-controller). Please see the documentation for your cloud provider for more information and the Ingress-NGINX documentation for compatibility and usage information.

## Cluster coordination backend (Redis or ZooKeeper)

First create the **semoss** namespace (the [Quick deploy](#quick-deploy) commands do this for you):

```
kubectl apply -f namespace.yml     # or: kubectl create ns semoss
```

SEMOSS uses a coordination backend to synchronize state across pods in a cluster. Choose **one** of the two options below — the backend you deploy must match the one enabled in [`semoss-config-and-secrets.yml`](./semoss-config-and-secrets.yml).

### Option A — Redis (default)

SEMOSS supports three Redis topologies — **standalone**, **Sentinel** (HA with
automatic failover), and **Redis Cluster** (sharded). Enable one by setting the
matching keys in the ConfigMap (`REDIS_SENTINEL_ENABLED` / `REDIS_CLUSTER_ENABLED`);
the shared keys apply to all modes:

| Mode | Enable flag | Additional keys | Also in `Secret` |
|:-----|:------------|:----------------|:-----------------|
| Standalone | (neither) | `REDIS_HOST`, `REDIS_PORT` | `REDIS_PASSWORD` |
| Sentinel (HA) | `REDIS_SENTINEL_ENABLED: "true"` | `REDIS_MASTER_NAME`, `REDIS_SENTINEL_NODES` | `REDIS_PASSWORD`, `REDIS_SENTINEL_PASSWORD` |
| Redis Cluster | `REDIS_CLUSTER_ENABLED: "true"` | `REDIS_CLUSTER_NODES`, `REDIS_CLUSTER_MAX_ATTEMPTS` | `REDIS_PASSWORD` |

Shared keys (all modes): `SEMOSS_IS_CLUSTER_REDIS`, `REDIS_ENABLED`, `REDIS_TIMEOUT_MS`, `REDIS_POOL_MAX_TOTAL`, `REDIS_POOL_MAX_IDLE`, `REDIS_POOL_MIN_IDLE`.

The **default** is a highly-available Sentinel setup: a master + 2 replicas (a `StatefulSet`) with 3 Sentinels (a `StatefulSet`). Deploy it with:

```
kubectl apply -f redis-headless-service.yml -f redis-config-configmap.yml -f redis-statefulset.yml
kubectl apply -f sentinel-config-configmap.yml -f redis-sentinel-service.yml -f sentinel-statefulset.yml
```

The Sentinel keys are already set in the ConfigMap (`REDIS_SENTINEL_NODES` lists the three Sentinel pods). Set `REDIS_PASSWORD` / `REDIS_SENTINEL_PASSWORD` in the `Secret` if your Redis/Sentinel require auth.

> **Simpler option:** for a single-node (standalone) Redis (dev / smoke tests), see the filled-in [`example/semoss-with-postgres-minio-redis`](./example/semoss-with-postgres-minio-redis) stack. A Redis Cluster is typically an externally-managed service; point `REDIS_CLUSTER_NODES` at its endpoints.

### Option B — ZooKeeper (alternative)

A **3-node ZooKeeper ensemble** (tolerates one node failing). Deploy its headless service (for peer discovery), client service, and the StatefulSet (which gives each node persistent `/data` and `/datalog` volumes):

```
kubectl apply -f zookeeper-headless-service.yml -f zookeeper-service.yml -f zookeeper-statefulset.yml
```

The ensemble is self-configuring: each pod derives a unique `ZOO_MY_ID` from its ordinal, and `ZOO_SERVERS` lists all three members via the headless service DNS. Then, in [`semoss-config-and-secrets.yml`](./semoss-config-and-secrets.yml), disable the Redis block (`SEMOSS_IS_CLUSTER_REDIS: "false"` and remove the Redis keys) and uncomment the ZooKeeper block (`SEMOSS_IS_CLUSTER_ZK`, `ZK_SERVER`). Use one backend or the other, not both.

> **Simpler option:** for a single-node ZooKeeper, see [`example/semoss-with-postgres-minio-zk`](./example/semoss-with-postgres-minio-zk). The older single-pod [Deployment](./legacy/zookeeper-deployment.yml) under `legacy/` is superseded by the StatefulSet.

## Configuring the SEMOSS deployment

SEMOSS configuration lives in [`semoss-config-and-secrets.yml`](./semoss-config-and-secrets.yml), split into a `ConfigMap` (non-sensitive settings) and a `Secret` (credentials). The [SEMOSS Deployment](./semoss-deployment.yml) pulls all of these in with `envFrom` instead of declaring each variable inline:

```yaml
      envFrom:
        - configMapRef:
            name: semoss-config
        - secretRef:
            name: semoss-secrets
```

Edit `semoss-config-and-secrets.yml` to set your database connection details, storage bucket/provider, authentication providers, and cluster backend. That file is organized into commented sections — backing databases, authentication & security (SSO providers), R/Python execution, file limits, clustering, object storage, and runtime/sandboxing — with placeholders (`<...>`) for the values you need to fill in.

Key groups to review:

| Section | What to set |
|:--------|:------------|
| Backing databases | `CUSTOM_<db>_DATABASE` / `_SCHEMA` names to match what you created; credentials + `_CONNECTION_URL` go in the `Secret` |
| Authentication & security | Only `NATIVE` and `MICROSOFT` are enabled by default; other SSO providers (`ADFS`, `GOOGLE`, `KEYCLOAK`, `OKTA`, `SAML`, `LDAP`, …) ship as commented scaffolding. Secret keys / passwords live in the `Secret` |
| Object storage | `SEMOSS_STORAGE_PROVIDER` (`S3`, `MINIO`, `AZURE`, `GCP`, or `LOCAL_FILE_SYSTEM`) plus the matching keys; access/secret keys live in the `Secret` |
| Clustering | Enable exactly one of the ZooKeeper or Redis blocks |
| Secret store | Off by default (`SECRET_STORE_ENABLED: "false"`). See [Managing secrets](#managing-secrets) |

### Managing secrets

`semoss-config-and-secrets.yml` is a template. Its `Secret` holds placeholders, so don't commit the file once you've filled in real values. A Kubernetes `Secret` is only base64-encoded, not encrypted, so in production also turn on [encryption at rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/) for the cluster and limit who can read Secrets in the `semoss` namespace.

**Keeping credentials out of the manifest.** Instead of filling in the `Secret` in the file, you can create `semoss-secrets` yourself from a git-ignored `secrets.env` (one `KEY=value` per line, without quotes):

```
kubectl -n semoss create secret generic semoss-secrets --from-env-file=secrets.env
```

You can also have the [External Secrets Operator](https://external-secrets.io/) sync it from a vault, or commit it encrypted with [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) or [SOPS](https://github.com/getsops/sops). When the Secret comes from somewhere other than this file, delete the `Secret` from your copy of `semoss-config-and-secrets.yml`: `kubectl apply -k .` and `deploy.sh` apply the whole file, so they would overwrite your Secret with the placeholders.

**Keyless access.** Where the cloud supports it, skip keys entirely: object storage and the AWS and Azure secret stores below can authenticate through the pod's service account. See [Keyless object-storage access](#keyless-object-storage-access-irsa--workload-identity).

**SEMOSS secret store.** SEMOSS can keep the credentials of the databases, storage, models, vector stores and other engines users add, plus insight encryption keys, in HashiCorp Vault, Azure Key Vault or AWS Secrets Manager. It doesn't replace `semoss-secrets`: the settings in `semoss-config-and-secrets.yml` still come from the Kubernetes Secret. The store is off by default. To turn it on, set `SECRET_STORE_ENABLED: "true"` and `SECRET_STORE_TYPE` in the ConfigMap, uncomment the store's block there, and uncomment its credentials in the Secret.

With AWS Secrets Manager and no keys set, SEMOSS uses the pod's service account. SEMOSS writes secrets when users add engines, not only reads them, so the IAM role needs `secretsmanager:GetSecretValue`, `CreateSecret`, `PutSecretValue`, `DescribeSecret`, `DeleteSecret` and `RestoreSecret`, plus `kms:GenerateDataKey` and `kms:Decrypt` on the key if you set `AWS_SECRETS_MANAGER_KMS_KEY_ID`.

### Example configurations

Fully filled-in, runnable stacks live under [`example/`](./example) — copy one as a starting point:

| Example | Coordination backend | Notes |
|:--------|:---------------------|:------|
| [`semoss-with-postgres-minio-zk`](./example/semoss-with-postgres-minio-zk) | ZooKeeper (single node) | Postgres + MinIO in-cluster; simplest |
| [`semoss-with-postgres-minio-redis`](./example/semoss-with-postgres-minio-redis) | Redis (single node) | Postgres + MinIO in-cluster |
| [`semoss-with-postgres-minio-zk-ha`](./example/semoss-with-postgres-minio-zk-ha) | ZooKeeper 3-node ensemble | HA coordination |
| [`semoss-with-postgres-minio-redis-ha`](./example/semoss-with-postgres-minio-redis-ha) | Redis + Sentinel | HA coordination (matches the root default) |

These examples run Postgres and MinIO **inside** the cluster. In production you'll more often point SEMOSS at **managed / SaaS** services instead — the section below lists the env vars that change.

### Using managed / SaaS dependencies

When the database and object storage are managed services (e.g. AWS RDS + S3, Cloud SQL + GCS, Azure Database + Blob) rather than in-cluster pods, you don't deploy the Postgres/MinIO manifests at all — you only change connection details in [`semoss-config-and-secrets.yml`](./semoss-config-and-secrets.yml).

**Databases (managed Postgres).** There is one set of keys per database (`security`, `localmaster`, `scheduler`, `themes`, `user_tracking`, `model_logs`, `prompt_hub`, `audit_logs`). Non-sensitive keys live in the `ConfigMap`; credentials and the URL live in the `Secret`. `<db>` below is the per-database prefix (e.g. `CUSTOM_SECURITY_...`).

| Env variable | In-cluster example | Managed / SaaS |
|:---|:---|:---|
| `CUSTOM_<db>_CONNECTION_URL` | `jdbc:postgresql://postgres:5432/security?currentSchema=public` | Point the host at the managed endpoint: `jdbc:postgresql://<rds-endpoint>:5432/security?currentSchema=public` |
| `CUSTOM_<db>_USERNAME` | `myuser` | The managed DB user |
| `CUSTOM_<db>_PASSWORD` | `mypassword` | The managed DB password |
| `CUSTOM_<db>_DATABASE` / `_SCHEMA` | `security` / `public` | The database and schema names you provisioned |

> The five core databases share one host. `user_tracking`, `model_logs` and `audit_logs` each have their own instance, so each of their `CONNECTION_URL`s uses that instance's host. The same applies to `scheduler` if you gave it its own instance. See [Database configuration](#database-configuration).

**Object storage (managed buckets).** Set `SEMOSS_STORAGE_PROVIDER` and the matching keys; access/secret keys go in the `Secret`. Omit `S3_ENDPOINT` (that key is only for pointing S3-mode at MinIO):

| Provider | `SEMOSS_STORAGE_PROVIDER` | Keys to set |
|:---|:---|:---|
| AWS S3 | `S3` | `S3_REGION`, `S3_BUCKET`, `S3_ACCESS_KEY`\*, `S3_SECRET_KEY`\* |
| Google Cloud Storage | `GCP` (or `GCS`/`GOOGLE`) | `GCP_REGION`, `GCP_BUCKET`, `GCP_SERVICE_ACCOUNT_FILE` (mount the JSON key file) |
| Azure Blob Storage | `AZURE` | `AZ_NAME`, `AZ_KEY`\*, `AZ_CONN_STRING`\*, `AZ_GENERATE_DYNAMIC_SAS` |

<sub>\* credentials belong in the `Secret`, not the `ConfigMap`.</sub>

#### Keyless object-storage access (IRSA / Workload Identity)

On a cloud cluster you can skip storage keys entirely and let the pod authenticate
through the cloud's pod-identity mechanism (AWS IRSA / GCP + Azure Workload
Identity) — the recommended approach in production, since no credentials live in
the manifests and they rotate automatically. The pod runs as the
[`serviceaccount.yml`](./serviceaccount.yml) `ServiceAccount` bound to a cloud IAM
role instead of using `S3_ACCESS_KEY` / `S3_SECRET_KEY`. See
[extra-cloud-config/aws-semoss-deployment.md](./extra-cloud-config/aws-semoss-deployment.md) for the full
walkthrough (IAM role, trust policy, and the GCP/Azure annotation equivalents).

**Other values you'll typically set** (managed or not):

| Env variable | Purpose |
|:---|:---|
| `REDIRECT` | The address your browser uses to reach SEMOSS (external host/IP + port or ingress URL) — post-login redirects here |
| `MONOLITH_COOKIE_SET_SECURE` | `"true"` makes the session cookie HTTPS-only. Set `"false"` when accessing over plain HTTP (local/dev) or the cookie isn't sent and login fails |
| `AGENT_DEFAULT_TOOLS_ENABLE_NODE` / `NODE_SERVER_ENDPOINT` | Node.js agent tools and the optional client build service. See [Node.js](#nodejs-agent-tools--client-build-service) |
| coordination backend | `REDIS_SENTINEL_NODES` (default) or `ZK_SERVER` — point at your coordination service |
| `image` | The SEMOSS image to deploy (set in [`semoss-deployment.yml`](./semoss-deployment.yml)) |

For the full list of configuration parameters, refer to the [AI Server Configuration Parameters]().

After updating the configuration, deploy SEMOSS. With the [Quick deploy](#quick-deploy) commands the `Deployment` and `Service` are applied for you; to do it manually, apply the [SEMOSS-deployment](./semoss-deployment.yml) and then expose the pods with the [SEMOSS-service](./semoss-service.yml) YAML file:

```apiVersion: v1
kind: Service
metadata:
  name: semoss-service
  namespace: semoss
spec:
  internalTrafficPolicy: Cluster
  ipFamilies:
  - IPv4
  ipFamilyPolicy: SingleStack
  ports:
  - port: 8080
    protocol: TCP
    targetPort: 8080
  selector:
    app.kubernetes.io/instance: semoss
    app.kubernetes.io/name: semoss
  sessionAffinity: None
  type: ClusterIP
```

## Creating the Ingress service


Use the [SEMOSS-ingress](./semoss-ingress.yml) YAML file to create the ingress resource and define the rules for routing traffic to the backend SEMOSS service.
> **Note:** The ingress resource can be configured to have externally-reachable URLs and terminate SSL / TLS. Please see the Kubernetes [documentation](https://kubernetes.io/docs/concepts/services-networking/ingress/) for more information.

<details>
  <summary>Example of the SEMOSS-ingress resource that uses SSL certificates:</summary>

Create a kubernetes TLS secret:

```
kubectl -n semoss create secret tls <testsecret-tls> --cert=path/to/tls.crt --key=path/to/tls.key    
```

If the certifificate includes the cert and the encrypted RSA key (the cert will show *-----BEGIN RSA PRIVATE KEY-----* and *Proc-Type: 4,ENCRYPTED*) in the same file, obtain the key by running `openssl rsa -in encrypted.key -out tls.key`

After the secret has been created use the secret name in the Ingress resource manifest:
```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: semoss-ingress
  namespace: semoss
  annotations:
    kubernetes.io/ingress.class: nginx
    nginx.ingress.kubernetes.io/affinity: cookie
    nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: 500m
    nginx.ingress.kubernetes.io/proxy-read-timeout: "600"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "600"
    nginx.ingress.kubernetes.io/session-cookie-expires: "172800"
    nginx.ingress.kubernetes.io/session-cookie-max-age: "172800"
    nginx.ingress.kubernetes.io/session-cookie-name: semoss-nginx-sticky
    nginx.ingress.kubernetes.io/session-cookie-path: /
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.org/client-max-body-size: 500m
spec:
  tls:
  - hosts:
      - demo.semoss.org # URL
    secretName: testsecret-tls
  rules:
    - host: demo.semoss.org # URL
      http:
        paths:
          - path: /
            pathType: ImplementationSpecific
            backend:
              service:
                name: semoss-service
                port:
                  number: 8080

  
```
</details>

<details>
  <summary> Example of the SEMOSS-ingress resource that is not using SSL certificates</summary>

```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  annotations:
    nginx.ingress.kubernetes.io/affinity: cookie
    nginx.ingress.kubernetes.io/app-root: /SemossWeb
    nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
    nginx.ingress.kubernetes.io/hsts: "true"
    nginx.ingress.kubernetes.io/hsts-include-subdomains: "true"
    nginx.ingress.kubernetes.io/hsts-max-age: "31536000"
    nginx.ingress.kubernetes.io/hsts-preload: "true"
    nginx.ingress.kubernetes.io/proxy-body-size: 500m
    nginx.ingress.kubernetes.io/proxy-cookie-path: ~*^/.* /
    nginx.ingress.kubernetes.io/proxy-read-timeout: "350"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "350"
    nginx.ingress.kubernetes.io/session-cookie-expires: "172800"
    nginx.ingress.kubernetes.io/session-cookie-max-age: "172800"
    nginx.ingress.kubernetes.io/session-cookie-name: semoss-nginx-prod
    nginx.ingress.kubernetes.io/session-cookie-path: /
    nginx.ingress.kubernetes.io/session-cookie-secure: "true"
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.org/client-max-body-size: 500m
  name: semoss-ingress
  namespace: semoss
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - backend:
          service:
            name: semoss-service
            port:
              number: 8080
        path: /
        pathType: ImplementationSpecific
```
</details>

After the ingress resource has been created get the Load balancer's Address.
```
$ kubectl -n semoss get ingress -o wide
NAME             CLASS    HOSTS             ADDRESS                      PORTS   AGE
semoss-ingress   <none>   demo.semoss.org   ID.elb.REGION.amazonaws.com   80      87d
```

The address value will be used to replace the INGRESS_DNS placeholder mentioned in the **REDIRECT** key value.

## Gateway API (Envoy Gateway)

Ingress-NGINX was retired upstream in March 2026 and no longer gets security fixes, so a new SEMOSS deployment should not use it. SEMOSS supports two ways to expose the application through a cloud load balancer. Pick **one** per deployment:

| | Ingress | Gateway API |
|:--|:--|:--|
| Kubernetes API | `Ingress` (`networking.k8s.io`) | `Gateway` + `HTTPRoute` (`gateway.networking.k8s.io`) |
| Controller | An Ingress controller (Traefik) | [Envoy Gateway](https://gateway.envoyproxy.io/) |
| SEMOSS manifests | [`semoss-ingress.yml`](./semoss-ingress.yml) | [`envoy-gateway/`](./envoy-gateway/) |
| Where behavior is set | Annotations on the `Ingress` | Typed policy resources (`ClientTrafficPolicy`, `BackendTrafficPolicy`, ...) |

[Gateway API](https://gateway-api.sigs.k8s.io/) is the Kubernetes successor to `Ingress`. It separates the platform-owned pieces (`GatewayClass`, `Gateway`: the load balancer, listeners and certificates) from the application-owned pieces (`HTTPRoute`: which paths go to which service), and it replaces controller-specific annotations with typed, validated policy resources. Envoy Gateway is the Gateway API implementation these manifests target.

### What SEMOSS needs from the edge

| SEMOSS requirement | Envoy Gateway resource |
|:--|:--|
| TLS termination | `Gateway` HTTPS listener with a TLS `Secret` |
| HTTP to HTTPS redirect | `HTTPRoute` with a `RequestRedirect` filter on the HTTP listener |
| Large uploads (500 MB) | `ClientTrafficPolicy` `connection.bufferLimit` |
| HSTS | `ClientTrafficPolicy` `headers.lateResponseHeaders` |
| Idle timeouts | `ClientTrafficPolicy` `timeout.http.idleTimeout` and `BackendTrafficPolicy` `timeout.http.connectionIdleTimeout` |
| Sticky sessions across SEMOSS pods | `BackendTrafficPolicy` `loadBalancer` `ConsistentHash` on a cookie |
| `/` redirects to `/SemossWeb` | `HTTPRoute` with a `RequestRedirect` filter |
| Several SEMOSS instances behind one load balancer (`/<path>`) | `HTTPRoute` plus an `HTTPRouteFilter` URL rewrite |
| Cookie path rewrite for path-based routing | `EnvoyExtensionPolicy` (Lua) |

> **Note:** Envoy applies a default request timeout of 15 seconds per route. SEMOSS has long-running requests (for example streaming model responses), so set `timeout.http.requestTimeout` on the `BackendTrafficPolicy` (or `timeouts.request` on the `HTTPRoute` rule) to a value that fits your workload. The examples only set idle timeouts.

### Deploying with Envoy Gateway

The complete steps, manifests and troubleshooting live in [`envoy-gateway/README.md`](./envoy-gateway/README.md). In short:

1. Install the Gateway API CRDs and the Envoy Gateway CRDs.
2. Install the Envoy Gateway controller with Helm.
3. Apply `envoy-gateway/infrastructure/` once per cluster: the `GatewayClass`, a `Gateway` (HTTP only or HTTP + HTTPS), and the client policies. Add your cloud provider's load balancer annotations to the `Gateway` `spec.infrastructure.annotations`.
4. Copy the matching routing example from `envoy-gateway/examples/` (`http` or `https`, `root-path-routing` for one instance on the host or `path-based-routing` for several instances under `/<path>`), set your host name and namespace, and apply it. See [Routing patterns](./envoy-gateway/README.md#routing-patterns).
5. Get the load balancer address from the `Gateway` and point your DNS at it (this is the value for the `INGRESS_DNS` placeholder mentioned in the **REDIRECT** key value).

> **Note:** Do not attach an `Ingress` and an `HTTPRoute` to the same host. Use one routing option per deployment.

## Optional services

[`optional-services/`](./optional-services/) holds add-on services that are **not** part of the base deploy and are left out of [`kustomization.yaml`](./kustomization.yaml). [`semoss-maintained/`](./optional-services/semoss-maintained/) holds the services whose images SEMOSS builds and publishes, one folder per service, and [`third-party/`](./optional-services/third-party/) holds services that run another project's published image. Apply the ones you need on their own (`kubectl apply -f <folder>/`), then point SEMOSS at them through [`semoss-config-and-secrets.yml`](./semoss-config-and-secrets.yml).

| Service | Manifests | In-cluster endpoint | SEMOSS env var |
|:--------|:----------|:--------------------|:---------------|
| unoserver (LibreOffice document conversion) | [`semoss-maintained/unoserver/`](./optional-services/semoss-maintained/unoserver/) | `http://unoserver-service.semoss.svc.cluster.local:8080` | `UNOSERVER` |
| [node-builder](https://github.com/SEMOSS/smss-node-builder) (client app builds) | [`semoss-maintained/node-builder/`](./optional-services/semoss-maintained/node-builder/) | `http://node-builder-service.semoss.svc.cluster.local:3000` | `NODE_SERVER_ENDPOINT` |
| [SearXNG](https://github.com/searxng/searxng) (web search for agents) | [`third-party/searxng/`](./optional-services/third-party/searxng/) | `http://searxng-service.semoss.svc.cluster.local:8080` | `WEB_SEARCH_ENABLED`, `SEARXNG_URL`. See [SearXNG](#searxng-web-search) |

### Node.js (agent tools + client build service)

| Env variable | Default in these manifests | Purpose |
|:---|:---|:---|
| `AGENT_DEFAULT_TOOLS_ENABLE_NODE` | `"true"` | Turns on the Node.js tools in the agent's default toolset |
| `NODE_SERVER_ENDPOINT` | commented out | URL of the node-builder service. At startup `setNodeServerEndpoint.sh` writes it into `RDF_Map.prop`; if it's unset, `RDF_Map.prop` is left as is |
| `NODE_HOME` | not set | Comes from the SEMOSS image. See below |

**`NODE_HOME` comes from the image.** The SEMOSS Docker image installs Node and sets its location:

```dockerfile
ARG NODE_VERSION=24.21.0
ENV NODE_HOME=/opt/node
```

So you don't need to set `NODE_HOME` in the ConfigMap. Set it only if you build a custom image that installs Node somewhere else. Local (non-Docker) installs still have to set `NODE_HOME` themselves, which is why local setups define it and these manifests don't.

**Deploying the build service.** The node-builder (source: [SEMOSS/smss-node-builder](https://github.com/SEMOSS/smss-node-builder), image: `quay.io/semoss/smss-node-builder`) takes a zipped `client/` folder, runs `pnpm install && pnpm build`, and returns the compiled `portals/` folder as a zip. To enable it:

```
kubectl apply -f optional-services/semoss-maintained/node-builder/
```

Then uncomment `NODE_SERVER_ENDPOINT` in `semoss-config-and-secrets.yml`, re-apply it, and restart SEMOSS so `RDF_Map.prop` picks up the new value:

```yaml
  NODE_SERVER_ENDPOINT: "http://node-builder-service.semoss.svc.cluster.local:3000"
```

> **`localhost:3000` vs. the Service URL:** `http://localhost:3000` is the value for local development, and it also works if you run the builder as a sidecar container in the SEMOSS pod. When the builder runs as its own `Deployment` (as here), SEMOSS has to use the Service DNS name above, because `localhost` inside the SEMOSS pod doesn't reach it.

Each builder pod runs up to `MAX_CONCURRENT_BUILDS` (3) builds at a time. When a pod is full, its `/ready` probe fails and the pod drops out of the Service until a build finishes. Builds run `pnpm install`, so the pods need egress to the npm registry, or a pnpm registry mirror in air-gapped clusters. To autoscale, see the HPA in the upstream [`k8s-manifests.yaml`](https://github.com/SEMOSS/smss-node-builder/blob/main/k8s-manifests.yaml).

### SearXNG (web search)

[SearXNG](https://github.com/searxng/searxng) is a self-hosted metasearch engine. SEMOSS's Web Search MCP calls it so that models without a built-in search tool (Laguna, Nova, Claude on Bedrock) can search the web and read pages. Its image, `docker.io/searxng/searxng`, comes from the SearXNG project, which is why it lives under `third-party/`.

| File | Creates |
|:-----|:--------|
| [`searxng-config-and-secrets.yml`](./optional-services/third-party/searxng/searxng-config-and-secrets.yml) | The `searxng-config` ConfigMap, holding SearXNG's `settings.yml` (JSON results on, rate limiter off), and the `searxng-secrets` Secret, holding `SEARXNG_SECRET` |
| [`searxng-deployment.yml`](./optional-services/third-party/searxng/searxng-deployment.yml) | `searxng-deployment`, which mounts the settings as `/etc/searxng/settings.yml` |
| [`searxng-service.yml`](./optional-services/third-party/searxng/searxng-service.yml) | `searxng-service` (ClusterIP, port 8080) |

**Deploying it.** Replace `<SEARXNG_SECRET>` in `searxng-config-and-secrets.yml` with a random value from `openssl rand -hex 32`, or keep the filled-in copy in a git-ignored `*.local.yml` file. Then apply the folder:

```
kubectl apply -f optional-services/third-party/searxng/
```

From Lens, create the files in the same order: `searxng-config-and-secrets.yml` first, then the Deployment and the Service. To check it from your machine:

```
kubectl -n semoss port-forward svc/searxng-service 8888:8080
curl -s "http://localhost:8888/search?q=semoss&format=json" | head -c 300
```

**Pointing SEMOSS at it.** Uncomment both lines in `semoss-config-and-secrets.yml`, re-apply it, and restart SEMOSS:

```yaml
  WEB_SEARCH_ENABLED: "true"
  SEARXNG_URL: "http://searxng-service.semoss.svc.cluster.local:8080"
```

| Env variable | Purpose |
|:---|:---|
| `WEB_SEARCH_ENABLED` | Registers the Web Search MCP at startup. It is off by default, so instances without SearXNG never offer the tools |
| `SEARXNG_URL` | Where the Web Search MCP's tools reach SearXNG |

The settings must keep JSON results on and the rate limiter off. The SEMOSS repo carries the same file for local Docker runs (`project/platform__web-search/searxng/settings.yml`), so change both together.

SearXNG gets its results by querying public search engines (Google, Bing, DuckDuckGo, Brave and others), so the pods need internet egress. Those engines sometimes throttle cloud IP ranges; when they all do, searches come back empty, and the SEMOSS tool lists the engines that didn't respond. Automated querying is also against those engines' terms of service, so confirm that is acceptable for your deployment.

## Additional information
- [AWS](./extra-cloud-config/aws-semoss-deployment.md)
