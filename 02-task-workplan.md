# Kubernetes Monitoring — Task Workplan

> **Prerequisite modules**: EFK Logging module complete (nginx-ingress is already installed and reused here for Grafana ingress).

---

## Cluster Prerequisites

Verify your GKE cluster is ready before starting:

```bash
# Confirm nodes are Ready
kubectl get nodes

# Expected: 3 nodes, all STATUS=Ready
# If cluster is scaled down, resize it first:
# gcloud container clusters resize practice-gke-cluster \
#   --num-nodes=3 --zone=us-central1-a --quiet

# Confirm demo-crm is running (adjust namespace if needed)
kubectl get pods -n default -l app.kubernetes.io/name=demo-crm

# See what's already installed
helm list -A

# Set your working context
kubectl config current-context
```

**Tools required** (should already be installed from previous modules):
- `kubectl`
- `helm` (v3+)
- `gcloud`

---

## Phase 1 — Install kube-prometheus-stack

**Goal**: Deploy the full Prometheus + Alertmanager + Grafana observability stack into a dedicated `monitoring` namespace.

---

### Step 1: Add the Helm repository

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Verify the chart is available
helm search repo prometheus-community/kube-prometheus-stack
```

### Step 2: Install the stack

```bash
cd /home/ic/bootcamp/k8s/Monitoring

helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace \
  -f kube-prometheus-stack-values.yaml

# This takes 2–3 minutes. Watch the rollout:
kubectl get pods -n monitoring -w
```

**Verify**: All pods Running before proceeding.

```bash
# Expected pod groups:
# kube-prometheus-stack-grafana-*              (1 pod)
# kube-prometheus-stack-kube-state-metrics-*   (1 pod)
# kube-prometheus-stack-operator-*             (1 pod)
# kube-prometheus-stack-prometheus-node-exporter-* (1 per node = 3 pods)
# alertmanager-kube-prometheus-stack-alertmanager-0 (1 pod)
# prometheus-kube-prometheus-stack-prometheus-0     (1 pod)

kubectl get pods -n monitoring
# All should show STATUS=Running or STATUS=Completed (for init containers)
```

### Step 3: Verify Prometheus UI

```bash
kubectl port-forward svc/kube-prometheus-stack-prometheus 9090:9090 -n monitoring &
```

Open [http://localhost:9090](http://localhost:9090)

**Verify** in the UI:
- Status → Targets → scroll through the list — you should see 15–20 targets
- All targets should show State=UP (green)
- Jobs include: `kubernetes-nodes`, `kubernetes-pods`, `kube-state-metrics`, `kubelet`, `prometheus`

### Step 4: Verify Grafana

```bash
kubectl port-forward svc/kube-prometheus-stack-grafana 3000:80 -n monitoring &
```

Open [http://localhost:3000](http://localhost:3000)

- Login: `admin` / `admin` (you'll be prompted to change it — skip for lab)
- Navigate to Dashboards → Browse
- **Verify**: You see pre-built dashboards (Kubernetes / Compute Resources / Cluster, Kubernetes / Nodes, etc.)
- Open "Kubernetes / Compute Resources / Node (Pods)" — it should show real data from your cluster

> **Note on Grafana Ingress**: The `kube-prometheus-stack-values.yaml` configures ingress for `grafana.ic4ec2.hopto.org`. This requires the nginx-ingress controller (installed in the EFK module) and DNS pointing to your GCP load balancer. Port-forwarding is sufficient for this lab.

### Troubleshooting Phase 1

```bash
# Pod stuck in Pending? Check for resource limits:
kubectl describe pod <pod-name> -n monitoring | grep -A5 "Events:"

# Prometheus pod crashing? Check logs:
kubectl logs prometheus-kube-prometheus-stack-prometheus-0 -n monitoring

# PVC not binding? Check storage class:
kubectl get pvc -n monitoring
kubectl get storageclass

