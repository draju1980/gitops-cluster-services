# Datadog Agent Setup Guide

This guide explains how to deploy and configure Datadog Agent on your Kubernetes cluster using the GitOps approach with Helmfile and ArgoCD.

## Prerequisites

- Datadog account with API access
- Kubernetes cluster (1.24+)
- `kubectl`, `helm` (3.12+), `helmfile` (0.144+)
- Vault instance with Datadog API key stored (recommended)

## Quick Start

### 1. Store Datadog API Key in Vault

Store your Datadog API key in Vault under `gitops/dev/datadog`:

```bash
vault kv put gitops/dev/datadog apiKey="your-datadog-api-key"
```

Or use the UI to create the secret at: `secrets/data/gitops/dev/datadog`

### 2. Deploy Datadog Agent

Set environment variables and deploy:

```bash
export CLUSTER_NAME="dev"
export CLUSTER_DOMAIN="example.com"

# Datadog-specific configuration
export DATADOG_API_KEY="your-api-key"  # Retrieved from Vault by helmfile
export DATADOG_SITE="datadoghq.com"    # US: datadoghq.com, EU: datadoghq.eu

# Preview the manifests
helmfile template | grep -A 20 "kind: DatadogAgent"

# Deploy
helmfile -l release=datadog sync
```

### 3. Verify Deployment

```bash
# Check Datadog Operator
kubectl get pods -n datadog -l app.kubernetes.io/name=datadog-operator

# Check Agent DaemonSet
kubectl get daemonset -n datadog

# Check Cluster Agent
kubectl get deployment -n datadog

# View Agent logs
kubectl logs -n datadog -l app=datadog -c agent --tail=50
```

## Configuration Options

### Via Environment Variables

Add to your deployment environment:

```bash
export DATADOG_SITE="datadoghq.com"           # datadoghq.eu for EU region
export DATADOG_RUM_ENABLED="true"
export DATADOG_RUM_APPLICATION_ID="app-id"    # RUM application ID
export DATADOG_RUM_CLIENT_TOKEN="client-token" # RUM client token
```

### Via Helm Values

Pass custom values in your `.values` file or via `-f`:

```yaml
datadog:
  apiKey: "your-api-key"
  site: "datadoghq.com"
  rum:
    enabled: true
    applicationId: "your-rum-app-id"
    clientToken: "your-rum-client-token"
    remoteConfigId: "your-remote-config-id"
```

## Features Enabled

The DatadogAgent resource includes the following features:

### Core Monitoring
- **Metrics Collection**: Prometheus scraping, Kubernetes metrics, container metrics
- **Log Collection**: Container stdout/stderr from all pods
- **Traces (APM)**: Automatic library injection for Java, Python, JavaScript, PHP, .NET, Ruby
- **OpenTelemetry**: OTEL gRPC (4317) and HTTP (4318) collectors

### Advanced Security
- **ASM (Application Security Management)**: Threat detection and WAF-style protection
- **CWS (Cloud Workload Security)**: Runtime threat detection
- **CSPM (Cloud Security Posture Management)**: Compliance scanning

### Infrastructure
- **Orchestrator Explorer**: Full Kubernetes resource visibility
- **Process Monitoring**: Live process collection
- **Network Performance Monitoring (NPM)**: Network dependency mapping
- **Universal Service Monitoring (USM)**: Service dependency discovery
- **SBOM**: Software Bill of Materials for vulnerability scanning

### Auto-Scaling
- **Workload Auto-scaling**: Resource optimization based on metrics

## Language-Specific APM Setup

### Golang Applications

Enable APM for Go apps with automatic library injection:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-go-app
spec:
  template:
    metadata:
      annotations:
        admission.datadoghq.com/enabled: "true"
    spec:
      containers:
      - name: app
        image: my-go-app:latest
        env:
        - name: DD_ENV
          value: "dev"
        - name: DD_SERVICE
          value: "my-go-app"
        - name: DD_VERSION
          value: "1.0.0"
        - name: DD_TRACE_SAMPLE_RATE
          value: "1.0"
```

The Go tracer library (dd-trace-go) will be automatically injected.

### Rust Applications

Enable APM for Rust apps:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-rust-app
spec:
  template:
    metadata:
      annotations:
        admission.datadoghq.com/enabled: "true"
    spec:
      containers:
      - name: app
        image: my-rust-app:latest
        env:
        - name: DD_ENV
          value: "dev"
        - name: DD_SERVICE
          value: "my-rust-app"
        - name: DD_VERSION
          value: "1.0.0"
        - name: DD_TRACE_SAMPLE_RATE
          value: "1.0"
        - name: DD_AGENT_HOST
          valueFrom:
            fieldRef:
              fieldPath: status.hostIP
        - name: DD_TRACE_AGENT_PORT
          value: "8126"
```

