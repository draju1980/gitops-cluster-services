# Quick Start: Deploy Datadog Agent

This quick start shows how to deploy the Datadog Agent to your Kubernetes cluster.

## Prerequisites

```bash
# Verify you have:
helm version        # 3.12+
helmfile --version  # 0.144+
kubectl cluster-info # Connected to your cluster
```

## 1. Prepare Vault Secret

Store your Datadog API key in Vault under `gitops/dev/datadog`:

```bash
# Option A: Using vault CLI
vault kv put gitops/dev/datadog apiKey="your-datadog-api-key-here"

# Option B: Verify it's stored
vault kv get gitops/dev/datadog

# You should see:
# ===== Secret Path =====
# gitops/dev/datadog
#
# ===== Data =====
# Key       Value
# ---       -----
# apiKey    your-datadog-api-key-here
```

## 2. Set Environment Variables

```bash
# Required
export CLUSTER_NAME="dev"                    # Your cluster identifier
export CLUSTER_DOMAIN="example.com"          # Your domain
export VAULT_ADDR="https://vault.example.com" # Your Vault server
export VAULT_TOKEN="s.xxxxxxxxxxxxxxxx"      # Your Vault token

# Optional - Datadog configuration
export DATADOG_SITE="datadoghq.com"          # US: datadoghq.com, EU: datadoghq.eu
```

## 3. Preview the Configuration

```bash
# See what will be deployed
helmfile -l release=datadog template | head -100

# Or save to a file for review
helmfile -l release=datadog template > datadog-manifest.yaml
```

## 4. Deploy Datadog Agent

```bash
# Deploy to your cluster
helmfile -l release=datadog sync

# Watch the deployment progress
kubectl get pods -n datadog -w
```

## 5. Verify Installation

```bash
# Check all Datadog components are running
kubectl get all -n datadog

# Expected output:
# - 1 datadog-operator Deployment (2 replicas)
# - 1 datadog Agent DaemonSet (1 pod per node)
# - 1 datadog-cluster-agent Deployment (2 replicas)
# - 1 datadog-secret Secret
```

## 6. Check Agent Status

```bash
# Get a Datadog Agent pod
AGENT_POD=$(kubectl get pods -n datadog -l app=datadog -o jsonpath='{.items[0].metadata.name}')

# Check agent status
kubectl exec -it -n datadog $AGENT_POD -c agent -- agent status

# Check logs
kubectl logs -n datadog $AGENT_POD -c agent
```

## 7. Verify Metrics in Datadog

1. Log in to your Datadog account
2. Navigate to **Infrastructure → Hosts**
3. You should see your cluster nodes listed with the tag `env:dev`
4. Navigate to **Logs** to verify log collection is working
5. Navigate to **Traces** to verify APM is active

## Configuration Examples

### Disable Specific Features

Edit `releases/datadog.yaml.gotmpl` and set features to `false`:

```yaml
spec:
  features:
    npm:
      enabled: false  # Disable Network Performance Monitoring
    cws:
      enabled: false  # Disable Runtime Security
    sbom:
      enabled: false  # Disable SBOM scanning
```

Then redeploy:
```bash
helmfile -l release=datadog sync
```

### Monitor a Prometheus Endpoint

Add annotations to your pod:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
  annotations:
    # Tell Datadog Agent to scrape Prometheus metrics
    ad.datadoghq.com/my-app.check_names: '["prometheus"]'
    ad.datadoghq.com/my-app.init_configs: '[{}]'
    ad.datadoghq.com/my-app.instances: |
      [
        {
          "prometheus_url": "http://%%host%%:8080/metrics",
          "namespace": "my_app"
        }
      ]
```

### Enable APM Tracing for Your App

Add annotation to your deployment:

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
    spec:
      containers:
      - name: app
        image: my-python-app:latest
        env:
        - name: DD_ENV
          value: "dev"
        - name: DD_SERVICE
          value: "my-python-app"
        - name: DD_VERSION
          value: "1.0.0"
        - name: DD_TRACE_SAMPLE_RATE
          value: "1.0"
```

The Datadog Agent will automatically inject the tracing libraries for supported languages:
- Java, Python, JavaScript, PHP, .NET, Ruby, Golang, Rust

Supported languages will be automatically instrumented if the admission controller detects them in your image.

## Troubleshooting

### Pods not starting?
```bash
# Check events
kubectl describe pod -n datadog <pod-name>

# Check pod logs
kubectl logs -n datadog <pod-name> --previous
```

### No metrics in Datadog?
```bash
# Verify Agent can connect to Datadog
kubectl exec -n datadog <agent-pod> -c agent -- \
  curl -v https://api.datadoghq.com/api/v1/validate

# Check Agent configuration
kubectl exec -n datadog <agent-pod> -c agent -- \
  agent config
```

### High CPU/Memory usage?
```bash
# Check actual resource usage
kubectl top pods -n datadog

# Reduce resource-intensive features in releases/datadog.yaml.gotmpl:
# - npm: enabled: false
# - cws: enabled: false
# - liveProcessCollection: enabled: false
```

## Common Tasks

### View Datadog Agent Logs
```bash
kubectl logs -n datadog -l app=datadog -c agent --tail=100 -f
```

### View Cluster Agent Logs
```bash
kubectl logs -n datadog -l app=datadog -c cluster-agent --tail=100 -f
```

### Restart All Datadog Pods
```bash
kubectl rollout restart daemonset datadog-agent -n datadog
kubectl rollout restart deployment datadog-cluster-agent -n datadog
```

### Check which Kubernetes API Server the Agent sees
```bash
kubectl exec -n datadog <agent-pod> -c agent -- \
  agent status | grep -A 5 "cluster-checks-runner"
```

### Port-forward to Datadog Agent (for local testing)
```bash
# Forward OTEL ports
kubectl port-forward -n datadog <agent-pod> 4317:4317 4318:4318

# From your local machine, send OTEL traces to localhost:4317
```

## Next Steps

1. **Create Monitors** - Set up alerts in Datadog for your applications
2. **Build Dashboards** - Create custom dashboards for your team
3. **Configure RUM** - Enable Real User Monitoring if you have web applications
4. **Review Logs** - Check that all important logs are being collected
5. **Test APM** - Deploy a test app with tracing to verify APM is working

## Upgrade

To upgrade the Datadog Agent to a newer version:

1. Update the image tag in `releases/datadog.yaml.gotmpl`:
   ```yaml
   agent:
     image:
       name: gcr.io/datadoghq/agent:7.57.0  # Update version
   ```

2. Redeploy:
   ```bash
   helmfile -l release=datadog sync
   ```

3. Verify upgrade:
   ```bash
   kubectl rollout status daemonset/datadog-agent -n datadog
   ```

## Need Help?

- [Datadog Kubernetes Documentation](https://docs.datadoghq.com/agent/kubernetes/)
- [DatadogAgent Custom Resource Reference](https://docs.datadoghq.com/containers/guide/datadogoperator_migration/)
- Check pod logs: `kubectl logs -n datadog <pod-name>`
- Check Agent status: `kubectl exec -n datadog <pod-name> -c agent -- agent status`