# If storageClassName is wrong, delete the release and update values.yaml:
helm uninstall kube-prometheus-stack -n monitoring
# Then fix storageClassName in kube-prometheus-stack-values.yaml and re-install
```

---

## Phase 2 — Explore CRDs and Auto-Created ServiceMonitors

**Goal**: Understand what the Prometheus Operator installed, how ServiceMonitors work, and how to navigate the Prometheus UI.

---

### Step 1: Inspect the installed CRDs

```bash
# List all monitoring CRDs
kubectl get crd | grep monitoring.coreos.com

# Expected CRDs:
# alertmanagerconfigs.monitoring.coreos.com
# alertmanagers.monitoring.coreos.com
# podmonitors.monitoring.coreos.com
# probes.monitoring.coreos.com
# prometheuses.monitoring.coreos.com
# prometheusrules.monitoring.coreos.com
# servicemonitors.monitoring.coreos.com
# thanosrulers.monitoring.coreos.com

# Explore the ServiceMonitor schema
kubectl explain servicemonitor.spec
kubectl explain servicemonitor.spec.endpoints
kubectl explain servicemonitor.spec.namespaceSelector
```

### Step 2: Inspect auto-created ServiceMonitors

```bash
# List all ServiceMonitors in the monitoring namespace
kubectl get servicemonitors -n monitoring

# Look at one in detail — the kube-state-metrics ServiceMonitor is a good example
kubectl get servicemonitor kube-prometheus-stack-kube-state-metrics -n monitoring -o yaml

# Notice:
#   spec.selector.matchLabels — which Service it targets
#   spec.endpoints[0].port — the port name from the Service
#   spec.namespaceSelector — which namespaces to look in
```

### Step 3: Explore Prometheus configuration

Open [http://localhost:9090](http://localhost:9090)

- **Status → Configuration**: This is the full generated `prometheus.yml`. Search for `serviceMonitor` to see how the Operator translated each CRD into a scrape config.
- **Status → Service Discovery**: Shows all discovered targets before relabeling. Expand a job to see `__meta_kubernetes_*` labels that become the final target labels.
- **Status → Rules**: Shows all loaded alerting rules from PrometheusRules CRDs.
- **Status → Targets**: Shows all active scrape targets with their current state.

### Step 4: Run your first queries

In Prometheus UI → Graph tab, try:

```promql
# Are all targets up?
up

# How many total targets?
count(up)

# Node metadata
kube_node_info

# Pod count by namespace
count(kube_pod_info) by (namespace)

# Memory available on each node (GB)
node_memory_MemAvailable_bytes / 1024 / 1024 / 1024
```

**Verify**: Each query returns a non-empty result and makes intuitive sense given your cluster.

---

## Phase 3 — Create a ServiceMonitor for demo-crm

**Goal**: Expose Prometheus metrics from demo-crm and tell Prometheus to scrape them.

---

### Step 1: Confirm the gap

In Prometheus UI → Status → Targets: confirm there is NO `demo-crm` job. This is expected — we haven't configured it yet.

### Step 2: Add a /metrics endpoint to demo-crm

demo-crm (Node.js / Next.js) doesn't expose Prometheus metrics by default. You have two options:

#### Option A: Add prom-client to the app (recommended for learning)

If you have access to the demo-crm source and can rebuild the Docker image:

```bash
# In the demo-crm source directory:
npm install prom-client

# Create a metrics API route: pages/api/metrics.js (Next.js API route)
```

```javascript
// pages/api/metrics.js
import { collectDefaultMetrics, Registry, Counter, Histogram } from 'prom-client';

const register = new Registry();
collectDefaultMetrics({ register });

// Custom counter: HTTP requests
export const httpRequestsTotal = new Counter({
  name: 'http_requests_total',
  help: 'Total HTTP requests',
  labelNames: ['method', 'status', 'path'],
  registers: [register],
});

// Custom histogram: request duration
export const httpRequestDurationSeconds = new Histogram({
  name: 'http_request_duration_seconds',
  help: 'HTTP request duration in seconds',
  labelNames: ['method', 'status', 'path'],
  buckets: [0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10],
  registers: [register],
});