For Rust, ensure your application uses the `datadog` crate and communicates with the Agent via the hostIP.

## Pod Annotations for Custom Monitoring

Annotate your pods to enable custom integrations:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
  annotations:
    # Prometheus metrics collection
    ad.datadoghq.com/my-app.check_names: '["prometheus"]'
    ad.datadoghq.com/my-app.init_configs: '[{}]'
    ad.datadoghq.com/my-app.instances: |
      [
        {
          "prometheus_url": "http://%%host%%:8080/metrics"
        }
      ]
    
    # StatsD metrics (default port 8125)
    ad.datadoghq.com/my-app.check_names: '["statsd"]'
    ad.datadoghq.com/my-app.init_configs: '[{}]'
    ad.datadoghq.com/my-app.instances: |
      [
        {
          "port": 8125
        }
      ]
```

## APM Instrumentation

The DatadogAgent includes automatic library injection. Configure via pod annotations:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-python-app
spec:
  template:
    metadata:
      annotations:
        admission.datadoghq.com/enabled: "true"
        admission.datadoghq.com/config: "my-tracing-config"
    spec:
      containers:
      - name: app
        image: my-python-app:latest
```

Supported languages:
- Java
- Python
- JavaScript (Node.js)
- PHP
- .NET
- Ruby
- Golang
- Rust

## Choosing Between Datadog and Grafana Cloud

Both monitoring solutions are available as optional modules:

### Deploy Datadog Only
```bash
helmfile -l release=datadog sync
```

### Deploy Grafana Cloud Only
```bash
helmfile -l release=observability sync
```

### Deploy Both (not recommended for production)
```bash
helmfile sync
```

### Deploy Neither (baseline infrastructure only)
```bash
helmfile -l release!=datadog,release!=observability sync
```

## Disabling Features

To disable specific features, modify the DatadogAgent spec in `releases/datadog.yaml.gotmpl`:

```yaml
spec:
  features:
    npm:
      enabled: false  # Disable Network Performance Monitoring
    cws:
      enabled: false  # Disable Cloud Workload Security
    cspm:
      enabled: false  # Disable CSPM
```

## Resource Requirements

### Agent (DaemonSet)
- **Requests**: CPU 200m, Memory 256Mi
- **Limits**: CPU 500m, Memory 512Mi

### Cluster Agent (Deployment)
- **Requests**: CPU 100m, Memory 128Mi
- **Limits**: CPU 250m, Memory 256Mi

### Datadog Operator
- **Requests**: CPU 100m, Memory 128Mi
- **Limits**: CPU 250m, Memory 256Mi

Adjust these in `releases/datadog.yaml.gotmpl` based on your cluster size.

## Troubleshooting

### Agent not collecting metrics
```bash
# Check if Agent is running on all nodes
kubectl get daemonset -n datadog datadog-agent

# Check Agent status
kubectl exec -it -n datadog <pod-name> -c agent -- agent status
```

### Traces not appearing in Datadog
```bash
# Verify APM Agent is listening
kubectl port-forward -n datadog <pod-name> 8126:8126

# Test with curl from another terminal
curl -X POST http://localhost:8126/v0.4/traces -H "Content-Type: application/json" \
  -d '[[[{"name":"test.trace"}]]]'
```

### High memory usage
Reduce the number of enabled features or increase resource limits.

### OTEL collector not receiving data
Verify OTEL ports are accessible:
```bash
kubectl port-forward -n datadog <pod-name> 4317:4317 4318:4318

# From your app, send traces to localhost:4317 (gRPC) or 4318 (HTTP)
```

## Production Recommendations

1. **Resource Limits**: Monitor actual usage and adjust limits in `releases/datadog.yaml.gotmpl`
2. **Network Policy**: Consider adding NetworkPolicies to restrict Agent communication
3. **RBAC**: The setup includes RBAC; verify service account permissions match your policies
4. **Private Action Runner**: Currently enabled for security automation; disable if not needed
5. **APM Instrumentation**: Only enable for applications that need tracing to reduce overhead
6. **Profiling**: Set `DD_PROFILING_ENABLED: "auto"` to enable CPU/memory profiling (adds 5-10% overhead)

## References

- [Datadog Kubernetes Monitoring](https://docs.datadoghq.com/agent/kubernetes/)
- [DatadogAgent Custom Resource](https://docs.datadoghq.com/containers/guide/datadogoperator_migration/)
- [APM Setup](https://docs.datadoghq.com/tracing/)
- [Network Performance Monitoring](https://docs.datadoghq.com/network_monitoring/performance/setup/)
