# GitOps Cluster Services

Production-ready, minimal Kubernetes cluster infrastructure module using Helmfile + ArgoCD.

## Overview

This repository deploys essential cluster-wide platform services on any Kubernetes cluster using **Helmfile** as a reusable module:

- **Observability**: Choose between **Datadog Agent** or **Grafana Cloud Alloy** for metrics, logs, and traces collection
- **Networking**: Cloudflare Tunnel for secure ingress without public IPs
- **GitOps**: ArgoCD with Helmfile plugin for declarative infrastructure
- **Minimal**: Only 4 essential releases; no forced dependencies

### Observability Options

You can choose your observability platform:
- **Datadog** (default): Full-stack monitoring with APM, profiling, security, and advanced analytics
- **Grafana Cloud**: Lightweight metrics/logs/traces collection using Grafana Alloy

## Module Usage

This repository is designed as a **reusable GitOps module** that can be:

1. **Used directly**: Clone and deploy to your clusters
2. **Referenced as a git submodule**: Embed in your infrastructure repo
3. **Called from ArgoCD**: Deploy via GitOps ApplicationSet for multi-environment management

### How It Works

Each environment (dev, staging, prod) gets its own cluster with:
- Same Helm charts and configurations
- Different environment variables and secrets
- Automatic deployments via ArgoCD
- Declarative infrastructure-as-code

## Quick Start

### Prerequisites

- Kubernetes cluster (1.24+)
- `kubectl`, `helm` (3.12+), `helmfile` (0.144+)
- GitHub personal access token
- Cloudflare account with API token and account ID

**Choose One Observability Platform:**
- **Datadog**: Datadog organization with API key
- **Grafana Cloud**: Grafana Cloud account with regional endpoints and API token

### Deploy

This is a reusable module — set environment variables and deploy to any Kubernetes cluster:

```bash
# Set cluster configuration
export CLUSTER_NAME="dev"                              # Cluster identifier
export CLUSTER_DOMAIN="example.com"                    # Domain for services

# Set required secrets
export CLOUDFLARE_TOKEN="xxxx..."                      # Cloudflare API token
export CLOUDFLARE_ACCOUNT_ID="xxxx..."                 # Cloudflare account ID
export ARGOCD_ADMIN_PASSWORD_HASH="$2a$10$..."         # bcrypt hash

# Optional
export CLOUDFLARED_REPLICAS="1"                        # (default: 1)

# CHOOSE ONE: Datadog OR Grafana Cloud

# Option A: Deploy with Datadog (DEFAULT)
export DATADOG_API_KEY="xxxx..."                       # Datadog API key
export DATADOG_SITE="datadoghq.com"                    # or datadoghq.eu for EU
export DATADOG_APM_ENABLED="true"                      # Enable APM instrumentation
export DATADOG_RUM_ENABLED="false"                     # Optional: RUM for browser monitoring

# Option B: Deploy with Grafana Cloud (ALTERNATIVE)
# export GRAFANA_CLOUD_TOKEN="xxx"
# export GRAFANA_CLOUD_PROM_URL="https://prometheus-prod-43-prod-ap-south-1.grafana.net/api/prom/push"
# export GRAFANA_CLOUD_PROM_USER="123456"
# export GRAFANA_CLOUD_LOKI_URL="https://logs-prod-028.grafana.net/loki/api/v1/push"
# export GRAFANA_CLOUD_LOKI_USER="123456"
# export GRAFANA_CLOUD_TEMPO_URL="tempo-prod-19-prod-ap-south-1.grafana.net:443"
# export GRAFANA_CLOUD_TEMPO_USER="123456"

# Preview
helmfile template | head -100

# Deploy
helmfile sync
```

**To Switch Between Observability Platforms:**

Edit `helmfile.yaml.gotmpl` and toggle the observability releases:

```yaml
# For Datadog (uncomment):
- path: releases/datadog.yaml.gotmpl

# For Grafana Cloud (uncomment instead):
# - path: releases/observability.yaml.gotmpl
```

Then re-run `helmfile sync`.

## Environment-Specific Deployment

**Same code, different environments.** Deploy this module to your dev, staging, and production clusters with environment-specific variables.

### Directory Structure (In Your Infrastructure Repo)