// The metrics endpoint handler
export default async function handler(req, res) {
  res.setHeader('Content-Type', register.contentType);
  res.end(await register.metrics());
}
```

Then instrument your other API routes by importing the counter and recording requests:

```javascript
// In any other API route, record the request:
import { httpRequestsTotal, httpRequestDurationSeconds } from './metrics';

const end = httpRequestDurationSeconds.startTimer({ method: req.method, path: req.url });
// ... handle the request ...
httpRequestsTotal.inc({ method: req.method, status: res.statusCode, path: req.url });
end({ status: res.statusCode });
```

Build and push the new image:

```bash
docker build -t pwstaging/demo-crm:1.1.0 .
docker push pwstaging/demo-crm:1.1.0

# Or push to your own registry if you don't have access to pwstaging:
# docker tag pwstaging/demo-crm:1.1.0 <your-registry>/demo-crm:1.1.0

# Update the Helm release with the new image tag:
helm upgrade demo-crm ./demo-crm -n default \
  --set image.tag=1.1.0
```

#### Option B: Deploy a demo metrics server (if you can't rebuild the app)

If you can't modify the demo-crm image, deploy a standalone metrics demo service alongside it:

```bash
# Deploy a sample app that exposes Prometheus metrics (for practice purposes)
kubectl create deployment metrics-demo \
  --image=prom/prometheus:latest \
  --port=9090 \
  -n default

kubectl expose deployment metrics-demo \
  --port=9090 --target-port=9090 \
  --name=metrics-demo \
  -n default

# Then adapt the ServiceMonitor to target this service instead
```

> **Note**: For this phase, Option A teaches the full instrumentation workflow. If using Option B, adjust the ServiceMonitor selector accordingly.

### Step 3: Apply the ServiceMonitor

```bash
kubectl apply -f demo-crm-servicemonitor.yaml

# Confirm it was created
kubectl get servicemonitor demo-crm -n monitoring -o yaml
```

### Step 4: Verify target discovery

Wait 30–60 seconds for the Operator to update Prometheus configuration, then:

- Prometheus UI → Status → Targets → look for a `serviceMonitor/monitoring/demo-crm/0` job
- The target should show State=UP and a recent "Last Scrape" timestamp

```bash
# You can also check via the Prometheus API
curl http://localhost:9090/api/v1/targets | jq '.data.activeTargets[] | select(.labels.job | contains("demo-crm"))'
```

### Step 5: Verify metrics in Prometheus

```promql
# Should return data if the /metrics endpoint is working
http_requests_total{job="demo-crm"}

# If you only have Go runtime metrics (from prom-client defaults):
go_goroutines{job="demo-crm"}
process_resident_memory_bytes{job="demo-crm"}
```

### Troubleshooting Phase 3

```bash
# ServiceMonitor created but no target appears in Prometheus?
# Check 1: Does the ServiceMonitor label match Prometheus ruleSelector?
kubectl get prometheus kube-prometheus-stack-prometheus -n monitoring -o yaml \
  | grep -A5 serviceMonitorSelector

# Check 2: Does namespaceSelector match where demo-crm is deployed?
kubectl get svc -n default --show-labels | grep demo-crm

# Check 3: Does endpoints[].port match the Service's port name?
kubectl get svc -n default -o yaml | grep -A10 "name: demo-crm"

