# Envoy Gateway for SEMOSS

## Overview

This folder provides a template for exposing the SEMOSS service using [Envoy Gateway](https://gateway.envoyproxy.io/) and the Kubernetes [Gateway API](https://gateway-api.sigs.k8s.io/) on a new deployment. It is the Gateway API alternative to the Ingress route in [`semoss-ingress.yml`](../semoss-ingress.yml); use one or the other for a given SEMOSS deployment. Ingress-NGINX was retired upstream in March 2026, so neither option uses it.

Gateway API splits the work between two roles:

- **Platform** owns the `GatewayClass`, the `Gateway` (load balancer, listeners, TLS certificate) and the policies that apply to every route. These live in [`infrastructure/`](./infrastructure/) and are deployed once per cluster.
- **Application** owns the `HTTPRoute` and per-route policies for a SEMOSS instance. These live in [`examples/`](./examples/); copy and customize them.

**Key Benefits:**

- **Gateway API Native** - Built for the Kubernetes Gateway API standard
- **Separation of Concerns** - Shared infrastructure resources + per-application routing configs
- **Path-based Routing** - Path-based routing behind a single load balancer
- **Traffic control** - Includes session affinity, traffic policies, and extension policies

## Traffic Flow

```mermaid
graph TB
    Client([Client])
    LB[Cloud Load Balancer]
    Gateway[Envoy Gateway]
    Envoy[Envoy Proxy Pods]
    App[SEMOSS Service]

    Client --> LB
    LB --> Gateway
    Gateway --> Envoy
    Envoy --> App
```

**Flow:**

- Traffic hits cloud load balancer
- Load balancer forwards to the Envoy proxy service that Envoy Gateway creates for the Gateway
- Envoy proxies apply policies (ClientTrafficPolicy, BackendTrafficPolicy, EnvoyExtensionPolicy)
- HTTPRoutes determine which application receives the request
- Traffic routes to SEMOSS service

## Deployment at a glance

1. [Before you start](#1-before-you-start): requirements and the two choices you make (listener type, routing pattern)
2. [Install the CRDs](#2-install-the-crds)
3. [Install the Envoy Gateway controller](#3-install-the-envoy-gateway-controller)
4. [Deploy the Gateway](#4-deploy-the-gateway): GatewayClass, Gateway, redirect, client policies, DNS
5. [Configure the Gateway](#5-configure-the-gateway): load balancer, TLS, body size, timeouts, HSTS, scaling
6. [Route traffic to SEMOSS](#6-route-traffic-to-semoss): root-path or path-based routing
7. [Verify end to end](#7-verify-end-to-end)
8. [Troubleshooting](#troubleshooting) and [Removing everything](#removing-everything)

### Repository Structure

```bash
infrastructure/                 # Shared cluster-level resources
├── 01-gateway-class            # Defines the gateway class
├── 02-gateway-http-listener    # Creates a LoadBalancer with HTTP Global listener
├── 02-gateway-https-listener   # Creates a LoadBalancer with HTTP + HTTPS listeners and a redirect
│   ├── 01-gateway              # LoadBalancer
│   └── 02-httproutes           # HTTP to HTTPS redirect
├── 03-clienttrafficpolicies    # Client-side policies (e.g. Request Body Size Limits, HSTS and IdleTimeOut)
└── 04-envoyextensionpolicies   # Cookie Path Rewrite

examples/                       # Application routing templates (copy & customize)
├── http                        # Routes for the HTTP-only Gateway
│   ├── root-path-routing/          # Single app at root path (/)
│   │   ├── 01-httproutes              # HTTP routes
│   │   └── 02-backendtrafficpolicies  # Session Affinity and Proxy timeout
│   └── path-based-routing/         # Multiple apps with path prefixes (/team-a, /team-b)
│       ├── 01-httproutes              # HTTP routes and URL rewrite filter
│       └── 02-backendtrafficpolicies  # Session Affinity and Proxy timeout
└── https                       # Routes for the HTTP + HTTPS Gateway
    ├── root-path-routing/          # Single app at root path (/)
    │   ├── 01-httproutes              # HTTPS routes
    │   └── 02-backendtrafficpolicies  # Session Affinity and Proxy timeout
    └── path-based-routing/         # Multiple apps with path prefixes (/team-a, /team-b)
        ├── 01-httproutes              # HTTPS routes and URL rewrite filter
        └── 02-backendtrafficpolicies  # Session Affinity and Proxy timeout
```

## 1. Before you start

Requirements:

- A Kubernetes cluster with a cloud load balancer integration (for example the AWS Load Balancer Controller, or the cloud provider's built-in one)
- `kubectl` and Helm 3, pointed at that cluster
- The `semoss` namespace (see [`namespace.yml`](../namespace.yml)) and the SEMOSS `Service` (`semoss-service`, port 8080) from the main [deployment guide](../README.md)
- For the HTTPS listener: a `kubernetes.io/tls` Secret named `semoss-tls-cert` in the same namespace as the `Gateway` (or change `certificateRefs` in the Gateway manifest):

  ```bash
  kubectl create secret tls semoss-tls-cert --cert=tls.crt --key=tls.key -n semoss
  ```

Two choices to make up front:

| Choice | Options | Guidance |
|:--|:--|:--|
| Listener type | **HTTP only** (`02-gateway-http-listener`) or **HTTP + HTTPS** (`02-gateway-https-listener`) | HTTP + HTTPS terminates TLS in Envoy with your certificate and redirects HTTP to HTTPS. Use HTTP only when TLS is handled in front of the cluster, or for a first test |
| Routing pattern | **root-path** or **path-based** | root-path: one SEMOSS instance owns the host (`https://<host>/`). path-based: several instances share one host and load balancer under `/<path>`. See [Route traffic to SEMOSS](#6-route-traffic-to-semoss) |

The Gateway is called `semoss-envoy-gateway` and lives in the `semoss` namespace in every manifest in this folder.

## 2. Install the CRDs

The CRDs are installed once per cluster, before the controller.

### Kubernetes Gateway API CRDs

The Kubernetes Gateway API CRDs do not come installed by default on most Kubernetes clusters. Install them with the following command:

```bash
kubectl get crd gateways.gateway.networking.k8s.io &> /dev/null || \
  { kubectl kustomize "github.com/kubernetes-sigs/gateway-api/config/crd?ref=v1.4.0" | kubectl apply -f -; }
```

**CRDs that will be installed:**

- backendtlspolicies.gateway.networking.k8s.io
- gatewayclasses.gateway.networking.k8s.io
- gateways.gateway.networking.k8s.io
- grpcroutes.gateway.networking.k8s.io
- httproutes.gateway.networking.k8s.io
- referencegrants.gateway.networking.k8s.io

**Verify installation:**

```bash
kubectl api-resources | grep -i gateway.networking
```

> **Note:** Latest gateway-api CRD API list and release version can be found on the [project's](https://github.com/kubernetes-sigs/gateway-api) repository. Use a Gateway API CRD version that your Envoy Gateway release supports (see its release notes).

### Envoy Gateway CRDs

Envoy Gateway requires its own CRDs to be installed separately. Install them with:

```bash
helm template eg oci://docker.io/envoyproxy/gateway-crds-helm \
  --version v1.6.2 \
  --set crds.gatewayAPI.enabled=false \
  --set crds.gatewayAPI.channel=standard \
  --set crds.envoyGateway.enabled=true \
  | kubectl apply --server-side -f -
```

**CRDs that will be installed:**

- backends.gateway.envoyproxy.io
- backendtrafficpolicies.gateway.envoyproxy.io
- clienttrafficpolicies.gateway.envoyproxy.io
- envoyextensionpolicies.gateway.envoyproxy.io
- envoypatchpolicies.gateway.envoyproxy.io
- envoyproxies.gateway.envoyproxy.io
- httproutefilters.gateway.envoyproxy.io
- securitypolicies.gateway.envoyproxy.io

**Verify installation:**

```bash
kubectl api-resources | grep -i gateway.envoyproxy
```

## 3. Install the Envoy Gateway controller

Install the controller with Helm (the CRDs are already installed, so skip them):

```bash
helm install eg oci://docker.io/envoyproxy/gateway-helm \
  --version v1.6.2 \
  -n envoy-gateway-system \
  --create-namespace \
  --skip-crds
```

Wait for it to be ready:

```bash
kubectl wait --timeout=5m -n envoy-gateway-system deployment/envoy-gateway --for=condition=Available
kubectl get pods -n envoy-gateway-system
```

The chart installs only the controller (the control plane) into `envoy-gateway-system`. It does not create a `GatewayClass` or a `Gateway` (you create those in the next step), and the Envoy proxy pods that carry traffic do not exist until a Gateway does.

## 4. Deploy the Gateway

Apply the shared infrastructure once per cluster, in order. Choose **one** Gateway: HTTP only, or HTTP + HTTPS. If you use the HTTPS Gateway, finish [step 5](#5-configure-the-gateway) first or at least edit its load balancer annotations (it contains a placeholder security group).

```bash
kubectl apply -f infrastructure/01-gateway-class/

# Option 1: HTTP listener only
kubectl apply -f infrastructure/02-gateway-http-listener/

# Option 2: HTTP + HTTPS listeners with the HTTP to HTTPS redirect
kubectl apply -f infrastructure/02-gateway-https-listener/01-gateway/
kubectl apply -f infrastructure/02-gateway-https-listener/02-httproutes/

# Policies for the Gateway (both options)
kubectl apply -f infrastructure/03-clienttrafficpolicies/
kubectl apply -f infrastructure/04-envoyextensionpolicies/
```

Check each layer:

```bash
kubectl get gatewayclass envoy                          # ACCEPTED should be True
kubectl get gateway semoss-envoy-gateway -n semoss -w   # PROGRAMMED should become True and an ADDRESS appear
kubectl get clienttrafficpolicy,envoyextensionpolicy -n semoss
kubectl get pods,svc -n envoy-gateway-system -l gateway.envoyproxy.io/owning-gateway-name=semoss-envoy-gateway
```

The last command shows the Envoy proxy pods and the `LoadBalancer` `Service` that Envoy Gateway created for the Gateway. The cloud load balancer is that Service.

Get the load balancer address and point your DNS record at it:

```bash
kubectl get gateway semoss-envoy-gateway -n semoss -o jsonpath='{.status.addresses[0].value}{"\n"}'
```

This is also the value for the `INGRESS_DNS` placeholder mentioned in the **REDIRECT** key value of the [main guide](../README.md).

## 5. Configure the Gateway

Everything below is a field in a manifest in this folder. To change a setting, edit the file and `kubectl apply -f` it again; Envoy Gateway reconciles the change without a restart. Check the result with `kubectl describe <kind> <name> -n semoss` (look at the `Accepted` condition).

| Setting | File | Field | Value in the repo |
|:--|:--|:--|:--|
| Load balancer type, internal or external, security groups | the Gateway manifest in `infrastructure/02-*` | `spec.infrastructure.annotations` | AWS NLB annotations. The HTTP Gateway is internal; the HTTPS Gateway is external with a placeholder security group `sg-xxx` that you must replace or remove |
| TLS certificate | HTTPS Gateway | `listeners[https].tls.certificateRefs[0].name` | `semoss-tls-cert` |
| Which namespaces may attach routes | the Gateway manifest | `listeners[*].allowedRoutes.namespaces.from` | HTTP-only Gateway: `All`. HTTP + HTTPS Gateway: the HTTP listener `Same` (it only carries the redirect), the HTTPS listener `All` |
| Maximum request body (uploads) | `03-clienttrafficpolicies` | `connection.bufferLimit` | `524288000` (500 MB, in bytes) |
| HSTS | `03-clienttrafficpolicies` | `headers.lateResponseHeaders` | `max-age=31536000; includeSubDomains; preload` |
| Client idle timeout | `03-clienttrafficpolicies` | `timeout.http.idleTimeout` | `350s` |
| Envoy headers (needed by path-based routing) | `03-clienttrafficpolicies` | `headers.enableEnvoyHeaders` | `true` |
| Cookie path rewrite | `04-envoyextensionpolicies` | `lua.inline` | Rewrites the `Path` of cookies SEMOSS sets to `/` |
| Sticky sessions | the route's `BackendTrafficPolicy` (see [step 6](#6-route-traffic-to-semoss)) | `loadBalancer.consistentHash.cookie` | cookie `envoy-session` (root-path) or `semoss-<path>-envoy-sticky`, 48h, `Secure`, `Path=/` |
| Upstream idle timeout | the route's `BackendTrafficPolicy` | `timeout.http.connectionIdleTimeout` | `350s` |
| Request timeout | the route's `BackendTrafficPolicy` | `timeout.http.requestTimeout` | not set, so Envoy's default of 15 seconds per route applies |

Notes:

- **Request timeout:** SEMOSS has long-running requests (for example streaming model responses). Set `timeout.http.requestTimeout` in the `BackendTrafficPolicy` (or `timeouts.request` on the `HTTPRoute` rule) to a value that fits your workload; `0s` disables it.
- **One ClientTrafficPolicy per Gateway:** keep all client-side settings in the single policy in `03-clienttrafficpolicies`. A second policy targeting the same Gateway is not applied.
- **One BackendTrafficPolicy per HTTPRoute:** see [step 6](#6-route-traffic-to-semoss).
- **Load balancer annotations** depend on the cloud. The manifests show AWS. Examples for other clouds: Azure internal load balancer `service.beta.kubernetes.io/azure-load-balancer-internal: "true"`; GKE internal `networking.gke.io/load-balancer-type: "Internal"`. Check your provider's documentation.

**Optional: proxy replicas and resources.** Envoy Gateway runs the proxy pods; tune them with an `EnvoyProxy` resource referenced from the Gateway:

```yaml
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: EnvoyProxy
metadata:
  name: semoss-envoy-proxy
  namespace: semoss
spec:
  provider:
    type: Kubernetes
    kubernetes:
      envoyDeployment:
        replicas: 2
```

Then add this to the Gateway manifest and re-apply it:

```yaml
spec:
  infrastructure:
    parametersRef:
      group: gateway.envoyproxy.io
      kind: EnvoyProxy
      name: semoss-envoy-proxy
```

## 6. Route traffic to SEMOSS

Routes are the application-owned part. Both patterns attach `HTTPRoute` resources to the shared Gateway `semoss-envoy-gateway`. Choose by how many SEMOSS instances share the load balancer and host name.

| | `root-path-routing` | `path-based-routing` |
|:--|:--|:--|
| Use when | One SEMOSS instance owns the host: `https://<host>/` | Several SEMOSS instances (usually one per namespace) share one load balancer and host: `https://<host>/<path-a>/`, `https://<host>/<path-b>/` |
| Prefix seen by SEMOSS | None | `/<path>` is stripped before the request reaches SEMOSS; Envoy adds `X-Forwarded-Prefix: /<path>` |
| Resources per instance | `HTTPRoute`, `BackendTrafficPolicy` | `HTTPRoute`, `HTTPRouteFilter`, `BackendTrafficPolicy` |
| Folders | `examples/{http,https}/root-path-routing/` | `examples/{http,https}/path-based-routing/` |

Use the `https` examples with the HTTP + HTTPS Gateway and the `http` examples with the HTTP-only Gateway. The only difference between them is the listener the route attaches to (`sectionName: https` or `http`).

### Root-path routing

One instance serves the whole host.

`01-httproutes/` creates one `HTTPRoute` (`semoss-httproute-root-approot-redirect`) with two rules:

1. `Exact /` returns a 302 redirect to `/SemossWeb/packages/client/dist/`, the SEMOSS UI.
2. `PathPrefix /` forwards everything else to `semoss-service:8080`.

`02-backendtrafficpolicies/` creates one `BackendTrafficPolicy` targeting that route. It sets cookie-based session affinity (a `ConsistentHash` on the `envoy-session` cookie, 48h, `Secure`, `Path=/`) so a user keeps landing on the same SEMOSS pod, and a 350s upstream idle timeout.

To deploy:

```bash
cp -r examples/https/root-path-routing/ SEMOSS-envoy/    # examples/http/... for the HTTP-only Gateway
# Edit the files in SEMOSS-envoy/ (see below)
kubectl apply -f SEMOSS-envoy/01-httproutes/
kubectl apply -f SEMOSS-envoy/02-backendtrafficpolicies/
```

To customize: set `hostnames` on the route, make sure `backendRefs` points at your `semoss-service` (no `namespace:` unless you have a `ReferenceGrant`), and keep the `BackendTrafficPolicy` `targetRef.name` equal to the route name. The `https` example also ships `02-semoss-httproutefilter.yaml`, which no rule in the route references; it is harmless to apply.

### Path-based routing

Several SEMOSS instances behind one load balancer and one host name, each under its own prefix.

```mermaid
graph LR
    Client([Client]) --> Gateway[semoss-envoy-gateway]
    Gateway -->|/team-a/*| A[semoss-service in namespace semoss-a]
    Gateway -->|/team-b/*| B[semoss-service in namespace semoss-b]
```

Each instance gets its own set of three resources, created in **that instance's namespace**. `<path>` is a short, lowercase, URL-safe name without slashes (for example `team-a`).

| File | Resource name | What it does |
|:--|:--|:--|
| `01-httproutes/01-semoss-httproute-approot-redirect.yaml` | `semoss-httproute-app-<path>-redirect` | The `HTTPRoute`: redirect rules plus the forwarding rule |
| `01-httproutes/02-semoss-httproutefilter.yaml` | `httproutefilter-<path>-rewritetarget` | Strips `/<path>` from the request path (`^/<path>/(.*)$` becomes `/\1`) |
| `02-backendtrafficpolicies/01-...yaml` | `semoss-backendtrafficpolicy-<path>-session-affinity` | Sticky-session cookie `semoss-<path>-envoy-sticky` and the 350s upstream idle timeout |

The `HTTPRoute` has four rules, in this order (the exact matches must come before the catch-all):

1. `Exact /<path>` returns a 302 to `/<path>/SemossWeb/packages/client/dist/`.
2. `Exact /<path>/` returns the same 302.
3. `Exact /<path>/SemossWeb` (no trailing slash) returns a 302 to `/<path>/SemossWeb/packages/client/dist`. Without this rule Envoy would strip the prefix, SEMOSS would answer with its own redirect to `/SemossWeb/`, and the `Location` header would lose `/<path>`.
4. A regular expression `^/<path>/.*` is the catch-all. It sets `X-Forwarded-Prefix: /<path>`, applies the `HTTPRouteFilter` to strip the prefix, and forwards to `semoss-service:8080` in the same namespace.

This relies on `enableEnvoyHeaders: true` in the Gateway's `ClientTrafficPolicy` (already set in `infrastructure/03-clienttrafficpolicies/`).

**Fields to set for each instance**

| Where | What to set |
|:--|:--|
| All three files | Replace every `<path>` (resource names, match values, rewrite pattern, cookie name). `sed -i.bak 's|<path>|team-a|g' <file>` does it |
| `metadata.namespace` of all three | The namespace where this instance's `semoss-service` runs. A `BackendTrafficPolicy` must be in the same namespace as the route it targets |
| `HTTPRoute` `parentRefs` | Gateway name `semoss-envoy-gateway`, `sectionName` `https` (or `http`), and `namespace: semoss` (the Gateway's namespace) when the instance runs in a different namespace |
| `HTTPRoute` `hostnames` | Your host name; use the same one for every instance |
| `HTTPRoute` `backendRefs` | `semoss-service` and port 8080 in the route's own namespace |
| `BackendTrafficPolicy` | `targetRef.name` must equal the `HTTPRoute` name; the cookie name must be unique per instance |

Routes in other namespaces can only attach if the Gateway listener allows them (`allowedRoutes.namespaces.from: All`). The HTTP-only Gateway and the HTTPS listener of the HTTP + HTTPS Gateway allow this. The HTTP listener of the HTTP + HTTPS Gateway only carries the redirect route and accepts routes from its own namespace.

**Example: two instances**

```bash
for p in team-a team-b; do
  cp -r examples/https/path-based-routing/ SEMOSS-envoy-$p/
  sed -i.bak "s|<path>|$p|g" SEMOSS-envoy-$p/*/*.yaml
done
# Then edit each copy: metadata.namespace (semoss-a / semoss-b), the parentRefs
# namespace, hostnames, and delete the *.bak files before applying
kubectl apply -f SEMOSS-envoy-team-a/01-httproutes/ -f SEMOSS-envoy-team-a/02-backendtrafficpolicies/
kubectl apply -f SEMOSS-envoy-team-b/01-httproutes/ -f SEMOSS-envoy-team-b/02-backendtrafficpolicies/
```

To remove an instance, delete its three resources by name (`kubectl delete httproute,httproutefilter,backendtrafficpolicy -n <namespace> <names>`). The other instances and the Gateway are not affected.

The Gateway-wide `EnvoyExtensionPolicy` in `infrastructure/04-envoyextensionpolicies/` rewrites the `Path` of cookies that SEMOSS sets (for example a context path) to `/`, so the browser sends them back through the prefix. It applies to every instance on the Gateway.

### Key Configuration Points

When customizing the examples for your environment:

- HTTPRoute - Update spec.parentRefs to reference your Gateway, set your path matching rules and your `hostnames`
- HTTPRoute backendRefs - The SEMOSS `Service` must be in the HTTPRoute's namespace; a different namespace needs a `ReferenceGrant`. Remove any `namespace:` value that does not match where `semoss-service` runs
- BackendTrafficPolicy - Update spec.targetRef to reference your HTTPRoute. Only one BackendTrafficPolicy can target an HTTPRoute
- Timeouts - see the request timeout note in [step 5](#5-configure-the-gateway)
- Namespace - All resources should be in your SEMOSS namespace

## 7. Verify end to end

Check that Envoy Gateway accepted everything:

```bash
kubectl get httproute,backendtrafficpolicy,clienttrafficpolicy -n semoss
kubectl get httproute -n semoss -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.status.parents[0].conditions[?(@.type=="Accepted")].status}{"\n"}{end}'
```

Every route should print `True`. Then test through the load balancer (replace the host and address; `--resolve` lets you test before DNS is changed). The expected results below follow from the manifests:

```bash
HOST=<host>; LB=<load-balancer-address>

# HTTP redirects to HTTPS (HTTP + HTTPS Gateway): 301, location: https://<host>/
curl -sI --resolve $HOST:80:$LB http://$HOST/

# HSTS header present (HTTP + HTTPS Gateway)
curl -skI --resolve $HOST:443:$LB https://$HOST/ | grep -i strict-transport-security

# root-path routing: 302, location: /SemossWeb/packages/client/dist/
curl -skI --resolve $HOST:443:$LB https://$HOST/

# path-based routing (replace team-a with your <path>)
curl -skI --resolve $HOST:443:$LB https://$HOST/team-a              # 302, location: /team-a/SemossWeb/packages/client/dist/
curl -skI --resolve $HOST:443:$LB https://$HOST/team-a/SemossWeb    # 302, location: /team-a/SemossWeb/packages/client/dist
```

A request to `/team-a/<anything else>` reaches SEMOSS as `/<anything else>` with `X-Forwarded-Prefix: /team-a`. For the HTTP-only Gateway use `http://` and port 80 and skip the redirect and HSTS checks. Finally, open the SEMOSS URL in a browser, log in, and run a long request such as a streaming chat to confirm the timeouts and sticky session behave.

## Troubleshooting

Gateway stuck in Pending:

```bash
kubectl describe gateway semoss-envoy-gateway -n semoss
```

Common causes: no `GatewayClass` named `envoy` (step 4), the controller is not running (step 3), the TLS secret `semoss-tls-cert` is missing (HTTPS listener), or the cloud load balancer annotations are rejected (check the events on the proxy `Service` in `envoy-gateway-system`).

HTTPRoute not routing traffic:

```bash
kubectl describe httproute <route-name> -n <namespace>
```

Check Envoy proxy logs:

```bash
kubectl logs -n envoy-gateway-system -l gateway.envoyproxy.io/owning-gateway-name=semoss-envoy-gateway
```

Check the controller logs:

```bash
kubectl logs -n envoy-gateway-system deployment/envoy-gateway
```

Routes and policies:

- Route not attached or always 404: check the `Accepted` and `ResolvedRefs` conditions. A route in another namespace needs `namespace:` in `parentRefs` and a listener with `allowedRoutes.namespaces.from: All`. `BackendNotFound` means `semoss-service` is not in the route's namespace.
- `Unable to target HTTPRoute ..., another BackendTrafficPolicy has already attached to it`: only one `BackendTrafficPolicy` can target a route; keep one per `HTTPRoute`.
- Redirects drop the `/<path>` prefix: the `Exact /<path>/SemossWeb` rule is missing or the `<path>` placeholders were not all replaced.
- Prefix is not stripped: check that the `HTTPRouteFilter` name in the route matches the filter, and that `enableEnvoyHeaders: true` is set in the `ClientTrafficPolicy`.
- Long requests cut off after 15 seconds: set `timeout.http.requestTimeout` (see [step 5](#5-configure-the-gateway)).
- A policy shows not accepted: `kubectl describe` it and read the `Accepted` message; the usual cause is a `targetRef` name that does not match, or a policy in a different namespace than its target.

## Removing everything

Delete in reverse order. Deleting the Gateway also deletes the cloud load balancer and its address.

```bash
# Routes and route policies (for each instance)
kubectl delete -f SEMOSS-envoy/01-httproutes/ -f SEMOSS-envoy/02-backendtrafficpolicies/

# Gateway policies, Gateway, redirect route, GatewayClass
kubectl delete -f infrastructure/04-envoyextensionpolicies/ -f infrastructure/03-clienttrafficpolicies/
kubectl delete -f infrastructure/02-gateway-https-listener/02-httproutes/ -f infrastructure/02-gateway-https-listener/01-gateway/   # or 02-gateway-http-listener/
kubectl delete -f infrastructure/01-gateway-class/

# Controller
helm uninstall eg -n envoy-gateway-system
```

Remove the CRDs last, and only if nothing else on the cluster uses Gateway API or Envoy Gateway; deleting a CRD deletes every resource of that kind.

## Additional Resources

- [Envoy Gateway Documentation](https://gateway.envoyproxy.io/docs/)
- [Kubernetes Gateway API](https://gateway-api.sigs.k8s.io/)
- [Envoy Gateway Releases](https://github.com/envoyproxy/gateway/releases)
- [Kubernetes Gateway Releases](https://github.com/kubernetes-sigs/gateway-api/releases)