```
infrastructure/
├── envs/
│   ├── dev/
│   │   ├── helmfile.yaml          # References cluster-services module
│   │   └── values.yaml            # Dev-specific values
│   ├── staging/
│   │   ├── helmfile.yaml          # References cluster-services module
│   │   └── values.yaml            # Staging-specific values
│   └── prod/
│       ├── helmfile.yaml          # References cluster-services module
│       └── values.yaml            # Prod-specific values
└── cluster-services/              # Git submodule of this repo
    └── releases/                  # Shared Helm charts
```

### Environment-Specific Values

**Dev (`envs/dev/values.yaml`):**
```yaml
clusterName: dev
clusterDomain: dev.example.com
cloudflared:
  replicaCount: 1
datadog:
  apiKey: "dev-api-key"
  site: "datadoghq.com"
  apmEnabled: true
```

**Staging (`envs/staging/values.yaml`):**
```yaml
clusterName: staging
clusterDomain: staging.example.com
cloudflared:
  replicaCount: 2
datadog:
  apiKey: "staging-api-key"
  site: "datadoghq.com"
  apmEnabled: true
```

**Production (`envs/prod/values.yaml`):**
```yaml
clusterName: prod
clusterDomain: example.com
cloudflared:
  replicaCount: 3
datadog:
  apiKey: "prod-api-key"
  site: "datadoghq.com"
  apmEnabled: true
```

### Deploy to All Environments

```bash
# Dev environment
cd envs/dev
helmfile sync

# Staging environment
cd ../staging
helmfile sync

# Production environment
cd ../prod
helmfile sync
```

### Deploy with Datadog (Recommended)

```bash
# Shared secrets (store in Vault or Secrets Manager)
export CLOUDFLARE_TOKEN="xxx"
export CLOUDFLARE_ACCOUNT_ID="xxx"
export ARGOCD_ADMIN_PASSWORD_HASH="$2a$10$..."
export DATADOG_API_KEY="env-specific-key"
export DATADOG_SITE="datadoghq.com"

# Dev
export CLUSTER_NAME="dev" CLUSTER_DOMAIN="dev.example.com" CLOUDFLARED_REPLICAS="1"
helmfile -f cluster-services/helmfile.yaml.gotmpl sync

# Staging
export CLUSTER_NAME="staging" CLUSTER_DOMAIN="staging.example.com" CLOUDFLARED_REPLICAS="2"
helmfile -f cluster-services/helmfile.yaml.gotmpl sync

# Production
export CLUSTER_NAME="prod" CLUSTER_DOMAIN="example.com" CLOUDFLARED_REPLICAS="3"
helmfile -f cluster-services/helmfile.yaml.gotmpl sync
```

### Deploy with Grafana Cloud (Alternative)

```bash
# Shared secrets
export CLOUDFLARE_TOKEN="xxx"
export CLOUDFLARE_ACCOUNT_ID="xxx"
export ARGOCD_ADMIN_PASSWORD_HASH="$2a$10$..."
export GRAFANA_CLOUD_TOKEN="xxx"

# Dev
export CLUSTER_NAME="dev" CLUSTER_DOMAIN="dev.example.com" CLOUDFLARED_REPLICAS="1"
export GRAFANA_CLOUD_PROM_URL="https://prometheus-prod-xx-prod-us-east-1.grafana.net/api/prom/push"
export GRAFANA_CLOUD_PROM_USER="123456"
export GRAFANA_CLOUD_LOKI_URL="https://logs-prod-xx.grafana.net/loki/api/v1/push"
export GRAFANA_CLOUD_LOKI_USER="123456"
export GRAFANA_CLOUD_TEMPO_URL="tempo-prod-xx-prod-us-east-1.grafana.net:443"
export GRAFANA_CLOUD_TEMPO_USER="123456"
helmfile -f cluster-services/helmfile.yaml.gotmpl sync

# Staging & Prod (with their own Grafana Cloud URLs)
# ... (repeat with environment-specific URLs)
```

## Architecture

### Minimal Stack (4 Releases)

**With Datadog (Default):**
```
helmfile.yaml                    
├── releases/namespaces.yaml      → Create monitoring/datadog namespaces
├── releases/datadog.yaml         → Datadog Agent + Cluster Agent
├── releases/networking.yaml      → Cloudflare Tunnel controller
└── releases/argocd.yaml          → ArgoCD deployment
```

**With Grafana Cloud (Alternative):**
```
helmfile.yaml                    
├── releases/namespaces.yaml      → Create monitoring namespace
├── releases/observability.yaml   → Grafana Cloud Alloy agent
├── releases/networking.yaml      → Cloudflare Tunnel controller
└── releases/argocd.yaml          → ArgoCD deployment
```