# Check 4: NetworkPolicy blocking scrapes?
kubectl get networkpolicy -n default
```

---

## Phase 4 — PromQL Exploration

**Goal**: Build proficiency with PromQL by running all 15 exercises from `promql-exercises.md` in the Prometheus UI.

---

### Step 1: Open Prometheus and run exercises

```bash
kubectl port-forward svc/kube-prometheus-stack-prometheus 9090:9090 -n monitoring &
```

Open [http://localhost:9090](http://localhost:9090) → Graph tab.

Work through `promql-exercises.md`. **Complete at least these 10 before moving to Grafana**:

| # | Query to complete | Tier |
|---|-------------------|------|
| 1 | `count(up == 1) / count(up)` | Basic |
| 2 | `sum(rate(http_requests_total{job="demo-crm"}[5m])) by (method, status)` | Rate |
| 4 | Error rate percentage | Arithmetic |
| 6 | Node memory % available | Gauge |
| 7 | p99 latency histogram_quantile | Histogram |
| 9 | topk(5, CPU by pod) | Aggregation |
| 10 | Cluster CPU without(cpu, mode) | Aggregation |
| 12 | Running pods with high memory (and) | Logic |
| 14 | Pod age with time() | Time |
| 15 | Deployment frequency increase() | DORA |

### Step 2: Practice formatting numbers

In Prometheus UI, observe how raw values are displayed. In Grafana, you set units so they display correctly:

| Raw value | Correct Grafana unit | Displayed as |
|-----------|---------------------|-------------|
| `bytes` | `bytes (IEC)` | `64 MiB` |
| `seconds` | `duration (s)` | `2m 15s` |
| fraction | `percent (0.0-1.0)` | `7.3%` |
| cores | `short` or `CPU cores` | `0.52` |

**Verify**: You can write and explain each of the 10 queries above without looking at the solutions.

---

## Phase 5 — Grafana Dashboards

**Goal**: Import a pre-built technical dashboard and build a business CRM KPI dashboard from scratch.

---

### Sub-phase A: Import a community technical dashboard

```bash
kubectl port-forward svc/kube-prometheus-stack-grafana 3000:80 -n monitoring &
```

Open [http://localhost:3000](http://localhost:3000)

1. Click **+ (Create)** → **Import**
2. In "Import via grafana.com", enter ID: **15760** → **Load**
3. Select your Prometheus data source in the dropdown → **Import**

Explore the dashboard:
- Click on a variable at the top (`$datasource`, `$cluster`, `$namespace`) to see how they work
- Hover over a panel title → **Edit** to see the PromQL query behind it
- Look at the "CPU Usage" panel — find the `by (pod)` clause and understand why it splits lines by pod
- Set the time range to "Last 15 minutes" and notice how the panel data updates

**Verify**: Dashboard shows real data from your cluster with multiple panels populated.

### Sub-phase B: Build a business CRM KPI dashboard from scratch

1. Click **+ (Create)** → **Dashboard**
2. Click **+ Add visualization**

**Panel 1: Total Request Rate (Stat)**

In the query editor:
```promql
sum(rate(http_requests_total{job="demo-crm"}[5m]))
```
- Panel type: `Stat`
- Unit: `requests/sec (reqps)`
- Title: "Request Rate"
- Color mode: Background

**Panel 2: Error Rate % (Gauge)**

```promql
100 * sum(rate(http_requests_total{job="demo-crm", status=~"5.."}[5m]))
    / sum(rate(http_requests_total{job="demo-crm"}[5m]))
