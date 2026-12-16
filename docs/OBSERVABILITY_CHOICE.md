# Observability Solution Options

This repository provides flexible observability monitoring. You can choose between **Datadog** and **Grafana Cloud** based on your requirements, or use both simultaneously.

## Quick Comparison

| Feature | Datadog | Grafana Cloud |
|---------|---------|---------------|
| **Metrics** | ✅ Full Kubernetes metrics | ✅ Prometheus-based |
| **Logs** | ✅ Container logs, APM logs | ✅ Loki-based log aggregation |
| **Traces (APM)** | ✅ Full APM with library injection | ⚠️ Limited (via Tempo) |
| **Security** | ✅ ASM, CWS, CSPM, SBOM | ⚠️ Manual monitoring |
| **Cost** | 💰 Usage-based, can be high | 💰 More predictable |
| **Setup** | 📦 Operator-based (simpler) | 📦 Alloy agent (flexible) |
| **Library Injection** | ✅ Automatic APM instrumentation | ❌ Manual instrumentation |

## Setup Comparison

### Datadog Setup
```bash
# 1. Store API key in Vault
vault kv put gitops/dev/datadog apiKey="your-api-key"

# 2. Deploy
helmfile -l release=datadog sync

# 3. All features enabled by default
#    - Metrics, logs, traces, security scanning, etc.
```

**Pros:**
- Single operator manages entire stack
- Automatic APM library injection
- Built-in security features (ASM, CWS, CSPM)
- Network performance monitoring
- Easier for teams wanting full observability

**Cons:**
- Higher cost with all features enabled
- Less flexible configuration
- Vendor lock-in

### Grafana Cloud Setup
```bash
# 1. Store token in Vault
vault kv put gitops/dev/grafana-cloud token="your-token"

# 2. Deploy
helmfile -l release=observability sync

# 3. Configure what you want to collect
#    - Edit Alloy config in observability.yaml
```

**Pros:**
- Fine-grained control over what's collected
- Lower cost (only collect what you need)
- Open standards (Prometheus, Loki, Tempo)
- Better for resource-constrained clusters
- Easier to migrate away from

**Cons:**
- More configuration needed
- Manual APM instrumentation required
- No built-in application security
- Requires understanding of Alloy

## Deployment Options

### Option 1: Datadog Only (Full Stack Monitoring)
```bash
export CLUSTER_NAME="dev"
export CLUSTER_DOMAIN="example.com"

# Datadog configuration
export DATADOG_API_KEY="$(vault kv get -field=apiKey gitops/dev/datadog)"
export DATADOG_SITE="datadoghq.com"

# Deploy only Datadog
helmfile -l release=datadog sync

# Or with ArgoCD (create Application)
# kubectl apply -f - <<EOF
# apiVersion: argoproj.io/v1alpha1
# kind: Application
# metadata:
#   name: datadog
#   namespace: argo-cd
# spec:
#   project: default
#   source:
#     repoURL: https://github.com/draju1980/gitops-dev.git
#     targetRevision: master
#     path: .
#     helm:
#       parameters:
#         - name: datadog.apiKey
#           value: $(vault kv get -field=apiKey gitops/dev/datadog)
# EOF
```

### Option 2: Grafana Cloud Only (Lightweight Monitoring)
```bash
export CLUSTER_NAME="dev"
export CLUSTER_DOMAIN="example.com"

# Grafana configuration
export GRAFANA_CLOUD_TOKEN="xxx"
export GRAFANA_CLOUD_PROM_URL="https://prometheus-prod-xx.grafana.net/api/prom/push"
export GRAFANA_CLOUD_PROM_USER="123456"
export GRAFANA_CLOUD_LOKI_URL="https://logs-prod-xx.grafana.net/loki/api/v1/push"
export GRAFANA_CLOUD_LOKI_USER="123456"

# Deploy only Grafana
helmfile -l release=observability sync
```

### Option 3: Both (Full Coverage - Not Recommended for Production)
```bash
# Set both Datadog and Grafana variables
export DATADOG_API_KEY="xxx"
export GRAFANA_CLOUD_TOKEN="xxx"
# ... other vars ...

# Deploy everything
helmfile sync
```

**Use case:** Testing, staging environments, gradual migration between solutions.

**Warning:** Double the resource consumption and double the costs. Only use if specifically required.

### Option 4: Minimal Stack (No Observability)
```bash
# Deploy infrastructure without monitoring
helmfile -l release!=datadog,release!=observability sync
```

**Use case:** 
- Budget-constrained clusters
- Already monitoring via external system
- Development/testing environments

## Migration Guide: Grafana → Datadog

### Phase 1: Parallel Monitoring (1-2 weeks)
```bash
# Keep Grafana running while deploying Datadog
helmfile sync  # Deploys both

# Monitor that Datadog is collecting data correctly
# Verify dashboards in Datadog UI
```

### Phase 2: Validation
```bash
# In Datadog:
# - Create monitors/alerts
# - Configure dashboards
# - Test APM library injection
# - Verify security scanning

# Keep monitoring in Grafana as backup
```

### Phase 3: Cutover
```bash
# Remove Grafana Cloud release
helmfile -l release=observability destroy

# Confirm all metrics/logs in Datadog
# Update runbooks and alert receivers to Datadog
```

## Migration Guide: Datadog → Grafana

### Phase 1: Parallel Monitoring
```bash
# Deploy Grafana while Datadog runs
helmfile sync

# Configure Alloy to collect the same metrics as Datadog
# Edit releases/observability.yaml.gotmpl as needed
```

### Phase 2: Validation
```bash
# Verify data in Grafana Cloud
# Migrate dashboards from Datadog to Grafana
# Update alerts and notifications

# Keep Datadog running as backup
```

### Phase 3: Cutover
```bash
# Stop sending data to Datadog
helmfile -l release=datadog destroy

# Deactivate Datadog agent in clusters
# Cancel Datadog subscription if no longer needed
```

## Cost Optimization

### With Datadog
1. **Disable unnecessary features** in `releases/datadog.yaml.gotmpl`:
   ```yaml
   cws:
     enabled: false  # Disable if not using runtime security
   npm:
     enabled: false  # Disable if not monitoring network
   sbom:
     enabled: false  # Disable if not scanning SBOMs
   ```

2. **Reduce collection frequency** for non-critical metrics

3. **Use sampling** for high-volume APM traces

### With Grafana Cloud
1. **Collect only needed metrics** - customize Alloy config
2. **Drop high-cardinality metrics** in `prometheus.relabel` rules
3. **Archive old logs** to cheaper storage

## Decision Tree

```
Choose your observability solution:

1. Do you need APM library injection?
   → YES: Use Datadog
   → NO:  Continue to 2

2. Do you need runtime/application security scanning?
   → YES: Use Datadog
   → NO:  Continue to 3

3. Do you want maximum control over data collection?
   → YES: Use Grafana Cloud
   → NO:  Continue to 4

4. Are you cost-sensitive?
   → YES: Use Grafana Cloud
   → NO:  Use Datadog (more features)

5. Already standardized on one platform?
   → YES: Use that platform
   → NO:  Datadog for full-stack, Grafana for lightweight
```

## References

- [Datadog Setup Guide](./DATADOG_SETUP.md)
- [Grafana Cloud Documentation](https://grafana.com/docs/grafana-cloud/)
- [Datadog vs Alternatives](https://www.datadoghq.com/vs/)