### Helm Repositories

| Repo | Purpose | Used By |
|------|---------|---------|
| `argoproj` | ArgoCD | Both |
| `datadog` | Datadog Operator | Datadog only |
| `grafana` | Grafana Alloy | Grafana Cloud only |
| `strrl.dev` | Cloudflare Tunnel | Both |

### Data Flow (Datadog)

```
Kubernetes Cluster
    ↓
Datadog Agent (DaemonSet) + Cluster Agent
    ├── Scrapes metrics → Datadog
    ├── Collects logs → Datadog
    ├── Receives traces (OTLP) → Datadog
    ├── APM instrumentation → Datadog
    ├── Security events → Datadog
    └── Infrastructure monitoring → Datadog
    ↓
Cloudflare Tunnel
    └── Routes ingress traffic securely
    ↓
ArgoCD
    └── Manages all deployments declaratively
```

### Data Flow (Grafana Cloud)

```
Kubernetes Cluster
    ↓
Grafana Alloy Agent (DaemonSet)
    ├── Scrapes metrics → Grafana Cloud Prometheus
    ├── Collects logs → Grafana Cloud Loki
    └── Receives traces → Grafana Cloud Tempo
    ↓
Cloudflare Tunnel
    └── Routes ingress traffic securely
    ↓
ArgoCD
    └── Manages all deployments declaratively
```

## Components

### 🔍 Observability

#### Datadog (`releases/datadog.yaml.gotmpl`)

**Full-stack monitoring platform with advanced analytics and security**

Deployed via Datadog Operator with:
- **Agent (DaemonSet)**: Runs on every node for metrics, logs, traces collection
- **Cluster Agent**: Cluster-level monitoring and orchestration
- **Cluster Checks**: Run checks across the cluster
- **Orchestrator Explorer**: Kubernetes resource tracking
- **APM Instrumentation**: Auto-inject tracing libraries (Java, Python, JS, PHP, .NET, Ruby, Go, Rust)
- **Log Collection**: Automatic log collection from all containers
- **OpenTelemetry Collector**: Accept OTLP traces on ports 4317 (gRPC) and 4318 (HTTP)
- **Security Features**:
  - Application Security Management (ASM) - threat detection
  - Cloud Workload Security (CWS) - runtime threat detection
  - Cloud Security Posture Management (CSPM) - compliance scanning
  - Software Bill of Materials (SBOM) - vulnerability scanning
- **Network Monitoring**:
  - Universal Service Monitoring (USM) - automatic service dependencies
  - Network Performance Monitoring (NPM) - network traffic analysis
- **Resource Optimization**: Workload autoscaling capabilities

**Resource Usage:**
- Agent: 200m CPU request, 256Mi memory request (limits: 500m/512Mi)
- Cluster Agent: 100m CPU request, 128Mi memory request (limits: 250m/256Mi)

**Recommended For:** Organizations needing comprehensive security, profiling, and advanced analytics.

#### Grafana Cloud Alloy (`releases/observability.yaml.gotmpl`)

**Lightweight metrics/logs/traces collection agent**

- Discovers and scrapes all Kubernetes pods, nodes, services, and Cloudflare Tunnel endpoints
- Collects container logs via log file reading
- Receives OTLP traces on ports 4317 (gRPC) and 4318 (HTTP)
- Pushes metrics, logs, and traces to Grafana Cloud

**Scraping Configuration:**
- kubernetes-pods: 30s interval
- kubernetes-nodes: 30s interval
- kubernetes-services: 30s interval
- cloudflare-tunnel: Tunnel metrics monitoring

**Resource Usage:**
- 200m CPU request, 256Mi memory request (limits: 500m/512Mi)

**Recommended For:** Organizations preferring lightweight agents and open observability stack with Grafana ecosystem.

### 🌐 Cloudflare Tunnel (`networking.yaml`)

**Secure ingress without public IPs**

- Establishes outbound-only tunnel to Cloudflare
- Routes all ingress through Cloudflare
- No TLS management needed (handled by Cloudflare)
- Configurable cloudflared replicas for HA

### 🔑 ArgoCD (`argocd.yaml`)

**GitOps continuous deployment**

- Monitors GitHub repository for changes
- Uses Helmfile plugin for rendering
- Auto-syncs to cluster
- Self-heals drift
- Web UI for visibility and manual operations

### 📦 Namespaces (`namespaces.yaml`)