```
- Panel type: `Gauge`
- Unit: `Percent (0-100)`
- Min: 0, Max: 100
- Thresholds: 0=green, 1=yellow, 5=red
- Title: "HTTP Error Rate"

**Panel 3: p99 Latency (Stat)**

```promql
histogram_quantile(0.99,
  sum(rate(http_request_duration_seconds_bucket{job="demo-crm"}[5m])) by (le)
)
```
- Panel type: `Stat`
- Unit: `seconds (s)`
- Thresholds: 0=green, 1=yellow, 2=red
- Title: "p99 Latency"

**Panel 4: Request Rate Over Time (Time series)**

```promql
sum(rate(http_requests_total{job="demo-crm"}[5m])) by (status)
```
- Panel type: `Time series`
- Unit: `requests/sec (reqps)`
- Legend: `{{ status }}`
- Title: "Request Rate by Status"

**Panel 5: Pod Restart Count (Stat)**

```promql
sum(increase(kube_pod_container_status_restarts_total{
  namespace="default",
  pod=~"demo-crm-.*"
}[1h]))
```
- Panel type: `Stat`
- Unit: `short` (count)
- Thresholds: 0=green, 1=yellow, 3=red
- Title: "Pod Restarts (last 1h)"

3. Save the dashboard: Click the **Save** icon → name it "demo-crm Business Dashboard"

### Sub-phase C: Add a namespace variable

1. Dashboard Settings (gear icon) → **Variables** → **Add variable**
2. Type: `Query`
3. Name: `namespace`
4. Query: `label_values(kube_pod_info, namespace)`
5. Data source: Prometheus
6. Click **Update** → **Save**

Now update your panel queries to use `$namespace`:
```promql
sum(rate(http_requests_total{job="demo-crm", namespace="$namespace"}[5m]))
```

**Verify**: Changing the `$namespace` dropdown at the top of the dashboard updates all panels.

### Sub-phase D: Import the teaching stub dashboard

```bash
# In Grafana UI: + → Import → Upload JSON file
# Select: /home/ic/bootcamp/k8s/Monitoring/grafana-dashboard-technical.json
```

**Verify**: Dashboard imports successfully and shows CPU/memory panels for demo-crm pods.

---

## Phase 6 — Alerting: PrometheusRules and AlertmanagerConfig

**Goal**: Define alerting rules as code and observe the complete alert lifecycle.

---

### Step 1: Apply the PrometheusRules

```bash
kubectl apply -f demo-crm-prometheusrule.yaml

# Verify the rule was created
kubectl get prometheusrule demo-crm-alerts -n monitoring

# Check the Operator picked it up (look for "rule" event)
kubectl describe prometheusrule demo-crm-alerts -n monitoring
```

### Step 2: Verify rules are loaded in Prometheus

- Prometheus UI → **Status → Rules**
- Look for the `demo-crm.rules` group
- You should see: `DemoCrmHighErrorRate`, `DemoCrmHighLatency`, `DemoCrmPodRestartingTooOften`
- Status should be `Inactive` (not currently firing — good)

```promql
# In Prometheus Graph tab, verify the recording rule was created:
job:demo_crm_http_errors:rate5m
```

### Step 3: Manually trigger the high error rate alert

Lower the threshold temporarily to make the alert fire with normal traffic:

```bash
# Edit the PrometheusRule to use a very low threshold (> 0.0001 instead of > 0.05)
kubectl edit prometheusrule demo-crm-alerts -n monitoring
# Change: ) > 0.05  →  ) > 0.0001
```

Then generate some traffic:

```bash
# Send requests to demo-crm (adjust the URL to your cluster's ingress)
kubectl run load-gen --image=busybox --rm -it --restart=Never -- \
  sh -c 'for i in $(seq 1 200); do wget -q -O- http://demo-crm/api/clients 2>/dev/null; sleep 0.1; done'

# Or if using port-forward:
kubectl port-forward svc/demo-crm-service 8080:80 -n default &
for i in $(seq 1 100); do curl -s http://localhost:8080/api/clients > /dev/null; done
```

### Step 4: Observe the alert lifecycle

In Prometheus UI → **Alerts**, watch the alert transition:

1. **Inactive** → you lower the threshold
2. **Pending** → the condition becomes true (orange) — wait for `for: 2m`
3. **Firing** → alert fired to Alertmanager (red)

```promql
# Check the current state in Prometheus (returns 1 when firing):
ALERTS{alertname="DemoCrmHighErrorRate", alertstate="firing"}
```

```bash
# Check Alertmanager received the alert:
kubectl port-forward svc/kube-prometheus-stack-alertmanager 9093:9093 -n monitoring &
# Open http://localhost:9093 → Alerts tab
```

> **Note**: The Alertmanager config uses the `null` receiver, so alerts are received but not forwarded anywhere. In production, you'd replace `null` with your Slack or PagerDuty receiver.

### Step 5: Restore the original threshold

```bash
kubectl edit prometheusrule demo-crm-alerts -n monitoring
# Change back: ) > 0.0001  →  ) > 0.05

