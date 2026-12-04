# Envoy Gateway Deployment Template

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
- Load balancer forwards to Envoy Gateway service
- Envoy proxies apply policies (ClientTrafficPolicy, BackendTrafficPolicy, EnvoyExtensionPolicy)
- HTTPRoutes determine which application receives the request
- Traffic routes to SEMOSS service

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
├── http                        # Single app at root path (/) exposed using an HTTP LoadBalancer
│   └── root-path-routing/          # Single app at root path (/)
│   │   ├── 01-httproutes              # HTTP routes
│   │   └── 02-backendtrafficpolicies  # Session Affinity and Proxy timeout
│   └── path-based-routing/         # Multiple apps with path prefixes (/api, /web) using an HTTP LoadBalancer
│       ├── 01-httproutes              # HTTP routes
│       └── 02-backendtrafficpolicies  # Session Affinity and Proxy timeout
└── https                       # Single app at root path (/)
    └── root-path-routing/          # Single app at root path (/) using an HTTPS LoadBalancer
    │   ├── 01-httproutes              # HTTP redirects
    │   └── 02-backendtrafficpolicies  # Session Affinity and Proxy timeout
    └── path-based-routing/         # Multiple apps with path prefixes (/api, /web) using an HTTPS LoadBalancer
        ├── 01-httproutes              # HTTP redirects
        └── 02-backendtrafficpolicies  # Session Affinity and Proxy timeout

```

## How to use

- Deploy infrastructure/ and choose if you need to have an HTTP or HTTPS listener (Can be a single deployment per cluster)
- Copy the matching example from examples/: `http` or `https` (the listener you chose), then `root-path-routing/` or `path-based-routing/`
- Customize the copied resources for your SEMOSS deployment.

## Before you start

- A Kubernetes cluster with a cloud load balancer integration (for example the AWS Load Balancer Controller, or the cloud provider's built-in one)
- `kubectl` and Helm 3
- The `semoss` namespace (see [`namespace.yml`](../namespace.yml)) and the SEMOSS `Service` (`semoss-service`, port 8080) from the main [deployment guide](../README.md)
- For the HTTPS listener: a `kubernetes.io/tls` Secret named `semoss-tls-cert` in the same namespace as the `Gateway` (or change `certificateRefs` in the Gateway manifest)

## Prerequisites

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

> **Note:** Latest gateway-api CRD API list and release version can be found on the [project's](https://github.com/kubernetes-sigs/gateway-api) repository.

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

## Installation

Install Envoy Gateway Controller using Helm:

```bash
helm install eg oci://docker.io/envoyproxy/gateway-helm \
  --version v1.6.2 \
  -n envoy-gateway-system \
  --create-namespace \
  --skip-crds
```

## What's Deployed?

After installation, the following Envoy Gateway components are deployed to the envoy-gateway-system namespace:

**✅ Installed:**

- Envoy Gateway controller (control plane)
- Gateway API support

**❌ Not Installed:**

- GatewayClass resource
- Gateway instances (created when you deploy a Gateway resource)
- Monitoring/telemetry addons

## Deploy Infrastructure Resources

Deploy in order. Choose **one** Gateway: HTTP only, or HTTP + HTTPS.

```Bash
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

The Gateway is named `semoss-envoy-gateway` in the `semoss` namespace. Add your cloud provider's load balancer annotations (internal or external, security groups, ...) under `spec.infrastructure.annotations` in the Gateway manifest. Wait for the Gateway to get an external address:

```Bash
kubectl get gateway semoss-envoy-gateway -n semoss -w
```

Point your DNS record at that address. This is also the value for the `INGRESS_DNS` placeholder mentioned in the **REDIRECT** key value of the [main guide](../README.md).

**Deploy Your Application Routes**
Choose the appropriate pattern:
For a single application at the root path (use `examples/http` instead of `examples/https` if you deployed the HTTP-only Gateway):

```Bash
cp -r examples/https/root-path-routing/ SEMOSS-envoy/
# Edit the files in SEMOSS-envoy/ to match your deployment
kubectl apply -f SEMOSS-envoy/01-httproutes/
kubectl apply -f SEMOSS-envoy/02-backendtrafficpolicies/
```

For multiple applications with path-based routing:

```Bash
cp -r examples/https/path-based-routing/ SEMOSS-envoy/
# Edit the files in SEMOSS-envoy/ to match your deployment (replace <path>)
kubectl apply -f SEMOSS-envoy/01-httproutes/
kubectl apply -f SEMOSS-envoy/02-backendtrafficpolicies/
```

Verify that the routes and policies were accepted:

```Bash
kubectl get httproute,backendtrafficpolicy,clienttrafficpolicy -n semoss
kubectl get httproute -n semoss -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.status.parents[0].conditions[?(@.type=="Accepted")].status}{"\n"}{end}'
```

### Key Configuration Points

When customizing the examples for your environment:

- HTTPRoute - Update spec.parentRefs to reference your Gateway, set your path matching rules and your `hostnames`
- HTTPRoute backendRefs - The SEMOSS `Service` must be in the HTTPRoute's namespace; a different namespace needs a `ReferenceGrant`. Remove any `namespace:` value that does not match where `semoss-service` runs
- BackendTrafficPolicy - Update spec.targetRef to reference your HTTPRoute. Only one BackendTrafficPolicy can target an HTTPRoute
- Timeouts - Envoy's default request timeout is 15 seconds per route. For long-running requests (for example streaming responses) set `timeout.http.requestTimeout` in the BackendTrafficPolicy, or `timeouts.request` on the HTTPRoute rule
- Namespace - All resources should be in your SEMOSS namespace

### Troubleshooting

Gateway stuck in Pending:

```Bash
kubectl describe gateway <gateway-name> -n <namespace>
```

HTTPRoute not routing traffic:

```Bash
kubectl describe httproute <route-name> -n <namespace>
```

Check Envoy proxy logs:

```Bash
kubectl logs -n envoy-gateway-system -l gateway.envoyproxy.io/owning-gateway-name=<gateway-name>
```

### Additional Resources

- [Envoy Gateway Documentation](https://gateway.envoyproxy.io/docs/)
- [Kubernetes Gateway API](https://gateway-api.sigs.k8s.io/)
- [Envoy Gateway Releases](https://github.com/envoyproxy/gateway/releases)
- [Kubernetes Gateway Releases](https://github.com/kubernetes-sigs/gateway-api/releases)