Creates required namespaces:
- `argo-cd` (ArgoCD)
- `monitoring` (Alloy, metrics)
- `cloudflare` (Cloudflare Tunnel)

## Environment Variables

### Common (Required for All)

| Variable | Purpose |
|----------|---------|
| `CLUSTER_NAME` | Unique cluster ID (dev, staging, prod) |
| `CLUSTER_DOMAIN` | Domain for services |
| `CLOUDFLARE_TOKEN` | Cloudflare API token |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare account ID |
| `ARGOCD_ADMIN_PASSWORD_HASH` | bcrypt hash of ArgoCD password |

### Datadog Only (If using Datadog)

| Variable | Purpose |
|----------|---------|
| `DATADOG_API_KEY` | Datadog organization API key |
| `DATADOG_SITE` | Datadog site (default: datadoghq.com, or datadoghq.eu for EU) |
| `DATADOG_APM_ENABLED` | Enable APM instrumentation (default: true) |
| `DATADOG_RUM_ENABLED` | Enable Real User Monitoring (default: false) |
| `DATADOG_RUM_APPLICATION_ID` | Optional: RUM application ID |
| `DATADOG_RUM_CLIENT_TOKEN` | Optional: RUM client token |
| `DATADOG_RUM_REMOTE_CONFIG_ID` | Optional: RUM remote config ID |

### Grafana Cloud Only (If using Grafana Cloud)

| Variable | Purpose |
|----------|---------|
| `GRAFANA_CLOUD_TOKEN` | Grafana Cloud API token |
| `GRAFANA_CLOUD_PROM_URL` | Prometheus remote write URL |
| `GRAFANA_CLOUD_PROM_USER` | Prometheus username |
| `GRAFANA_CLOUD_LOKI_URL` | Loki push URL |
| `GRAFANA_CLOUD_LOKI_USER` | Loki username |
| `GRAFANA_CLOUD_TEMPO_URL` | Tempo endpoint |
| `GRAFANA_CLOUD_TEMPO_USER` | Tempo username |

### Optional

| Variable | Purpose | Default |
|----------|---------|---------|
| `CLOUDFLARED_REPLICAS` | Cloudflare Tunnel replicas | 1 |

### Generate ArgoCD Password Hash

```bash
# Option 1: htpasswd
htpasswd -B -c temp.txt admin
cat temp.txt | awk -F: '{print $2}'

# Option 2: Python
python3 -c "import crypt; print(crypt.crypt('yourpassword', crypt.METHOD_BLOWFISH))"
```

## Usage

### Validate Helmfile

```bash
# Check required env vars
echo "CLUSTER_NAME=$CLUSTER_NAME CLUSTER_DOMAIN=$CLUSTER_DOMAIN"

# Render manifests
helmfile template | head -50

# Validate with kubeconform
helmfile template | kubeconform -strict

# Lint YAML
yamllint releases/*.yaml.gotmpl
```

### Deploy

```bash
# Set all environment variables first (see Quick Start)

# Preview
helmfile diff

# Deploy
helmfile sync

# Check status
kubectl get pods -A
kubectl get ingress -A
```

### Monitor

**Check Cluster Components:**
```bash
# View all cluster services
kubectl get pods -A

# Check ArgoCD
kubectl get pods -n argo-cd
kubectl get pods -n cloudflare
```

**For Datadog:**
```bash
# Check Datadog Agent pods
kubectl get pods -n datadog

# View Datadog Agent logs
kubectl logs -n datadog -l app=datadog-agent -f

# View Cluster Agent logs
kubectl logs -n datadog -l app=datadog-cluster-agent -f

# Access Datadog dashboard
# https://app.datadoghq.com (or datadoghq.eu)
```

**For Grafana Cloud:**
```bash
# Check Grafana Alloy pods
kubectl get pods -n monitoring

# View Alloy logs
kubectl logs -n monitoring ds/grafana-alloy -c alloy -f

# Check metrics in Grafana Cloud
# Dashboard: https://your-instance.grafana.net/d/kubernetes
```

**ArgoCD UI:**
```bash
# Access ArgoCD
kubectl port-forward -n argo-cd svc/argo-cd-server 8080:443
# https://localhost:8080 (password from ARGOCD_ADMIN_PASSWORD_HASH)
```

## Deployment Examples

### Deploy to Multiple Orgs/Teams

Each team can use cluster-services with their own configuration:

**Using Datadog:**
```bash
# Team A (US Datadog instance)
export DATADOG_SITE="datadoghq.com"
export DATADOG_API_KEY="team-a-key"
helmfile sync

# Team B (EU Datadog instance)
export DATADOG_SITE="datadoghq.eu"
export DATADOG_API_KEY="team-b-key"
helmfile sync
```

**Using Grafana Cloud:**
```bash
# Team A (Grafana Cloud instance in US)
export GRAFANA_CLOUD_PROM_URL="https://prometheus-prod-43-prod-us-central1.grafana.net/api/prom/push"
helmfile sync

# Team B (Grafana Cloud instance in EU)
export GRAFANA_CLOUD_PROM_URL="https://prometheus-prod-55-prod-eu-west-1.grafana.net/api/prom/push"
helmfile sync
```

### Deploy with ArgoCD (Recommended)

```bash
# Create ArgoCD application pointing to this repo
kubectl apply -f - <<'EOF'
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: cluster-services
  namespace: argo-cd
spec:
  project: default
  source:
    repoURL: https://github.com/your-org/gitops-cluster-services.git
    targetRevision: main
    path: .
    plugin:
      name: helmfile
  destination:
    server: https://kubernetes.default.svc
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
EOF
```

## Using as a Module in Your Infrastructure Repo

### Option 1: Git Submodule

Add this repo as a git submodule in your infrastructure repository:

```bash
# Add as submodule
git submodule add https://github.com/your-org/gitops-cluster-services.git cluster-services

# Update submodule
git submodule update --init --recursive

# In your helmfile, reference the module:
helmfiles:
  - path: cluster-services/releases/*.yaml.gotmpl
    values:
      - {{ .Values | toYaml | nindent 8 }}
```

### Option 2: Direct Git Reference

Use Helmfile's git reference capability:

```yaml
helmfiles:
  - path: git::https://github.com/your-org/gitops-cluster-services.git@raw?ref=main//releases/*.yaml.gotmpl
    values:
      - {{ .Values | toYaml | nindent 8 }}
```

### Option 3: ArgoCD ApplicationSet for Multi-Environment

Deploy to multiple environments with ArgoCD ApplicationSet:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: cluster-services
  namespace: argocd
spec:
  generators:
    - list:
        elements:
          - name: dev
            domain: dev.example.com
            datadog_site: datadoghq.com
            replicas: "1"
          - name: staging
            domain: staging.example.com
            datadog_site: datadoghq.com
            replicas: "2"
          - name: prod
            domain: example.com
            datadog_site: datadoghq.com
            replicas: "3"
  template:
    metadata:
      name: cluster-services-{{ name }}
    spec:
      project: default
      source:
        repoURL: https://github.com/your-org/gitops-cluster-services.git
        targetRevision: main
        path: .
        plugin:
          name: helmfile
        helm:
          parameters:
            - name: clusterName
              value: "{{ name }}"
            - name: clusterDomain
              value: "{{ domain }}"
            - name: cloudflared.replicaCount
              value: "{{ replicas }}"
      destination:
        server: https://kubernetes.default.svc
        name: "{{ name }}-cluster"
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

## Switching Observability Platforms

To change between Datadog and Grafana Cloud:

1. **Edit `helmfile.yaml.gotmpl`:**

```yaml
# To use Datadog (uncomment):
- path: releases/datadog.yaml.gotmpl
  values:
    - {{ .Values | toYaml | nindent 8 }}

# To use Grafana Cloud (uncomment instead):
# - path: releases/observability.yaml.gotmpl
#   values:
#     - {{ .Values | toYaml | nindent 8 }}
```

2. **Set appropriate environment variables** for your chosen platform

3. **Deploy:**
```bash
# Remove old observability platform
helmfile delete --selector observability  # or datadog

# Deploy new platform
helmfile sync
```

4. **Verify deployment:**
```bash
# Check if old observability platform is removed
kubectl get pods -n datadog    # Should be empty if switching away from Datadog
kubectl get pods -n monitoring # Should be empty if switching away from Grafana Cloud

# Check new platform is running
kubectl get pods -n <new-platform-namespace>
```

## Customization

### Add New Release

1. Create `releases/myservice.yaml.gotmpl`
2. Add to `helmfile.yaml` helmfiles section
3. Commit and push
4. ArgoCD deploys automatically

### Update Chart Versions

Edit release version in `releases/*.yaml.gotmpl` and push. ArgoCD syncs automatically.

### Override Values per Environment

Extend `helmfile.yaml` environments section:

```yaml
environments:
  prod:
    values:
      - clusterName: prod
        cloudflared:
          replicaCount: 3
```

## Troubleshooting

### Datadog Agent not collecting metrics

```bash
# Check pod status
kubectl get pods -n datadog

# View Agent logs
kubectl logs -n datadog -l app=datadog-agent -c agent -f

# Check Cluster Agent status
kubectl logs -n datadog -l app=datadog-cluster-agent -f

# Verify Agent startup completed
kubectl describe pod -n datadog -l app=datadog-agent | grep -A 5 "Events:"

# Check if API key secret exists
kubectl get secret -n datadog datadog-secret
kubectl get secret -n datadog datadog-secret -o yaml | grep -i "api-key"

# Verify network connectivity to Datadog
kubectl exec -it -n datadog <agent-pod> -- \
  curl -v "https://api.datadoghq.com/api/v1/validate" -H "DD-API-KEY: $DATADOG_API_KEY"
```

### Grafana Cloud Alloy not collecting metrics

```bash
# Check pod status
kubectl get pods -n monitoring

# View logs
kubectl logs -n monitoring -l app=alloy

# Check configuration
kubectl get configmap -n monitoring alloy-config -o yaml

# Verify network connectivity to Grafana Cloud
kubectl exec -it -n monitoring <pod-name> -- \
  curl -v https://prometheus-prod-43-prod-ap-south-1.grafana.net/api/prom/push
```

### ArgoCD not syncing

```bash
# Check ArgoCD status
kubectl get application -n argo-cd

# View ArgoCD logs
kubectl logs -n argo-cd -l app.kubernetes.io/name=argocd-application-controller -f

# Check if Helmfile plugin is working
kubectl get configmap -n argo-cd argocd-cmp-plugins -o yaml
```

### Cloudflare Tunnel not routing

```bash
# Check cloudflared status
kubectl get pods -n cloudflare

# View tunnel logs
kubectl logs -n cloudflare -l app=cloudflare-tunnel-ingress-controller -f

# Verify DNS in Cloudflare dashboard
```

## Repository Structure

```
cluster-services/
├── helmfile.yaml.gotmpl           # Main orchestration (choose observability platform)
├── releases/                       # Helm releases
│   ├── namespaces.yaml.gotmpl     # Kubernetes namespaces
│   ├── datadog.yaml.gotmpl        # Datadog Agent + Cluster Agent (DEFAULT)
│   ├── observability.yaml.gotmpl  # Grafana Cloud Alloy (ALTERNATIVE)
│   ├── networking.yaml.gotmpl     # Cloudflare Tunnel controller
│   └── argocd.yaml.gotmpl         # ArgoCD deployment
├── docs/                          # Documentation
├── README.md                       # This file
└── .gitignore
```

**Note:** Only one observability platform (Datadog or Grafana Cloud) can be active at a time. 
Toggle them in `helmfile.yaml.gotmpl` by uncommenting the desired observability release.

## Best Practices

### Multi-Environment Deployments

- **Environment-specific secrets**: Use different tokens/credentials per environment
  - Dev: Lower security requirements, faster iteration
  - Staging: Mirror production setup for validation
  - Prod: Enhanced security, HA configuration
  
- **Helm values**: Override via environment variables, not git
  - `CLUSTER_NAME`: Unique identifier per environment
  - `CLOUDFLARED_REPLICAS`: 1 for dev, 2 for staging, 3+ for prod
  - Platform-specific credentials: Store securely in Vault/Secrets Manager

- **GitOps workflow**: Use ArgoCD for automatic deployments
  - Each environment has its own ArgoCD instance or namespace
  - ApplicationSet generators for scalable multi-environment management
  - Auto-sync enabled to self-heal cluster state

- **Multi-team**: Each team can deploy independently with their config
  - Separate GitHub repos for infrastructure
  - Each team references this module with their own variables
  - Isolated namespaces per team (monitoring, datadog, etc.)

- **IaC**: Version all infrastructure changes in git
  - Pin specific chart versions for reproducibility
  - Tag releases in this repo for production deployments
  - Use branch protection rules for production changes

### Module Maintenance

- Keep this repo lightweight and focused on cluster foundations
- Version releases for stability (e.g., v1.0.0, v1.1.0)
- Document breaking changes in CHANGELOG
- Test changes in dev environment first
- Use semantic versioning for submodule updates

## License

MIT

## Support

For issues and questions, use GitHub issues or contact: draju1980