# Verify the alert returns to Inactive state in Prometheus UI → Alerts
```

### Step 6: (Optional) Grafana unified alerting

In Grafana:
1. **Alerting** → **Alert rules** → **+ New alert rule**
2. Query: the same error rate expression from Step 3
3. Condition: `IS ABOVE 5` (percent)
4. Evaluation: every 1m for 2m
5. Annotations: Summary and Description
6. Contact points: **Alerting → Contact points → + New contact point** → type: Slack
   - (You don't need a real webhook — just observe the configuration form)

**Verify**: Alert rule is created and shows "Normal" state in Grafana Alerting dashboard.

---

## Phase 7 — DORA Metrics Dashboard

**Goal**: Build a 4-panel Grafana dashboard approximating DORA metrics from Kubernetes signals. This is the **hand-in deliverable** — screenshot the completed dashboard.

---

### Step 1: Understand the approximations

| DORA Metric | Kubernetes Signal Used | Limitation |
|-------------|----------------------|------------|
| Deployment Frequency | `kube_deployment_status_observed_generation` | Only counts k8s rollouts, not feature flag deploys or config changes |
| Change Failure Rate | HTTP 5xx error rate after rollout | Requires correlating rollout time with error spike — approximated here |
| MTTR | Alert active duration | Only measures incidents Prometheus is aware of |
| Lead Time | Pod start time since last rollout | Only measures the last mile; full lead time starts at git commit |

### Step 2: Create the DORA dashboard

In Grafana: **+ → Dashboard → + Add visualization**

**Panel 1: Deployment Frequency (Stat)**

```promql
# Rollouts in the last 7 days (all deployments in default namespace)
sum(increase(kube_deployment_status_observed_generation{namespace="default"}[7d]))
```
- Panel type: `Stat`
- Title: "Deployments (7 days)"
- Unit: `short` (count)
- Value options: Last (not null)
- Stat color: Green (no threshold — more deploys = better for high performers)
- Reduce function: Last

**Panel 2: Change Failure Rate (Gauge)**

```promql
# HTTP 5xx error rate as a proxy for "failed" changes
100 * sum(rate(http_requests_total{job="demo-crm", status=~"5.."}[1h]))
    / sum(rate(http_requests_total{job="demo-crm"}[1h]))
```
- Panel type: `Gauge`
- Title: "Change Failure Rate (1h proxy)"
- Unit: `percent (0-100)`
- Thresholds: 0=green, 5=yellow, 15=red
- Add a note in the description: "Elite DORA benchmark: < 5%"

**Panel 3: MTTR Proxy (Stat)**

```promql
# Is the error rate alert currently firing? (1 = yes, absent = no)
ALERTS{alertname="DemoCrmHighErrorRate", alertstate="firing"}
```
- Panel type: `Stat`
- Title: "Active Incidents"
- Value mapping: 1 → "INCIDENT ACTIVE" (red), no data → "Healthy" (green)
- Note: For true MTTR you need to track alert start/end timestamps in a time-series DB

**Panel 4: Lead Time Proxy (Stat)**

```promql
# Time since the oldest currently-running demo-crm pod started (proxy for last deployment age)
time() - min(kube_pod_start_time{pod=~"demo-crm-.*", namespace="default"})
```
- Panel type: `Stat`
- Title: "Time Since Last Deployment"
- Unit: `duration (s)` — Grafana formats this as "2h 15m 30s"
- Color: Green (lower = more recent deploy)

**Panel 5 (Bonus): Deployment History (Time series)**

```promql
# Track generation changes over time
kube_deployment_status_observed_generation{deployment="demo-crm", namespace="default"}
```
- Panel type: `Time series`
- Title: "Deployment Generation History"
- Each step up in the graph = one deployment
- Set time range to "Last 7 days" to see your deployment history

### Step 3: Annotate with deployment events

To mark when deployments happened on the time series:
1. Dashboard Settings → **Annotations** → **Add annotation query**
2. Data source: Prometheus
3. Query: `increase(kube_deployment_status_observed_generation{deployment="demo-crm"}[2m]) > 0`
4. Step: 60s
5. Title field: `Deployment`
6. Tags field: `demo-crm`

Now deployment events appear as vertical lines on time series panels.

### Step 4: Save and screenshot

1. Name the dashboard: "demo-crm DORA Metrics"
2. Save (Ctrl+S or the save icon)
3. Set time range to "Last 24 hours" for the screenshot
4. Take a screenshot of the full dashboard

**Verify**: All 4 panels show data. You can explain what each metric measures, what the threshold represents, and what the limitation is vs. a true DORA measurement.

---

## Useful Commands Reference

### kubectl — monitoring namespace

```bash
# List all resources in monitoring namespace
kubectl get all -n monitoring

# Check pod logs (useful for troubleshooting)
kubectl logs prometheus-kube-prometheus-stack-prometheus-0 -n monitoring
kubectl logs -l app.kubernetes.io/name=grafana -n monitoring

# Describe a pod for events (Pending/CrashLoop diagnosis)
kubectl describe pod <pod-name> -n monitoring

# Check resource usage
kubectl top pods -n monitoring
kubectl top nodes
```

### kubectl — CRDs

```bash
# List all monitoring CRDs
kubectl get crd | grep monitoring

# Show all ServiceMonitors across all namespaces
kubectl get servicemonitors -A

# Show all PrometheusRules
kubectl get prometheusrules -A

# Inspect a specific ServiceMonitor
kubectl get servicemonitor <name> -n monitoring -o yaml

# Edit a PrometheusRule live (changes pick up within 30s)
kubectl edit prometheusrule demo-crm-alerts -n monitoring
```

### Helm — stack management

```bash
# List installed releases
helm list -A

# See values currently applied
helm get values kube-prometheus-stack -n monitoring

# Upgrade after changing values.yaml
helm upgrade kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  -n monitoring -f kube-prometheus-stack-values.yaml

# Full uninstall (deletes all resources including PVCs!)
helm uninstall kube-prometheus-stack -n monitoring
```

### Port-forwarding

```bash
# Prometheus UI
kubectl port-forward svc/kube-prometheus-stack-prometheus 9090:9090 -n monitoring

# Grafana UI
kubectl port-forward svc/kube-prometheus-stack-grafana 3000:80 -n monitoring

# Alertmanager UI
kubectl port-forward svc/kube-prometheus-stack-alertmanager 9093:9093 -n monitoring

# Run in background: add & at the end
# Kill all port-forwards: kill $(lsof -ti :9090) $(lsof -ti :3000) $(lsof -ti :9093)
```

### Prometheus API (useful for scripting)

```bash
# Query via API (equivalent to Prometheus UI → Graph)
curl 'http://localhost:9090/api/v1/query?query=up' | jq '.data.result'

# Range query (time series data)
curl 'http://localhost:9090/api/v1/query_range?query=up&start=now-1h&end=now&step=60' | jq .

# List all active targets
curl 'http://localhost:9090/api/v1/targets' | jq '.data.activeTargets[].labels'

# List all loaded rules
curl 'http://localhost:9090/api/v1/rules' | jq '.data.groups[].rules[].name'
```

---

## Phase Summary

| Phase | Deliverable | Verify Command |
|-------|-------------|----------------|
| 1: Install | kube-prometheus-stack running | `kubectl get pods -n monitoring` |
| 2: Explore | Familiar with Prometheus UI | Status → Targets shows 15+ jobs |
| 3: ServiceMonitor | demo-crm job in Prometheus | Status → Targets → demo-crm exists |
| 4: PromQL | 10 queries working | Each exercise returns non-empty result |
| 5: Dashboards | 2 dashboards created | Both render live data in Grafana |
| 6: Alerting | 3 alert rules loaded | Status → Rules → demo-crm.rules |
| 7: DORA | DORA dashboard screenshot | All 4 panels populated |
