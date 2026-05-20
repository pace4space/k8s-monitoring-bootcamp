# Kubernetes Monitoring Module — Theory

> **Module bridge**: In the EFK module you met DORA metrics as a framework for measuring DevOps maturity. Here you build the Prometheus instrumentation that makes those numbers computable — and the Grafana dashboards that make them visible.

---

## 1. The Observability Stack

Observability has three pillars. The EFK module covered Logs. This module covers Metrics (and touches Alerting). Distributed Traces are the third pillar (typically Jaeger/Tempo — future module).

```
┌─────────────────────────────────────────────────────┐
│                   OBSERVABILITY                      │
├─────────────────┬────────────────┬──────────────────┤
│     METRICS     │      LOGS      │     TRACES        │
│                 │                │                   │
│ What happened   │ What happened  │ Why it happened   │
│ aggregated      │ in detail      │ across services   │
│                 │                │                   │
│ Prometheus      │ Elasticsearch  │ Jaeger / Tempo    │
│ Grafana         │ Kibana         │ Grafana Tempo     │
│ Alertmanager    │ Fluent Bit     │ OpenTelemetry     │
└─────────────────┴────────────────┴──────────────────┘
```

**Metrics are the fastest signal**. A counter increment costs nanoseconds; a structured log line costs microseconds. Metrics fire alerts at 1-minute granularity; log analysis takes seconds to minutes. When your SLA is 99.9% (43 min/month budget), you need the fast signal first.

---

## 2. DORA Metrics

DORA (DevOps Research and Assessment) are the four software delivery performance metrics that statistically predict organizational success.

| Metric | Definition | Elite | High | Medium | Low |
|--------|-----------|-------|------|--------|-----|
| **Deployment Frequency** | How often code ships to prod | Multiple/day | Weekly | Monthly | < Monthly |
| **Lead Time for Changes** | Commit → production running | < 1 hour | 1 day–1 week | 1 week–1 month | > 1 month |
| **Change Failure Rate** | % of deployments causing incidents | < 5% | < 10% | 10–15% | > 15% |
| **Time to Restore Service (MTTR)** | How long to recover from failure | < 1 hour | < 1 day | 1 day–1 week | > 1 week |

### Instrumenting DORA with Prometheus

Each DORA metric maps to a PromQL expression:

**Deployment Frequency** — `kube_deployment_status_observed_generation` increments on each rollout. Deployments per week:
```promql
increase(kube_deployment_status_observed_generation{deployment="demo-crm"}[7d])
```

**Change Failure Rate** — ratio of 5xx errors to total requests (proxy: a failing deployment drives up errors):
```promql
100 * sum(rate(http_requests_total{status=~"5.."}[1h]))
    / sum(rate(http_requests_total[1h]))
```

**Time to Restore (MTTR)** — approximate using alert active duration:
```promql
ALERTS{alertname="DemoCrmHighErrorRate", alertstate="firing"}
```
Real MTTR requires recording when the alert fired and when it resolved. Alertmanager webhooks feeding a custom metric give you this precisely.

**Lead Time** — requires CI/CD pipeline metrics (e.g., `jenkins_job_duration_seconds`). Without CI instrumentation, approximate as time since last deployment:
```promql
time() - kube_deployment_metadata_generation_timestamp{deployment="demo-crm"}
```

> **Interview Q:** "Which DORA metric is hardest to instrument purely from Kubernetes signals, and why?"  
> Lead Time — it starts at the `git commit`, which is outside the cluster. You need CI/CD pipeline instrumentation (Jenkins job metrics, GitHub webhook timestamps) to get an accurate number. The Kubernetes signal only tells you when the pod became Ready, which is the last mile.

---

## 3. Kube-Prometheus-Stack CRDs

### What the Stack Is

`kube-prometheus-stack` is a Helm chart that installs the **Prometheus Operator** plus a full pre-configured observability stack:

```
kube-prometheus-stack Helm chart
│
├── Prometheus Operator          # Watches CRDs, generates scrape configs
├── Prometheus                   # Time-series DB + query engine
├── Alertmanager                 # Alert deduplication, routing, silencing
├── Grafana                      # Dashboards and unified alerting UI
├── kube-state-metrics           # kube_* metrics (pod/node/deploy state)
├── node-exporter (DaemonSet)    # node_* metrics (OS/hardware)
└── Default PrometheusRules      # 30+ pre-built alerting rules
```

The **Prometheus Operator** is the key innovation. It watches Kubernetes CRDs and translates them into Prometheus configuration dynamically — no manual prometheus.yml editing.

```
Developer creates ServiceMonitor CRD
        ↓
Prometheus Operator detects it (via informer)
        ↓
Generates scrape_config entry in prometheus.yml
        ↓
Prometheus starts scraping the new target
        ↓
Metrics appear in Prometheus UI within 30s
```

### CRD Reference Table

| Kind | API Group | What It Controls | Key Spec Fields |
|------|-----------|-----------------|-----------------|
| `ServiceMonitor` | monitoring.coreos.com/v1 | Which Services Prometheus scrapes | `selector`, `endpoints`, `namespaceSelector` |
| `PodMonitor` | monitoring.coreos.com/v1 | Which Pods Prometheus scrapes (no Service needed) | `selector`, `podMetricsEndpoints` |
| `PrometheusRule` | monitoring.coreos.com/v1 | Alerting and recording rules | `groups[].rules[]` (alert/expr/for/labels) |
| `AlertmanagerConfig` | monitoring.coreos.com/v1alpha1 | Alertmanager routing/receivers (namespace-scoped) | `route`, `receivers`, `inhibitRules` |
| `Prometheus` | monitoring.coreos.com/v1 | Prometheus instance config | `replicas`, `retention`, `storage`, `serviceMonitorSelector` |
| `Alertmanager` | monitoring.coreos.com/v1 | Alertmanager instance config | `replicas`, `configSecret`, `alertmanagerConfigSelector` |
| `Probe` | monitoring.coreos.com/v1 | Blackbox-style probes (HTTP/TCP checks) | `prober`, `targets`, `module` |
| `ThanosRuler` | monitoring.coreos.com/v1 | Multi-cluster rule evaluation via Thanos | `queryEndpoints`, `ruleSelector` *(advanced)* |

### ServiceMonitor — Deep Dive

The most commonly used CRD. Tells the Operator which Services to scrape.

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: demo-crm
  namespace: monitoring
  labels:
    release: kube-prometheus-stack   # must match Prometheus.spec.serviceMonitorSelector
spec:
  namespaceSelector:
    matchNames: [default]            # look for Services in the 'default' namespace
  selector:
    matchLabels:
      app.kubernetes.io/name: demo-crm   # which Services to target
  endpoints:
    - port: http                     # Service port name (not number)
      path: /metrics
      interval: 30s
```

**Selector resolution chain**:
```
ServiceMonitor.spec.selector        →  finds Service
        ↓
Service.spec.selector               →  finds Pods
        ↓
Pod containers expose /metrics      →  Prometheus scrapes
```

> **Interview Q:** "Your ServiceMonitor exists but the target doesn't appear in Prometheus. What do you check?"  
> 1. Does the ServiceMonitor label match `Prometheus.spec.serviceMonitorSelector`? 2. Does `namespaceSelector` include the namespace where the Service lives? 3. Does `endpoints[].port` match a named port in the Service spec? 4. Is there a NetworkPolicy blocking Prometheus's pods from reaching the target?

### PodMonitor — Deep Dive

Like ServiceMonitor but targets Pods directly. Use when there is no Service (e.g., Job pods, DaemonSet pods with unique ports per pod).

```yaml
kind: PodMonitor
spec:
  selector:
    matchLabels:
      app: my-job
  podMetricsEndpoints:
    - port: metrics
      path: /metrics
```

> **When to use PodMonitor vs ServiceMonitor**: Use ServiceMonitor for long-running services. Use PodMonitor when there's no stable Service, or when each pod exposes metrics on a unique port that the Service can't aggregate.

### PrometheusRule — Deep Dive

Defines alerting and recording rules as Kubernetes objects. The Operator loads them into Prometheus automatically.

```yaml
kind: PrometheusRule
spec:
  groups:
    - name: demo-crm.rules
      interval: 30s
      rules:
        # Alerting rule
        - alert: HighErrorRate
          expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.05
          for: 2m                   # must be true for 2 min to avoid flapping
          labels:
            severity: warning
          annotations:
            summary: "Error rate above 5%"

        # Recording rule (pre-computes expensive queries)
        - record: job:http_requests:rate5m
          expr: rate(http_requests_total[5m])
```

> **Recording rules** pre-compute frequently-used or expensive PromQL expressions and store the result as a new time series. Use them for dashboards that query the same aggregation across many panels.

### AlertmanagerConfig — Deep Dive

A namespace-scoped slice of the Alertmanager configuration. Allows teams to own their own routing/receiver config without touching the global config.

```yaml
kind: AlertmanagerConfig
metadata:
  namespace: default              # owns alerts from this namespace
spec:
  route:
    receiver: slack-demo-crm
    matchers:
      - name: namespace
        value: default
  receivers:
    - name: slack-demo-crm
      slackConfigs:
        - apiURL:
            key: url
            name: slack-webhook-secret
          channel: '#demo-crm-alerts'
          sendResolved: true
```

> **Interview Q:** "AlertmanagerConfig vs global Alertmanager config — when do you use each?"  
> Global config (in the Alertmanager CR's config secret) handles cluster-wide defaults, inhibition rules, and catch-all routing. AlertmanagerConfig gives individual teams control over their own alert routing without needing cluster-admin access.

### ThanosRuler (Advanced / Brief)

ThanosRuler evaluates PrometheusRules across multiple Prometheus instances — needed for multi-cluster or long-term storage setups using Thanos. Single-cluster setups (like this lab) don't need it.

---

## 4. Service Discovery

### Pull vs Push

Prometheus **pulls** metrics from targets (unlike InfluxDB's push model). The target exposes an HTTP endpoint; Prometheus GETs it on a schedule.

```
Push model (StatsD, InfluxDB):        Pull model (Prometheus):
App ──→ Metrics backend               Prometheus ──→ App /metrics endpoint
                                       ↑ every 30s (controlled by Prometheus)
```

**Pull advantages**: Prometheus controls scrape timing (avoids thundering herds), can detect when targets disappear (scrape fails → `up=0`), simpler auth (Prometheus holds credentials, not every app).

### Discovery Mechanisms

| Mechanism | How It Works | Use Case |
|-----------|-------------|----------|
| **File-based** | `file_sd_config` reads JSON/YAML files listing targets; Prometheus watches for changes | Static hosts, IoT, legacy systems |
| **DNS-based** | `dns_sd_config` resolves SRV or A records; new IPs auto-discovered | Consul, simple services without k8s |
| **K8s API** (`kubernetes_sd_config`) | Operator generates configs from ServiceMonitor CRDs; Prometheus watches k8s API for pod/service/endpoint changes | Standard k8s — what you're using |
| **Consul** | `consul_sd_config` polls Consul catalog; discovers registered services | Multi-datacenter, non-k8s services |
| **GCP Cloud Monitoring** | `gce_sd_config` discovers GCE instances by project/zone/label | GCP VM fleets outside GKE |

### K8s API Discovery — How It Actually Works

```
1. ServiceMonitor CRD created
2. Prometheus Operator (informer) detects new CRD
3. Operator generates prometheus.yml scrape_config:
   scrape_configs:
     - job_name: serviceMonitor/monitoring/demo-crm/0
       kubernetes_sd_configs:
         - role: endpoints
           namespaces:
             names: [default]
       relabel_configs:
         - source_labels: [__meta_kubernetes_service_label_app_kubernetes_io_name]
           regex: demo-crm
           action: keep
4. Prometheus hot-reloads config (no restart needed)
5. Prometheus discovers endpoints via k8s API
6. Scrapes begin on next interval
```

### The Relabeling Pipeline

Before Prometheus stores a scraped metric, it runs the target through a **relabeling** pipeline. Labels prefixed `__meta_kubernetes_*` are populated by k8s service discovery and then stripped before storage.

```
Raw discovery metadata:
  __meta_kubernetes_pod_name="demo-crm-7d9f5-abc"
  __meta_kubernetes_namespace="default"
  __meta_kubernetes_service_label_app_kubernetes_io_name="demo-crm"

After relabeling (what gets stored):
  pod="demo-crm-7d9f5-abc"
  namespace="default"
  job="demo-crm"
  instance="10.48.0.5:3000"
```

> **Interview Q:** "What is `__address__` and when would you modify it with relabeling?"  
> `__address__` is the target's scrape host:port, set from the discovered endpoint IP. You'd modify it if your service exposes metrics on a different port than the application port, or to add a prefix/path — for example, if metrics are at port 8080 but the app runs on port 3000.

### Verifying Service Discovery

```bash
# Port-forward Prometheus UI
kubectl port-forward svc/kube-prometheus-stack-prometheus 9090:9090 -n monitoring

# Then in the UI:
# Status → Targets    — all discovered targets, their state (up/down), last scrape
# Status → Service Discovery — raw discovery results before relabeling
# Status → Configuration    — the generated prometheus.yml (huge, but complete)
```

---

## 5. Targets, Jobs, and Samples

### The Scrape Data Model

```
Job: "demo-crm"
│
├── Instance: 10.48.0.5:3000   (one pod replica)
│   └── Scrape every 30s → writes N samples to TSDB
│
└── Instance: 10.48.0.7:3000   (another pod replica)
    └── Scrape every 30s → writes N samples to TSDB
```

**Job** — a named scrape configuration (corresponds to one ServiceMonitor endpoint). All instances within a job share the same metrics schema.

**Instance** — a single `host:port` endpoint. The `instance` label is automatically set to the scrape target's address.

**Sample** — the atomic unit of data storage. One sample = `(metric_name{label_set}, timestamp_ms, float64_value)`. Every scrape writes one sample per unique metric+label combination.

**Sample budget math** (important for capacity planning):
```
3 nodes × ~300 node_exporter metrics = 900 samples/scrape
kube-state-metrics ≈ 2,000 samples/scrape
demo-crm (prom-client default) ≈ 200 samples/scrape
Total ≈ 3,100 samples per 30s scrape interval
≈ 6,200 samples/min → ~9M samples/day
```
Default kube-prometheus-stack handles this easily (target: < 10M samples/day per 2 CPU / 4Gi node).

**Target lifecycle**:
```
discovered → healthy check (up=1) / failed (up=0) → relabeled → scraped → written to TSDB
```

The `up` metric is special: Prometheus writes `up=1` or `up=0` for every target after each scrape, regardless of what the target returns. This is how you detect dead targets.

```promql
up == 0   # All currently down targets
count(up == 0) by (job)   # Count of down instances per job
```

---

## 6. Metric Types

### Counter

```
Internal structure:   single float64, monotonically increasing, resets to 0 on restart
Naming convention:    always ends in _total  (e.g., http_requests_total)
Use for:             events you count (requests, errors, bytes sent, retries)
```

```
http_requests_total{method="GET", status="200"}  →  1847392
http_requests_total{method="GET", status="500"}  →  234
```

**Common Mistake**: Using a gauge for something that only goes up. If you want `rate()` or `increase()`, it must be a counter. Prometheus can't compute rates on gauges (it would show the raw value, not events/sec).

> **Interview Q:** "Why do counters reset to 0 on process restart, and how does `rate()` handle this?"  
> The counter value is stored in process memory. On restart, it resets. `rate()` and `increase()` handle this with the formula: if the new value is less than the previous value, Prometheus assumes a reset happened and treats the new value as the full delta. This is called "counter reset detection."

### Gauge

```
Internal structure:   single float64, can go up and down
Naming convention:    no suffix, or _bytes/_seconds/_ratio (not _total)
Use for:             current state: memory usage, active connections, queue depth, temperature
```

```
node_memory_MemAvailable_bytes  →  4294967296
container_memory_working_set_bytes{pod="demo-crm-xxx"}  →  62914560
```

**Common Mistake**: Trying to `rate()` a gauge. Rate is meaningless on gauges. Use the gauge value directly, or `delta()` if you want the change over a window.

### Histogram

```
Internal structure:   N+2 time series per histogram:
  _bucket{le="0.005"}: count of observations ≤ 0.005s
  _bucket{le="0.01"}:  count of observations ≤ 0.01s
  ...
  _bucket{le="+Inf"}:  total count (same as _count)
  _sum:                sum of all observations
  _count:              total number of observations

Naming convention:    http_request_duration_seconds (no _total)
Use for:             latency, request size, response size — anything needing percentiles
```

**Why histograms beat summaries for percentiles**:
- Multiple Prometheus instances can be aggregated: `sum(rate(h_bucket[5m])) by (le)` → then `histogram_quantile()`
- Summaries compute quantiles client-side per-instance — you can't sum them

```promql
# p99 latency across all demo-crm instances
histogram_quantile(0.99,
  sum(rate(http_request_duration_seconds_bucket{job="demo-crm"}[5m])) by (le)
)
```

**Bucket design rule**: Buckets should straddle your SLO threshold.
If your SLO is p99 < 500ms, you want buckets at 100ms, 250ms, 500ms, 1s, 2.5s, 5s, +Inf.

**Common Mistake**: Forgetting `by (le)` in the `sum()` before `histogram_quantile()`. Without it, you collapse all buckets into one value and the result is meaningless.

> **Interview Q:** "Explain the difference between histogram_quantile(0.99, ...) and a Summary's 0.99 quantile."  
> histogram_quantile computes the quantile server-side from bucket counts — you can aggregate across instances. Summary quantiles are computed client-side per process, using a sliding window, and cannot be summed. Use histograms for distributed systems. Summaries are only appropriate for single-instance tools where accuracy matters more than aggregatability.

### Summary

```
Internal structure:   per-quantile time series + _sum + _count
  {quantile="0.5"}:   median (computed client-side, sliding window)
  {quantile="0.99"}:  p99
  _sum:               sum of all observations
  _count:             total count

Use for:             single-instance tools where exact quantiles are needed
Avoid for:           microservices with multiple replicas (cannot aggregate)
```

### Naming Conventions

| Rule | Good | Bad |
|------|------|-----|
| Use base units | `_seconds`, `_bytes` | `_milliseconds`, `_megabytes` |
| Counter ends in `_total` | `requests_total` | `requests`, `request_count` |
| No unit redundancy | `http_request_duration_seconds` | `http_request_duration_seconds_sec` |
| Snake case | `http_requests_total` | `httpRequestsTotal` |

---

## 7. PromQL

### Data Types

| Type | Description | Example |
|------|-------------|---------|
| **Scalar** | A single float64 number | `42`, `3.14`, `time()` |
| **Instant vector** | Set of time series, each with one value at a point in time | `http_requests_total` |
| **Range vector** | Set of time series, each with multiple values over a time window | `http_requests_total[5m]` |
| **String** | Rarely used; mostly in label manipulation | `"hello"` |

```
Instant vector: http_requests_total
  {method="GET",status="200"} → 1847392   (one timestamp)
  {method="GET",status="500"} → 234

Range vector: http_requests_total[5m]
  {method="GET",status="200"} → [(t-5m,1847390),(t-4m,1847391),...,(t,1847392)]
  (a sequence of samples over the window — only usable as input to functions)
```

### Selectors and Matchers

```promql
http_requests_total                            # all series with this name
http_requests_total{job="demo-crm"}            # exact match
http_requests_total{status!="200"}             # not equal
http_requests_total{status=~"5.."}             # regex match (5xx errors)
http_requests_total{method!~"GET|POST"}        # negative regex
http_requests_total{job="demo-crm"}[5m]        # range vector (5 min window)
http_requests_total{job="demo-crm"} offset 1h  # value 1 hour ago
```

### Functions

#### `rate(v range-vector)` — per-second rate of a counter

The most commonly used function. Divides the increase over the window by the window duration. Handles counter resets automatically. **Always use `rate()` in dashboards instead of raw counters.**

```promql
rate(http_requests_total[5m])          # req/sec averaged over 5 min
rate(http_requests_total[1m])          # more responsive, noisier
```

**Window selection rule**: The window must be at least 4× the scrape interval to get at least 4 data points (ensures statistical stability). With 30s scrape interval, minimum meaningful window is `[2m]`. `[5m]` is the common default.

#### `increase(v range-vector)` — total increase of a counter over a window

`increase(v[5m])` is exactly `rate(v[5m]) * 5*60`. Use when you want the count (not rate): "how many errors happened in the last hour?"

```promql
increase(http_requests_total{status=~"5.."}[1h])   # total 5xx in last hour
increase(kube_pod_container_status_restarts_total[24h])  # restarts today
```

#### `delta(v range-vector)` — change in a gauge over a window

Like `increase()` but for gauges. Can be negative.

```promql
delta(node_memory_MemAvailable_bytes[30m])   # memory change in last 30 min
```

#### `rate` vs `increase` vs `delta` — when to use each

| Function | Input type | Output | Use when |
|----------|-----------|--------|----------|
| `rate()` | counter range-vector | per-second rate | throughput dashboards, SLOs |
| `increase()` | counter range-vector | total count in window | "how many X in last hour?" |
| `delta()` | gauge range-vector | signed change in window | "did memory go up or down?" |

#### `histogram_quantile(φ scalar, v instant-vector)` — percentile from histogram

```promql
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))
# But: this computes p99 per-instance. For aggregated p99:
histogram_quantile(0.99,
  sum(rate(http_request_duration_seconds_bucket{job="demo-crm"}[5m])) by (le)
)
```

#### `count(v instant-vector)` — count the number of elements

```promql
count(up)                    # total number of monitored targets
count(up == 0)               # number of DOWN targets
count(up) by (job)           # targets per job
```

#### `vector(s scalar)` — convert scalar to instant vector

```promql
vector(1)   # produces {}, 1  — useful in alert expressions that need a constant vector
# Common use: alert if nothing is running
count(up{job="demo-crm"}) or vector(0)   # returns 0 if no targets exist (avoids empty result)
```

#### `time()` — current Unix timestamp as scalar

```promql
time()                                              # current epoch seconds
time() - kube_pod_start_time{pod="demo-crm-xxx"}   # pod age in seconds
```

### Operators

#### Arithmetic Operators
`+`, `-`, `*`, `/`, `%`, `^`

```promql
node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes   # fractional availability
container_memory_working_set_bytes / 1024 / 1024              # bytes → MB
```

#### Comparison Operators
`==`, `!=`, `>`, `<`, `>=`, `<=`

By default, comparison **filters** (removes non-matching series):
```promql
http_requests_total > 1000        # only series where value > 1000
up == 0                           # only down targets
```

With `bool` modifier, comparison **returns 0/1** instead of filtering:
```promql
up == bool 1                      # returns 1 where up=1, 0 where up=0
```

#### Logical Operators
`and`, `or`, `unless`

```promql
# and: intersection — series must exist in both vectors (matched by labels)
kube_pod_status_phase{phase="Running"} and on(pod, namespace) container_memory_working_set_bytes > 100e6

# or: union — result contains series from either vector
rate(errors[5m]) > 0.1 or vector(0)   # ensures a result even if no errors

# unless: difference — series from left that have NO match on right
http_requests_total unless http_requests_total{status="200"}  # non-200 requests
```

#### Vector Matching

When combining two instant vectors, Prometheus matches series by their labels.

**One-to-one matching** (default: all labels must match):
```promql
method_code:http_errors:rate5m / ignoring(code) method:http_requests:rate5m
# ignoring(code): drop the 'code' label for matching purposes
# on(method): only use 'method' label for matching
```

**One-to-many matching** (one series from right fans out to many on left):
```promql
# Add node label from kube_pod_info to container metrics
container_memory_working_set_bytes
  * on(pod, namespace) group_left(node)
  kube_pod_info
# group_left: "many on left, one on right" — the right side's labels (node) are added to left results
```

> **Interview Q:** "When do you need group_left vs group_right?"  
> `group_left` when you have many left-side series matching one right-side series (you want to enrich left metrics with right-side labels). `group_right` is the reverse. The "left/right" tells Prometheus which side has more series. The labels in parentheses are the additional labels to carry across from the other side.

#### Aggregation Operators

Aggregations collapse dimensions (labels) to produce summary metrics.

```promql
sum(http_requests_total)                    # total across all labels
sum(http_requests_total) by (method)        # total grouped by method
sum(http_requests_total) without (instance) # total, dropping only 'instance' label
avg(container_memory_working_set_bytes) by (namespace)
min(kube_pod_start_time) by (deployment)    # oldest pod per deployment
max(node_memory_MemTotal_bytes)             # largest node memory
count(kube_pod_info) by (namespace)         # pod count per namespace
topk(5, rate(container_cpu_usage_seconds_total[5m]))   # top 5 CPU consumers
bottomk(3, kube_node_status_allocatable{resource="memory"})  # 3 smallest nodes
```

**`by` vs `without`**:
- `by (label1, label2)` — keep only these labels, aggregate everything else
- `without (label1)` — keep all labels except these

> **Interview Q:** "What is the difference between `sum(rate(http_requests_total[5m])) by (job)` and `sum by (job) (rate(http_requests_total[5m]))`?"  
> Nothing — they are identical syntax. `by/without` can come before or after the aggregation function. Some people prefer `by` first for readability when the label list is long.

---

## 8. Grafana

### Architecture

```
Browser
  ↓ Dashboard JSON (panels, queries, variables)
Grafana Server
  ↓ PromQL queries (via datasource plugin)
Prometheus API (/api/v1/query, /api/v1/query_range)
  ↓ returns JSON
Grafana renders panels
```

Grafana does not store metric data — it proxies queries to data sources. This means your Prometheus retention setting determines how far back dashboards can show data.

### Data Source Integration

Data sources are configured via:
1. **UI** (Grafana → Configuration → Data Sources)
2. **Provisioning** (YAML files mounted into the Grafana container — what kube-prometheus-stack does)
3. **Helm values** (`grafana.datasources` section)

The kube-prometheus-stack Helm chart pre-wires Prometheus as the default datasource. Dashboard JSON references datasources by `uid` (a stable identifier, not the display name).

```json
"datasource": {
  "type": "prometheus",
  "uid": "${DS_PROMETHEUS}"   // uses the __inputs variable pattern
}
```

### Dashboard JSON Structure

Every Grafana dashboard is stored as JSON. Key top-level fields:

```json
{
  "title": "demo-crm Technical Dashboard",
  "uid": "demo-crm-technical",      // stable ID for links/imports
  "schemaVersion": 38,
  "refresh": "30s",
  "time": { "from": "now-1h", "to": "now" },
  "templating": { "list": [...] },  // variables
  "panels": [ ... ],                // visualization panels
  "annotations": { ... }           // event overlays (e.g., deployments)
}
```

### Variables

Variables make dashboards dynamic and reusable across namespaces, clusters, and services.

| Type | How It Works | Example |
|------|-------------|---------|
| **Query** | Runs a PromQL query to populate values | `label_values(http_requests_total, namespace)` |
| **Custom** | Static list of values | `production, staging, dev` |
| **Interval** | Time range selection | `1m, 5m, 15m, 1h` |
| **Datasource** | Selects from available datasources | All Prometheus instances |

Variables are referenced as `$variable_name` or `${variable_name}` in PromQL queries:
```promql
rate(http_requests_total{namespace="$namespace", job="$job"}[${interval}])
```

### Panel Types

| Panel | Use For |
|-------|---------|
| **Time series** | Trends over time (CPU, request rate) |
| **Stat** | Single current value (uptime, active users) |
| **Gauge** | Value relative to a range (error %, disk usage) |
| **Bar chart** | Comparison across categories |
| **Table** | Tabular data, multiple fields per row |
| **Heatmap** | Distribution over time (histogram data) |
| **Logs** | Log lines (requires Loki datasource) |

### Transformations

Transformations process query results before rendering — without writing new PromQL:

- **Join by field** — merge two query results on a shared label (like SQL JOIN)
- **Filter by value** — show only rows matching a threshold
- **Rename by regex** — clean up label names for display
- **Calculate field** — add derived columns (e.g., error % from two counters)

### Alerting Architecture

Grafana Unified Alerting (v9+) has its own alert engine:

```
Alert Rule (PromQL expression + threshold)
  → evaluates every N seconds
  → if condition met for M minutes → fires
  → routed to Contact Point (Slack, email, PagerDuty, webhook)
  → notification policy determines routing
```

**GrafanaRule vs PrometheusRule — when to use each**:

| | PrometheusRule (CRD) | Grafana Unified Alert |
|-|---------------------|----------------------|
| Storage | etcd (k8s object) | Grafana DB |
| GitOps | Native (kubectl apply) | Requires Grafana API or provisioning YAML |
| Routing | Alertmanager | Grafana notification policies |
| Multi-datasource | No (Prometheus only) | Yes (any data source) |
| **Recommendation** | Infrastructure/platform alerts | Business/application alerts with non-Prometheus sources |

### Dashboard Taxonomy

#### Business / KPI Dashboards
Audience: product managers, executives, on-call leads.
- DORA metrics (deploy frequency, change failure rate, MTTR)
- SLA burn rate (error budget remaining)
- Revenue-impacting error rates
- User-facing latency SLOs (p50/p95/p99 vs SLO threshold)

#### Technical / Resource Dashboards
Audience: platform engineers, SREs.
- CPU, memory, network per pod/node/namespace
- Disk I/O, PVC usage
- Kubernetes object counts (pods, deployments, PVCs)
- Node pressure indicators

#### Automatic Continuous Monitoring
- Pre-built dashboards from kube-prometheus-stack (node exporter, kube-state-metrics)
- Auto-updated as new pods/services appear (via label variables)
- Deployment tracking (annotations marking release events)

#### Company-Specific Dashboards
- CRM: leads added/hour, active customer sessions, MongoDB write latency
- E-commerce: orders/min, cart abandonment rate, payment API p99
- Platform: ArgoCD sync status, cert-manager certificate expiry, ingress request rate

> **The "3 AM Rule"**: Every panel on a production dashboard must answer: "If I'm paged at 3 AM and open this, will I immediately understand what's wrong and what to do?" If not, add annotations, units, or thresholds until it does.

### Extensibility

- **Data source plugins**: Loki (logs), Tempo (traces), Elasticsearch, CloudWatch, BigQuery — install from Grafana catalog
- **Panel plugins**: Pie chart, Worldmap, Diagram, Clock — community plugins
- **App plugins**: Kubernetes App, OnCall integration, k6 load test results
- **Provisioning**: Dashboards and datasources can be auto-provisioned via ConfigMaps (what kube-prometheus-stack does with its bundled dashboards)

---

## Key Relationships Map

```
                    kube-prometheus-stack Helm chart
                              │
          ┌───────────────────┼──────────────────────┐
          ↓                   ↓                        ↓
   Prometheus Operator   Prometheus TSDB          Alertmanager
          │               ↑       ↓                    ↑
   watches CRDs       scrapes  serves API         receives alerts
          │           targets  (/api/v1/query)         │
          ↓               │                            │
   ServiceMonitor    kube-state-metrics           AlertmanagerConfig
   PodMonitor        node-exporter                (namespace-scoped)
   PrometheusRule    demo-crm /metrics
   Probe                  ↑
                    ServiceMonitor
                    selects Service
                    which selects Pods
                              │
                              ↓
                           Grafana
                    (queries Prometheus API)
                    (receives alerts from Alertmanager)
```

---

## Interview Question Bank

1. What is the difference between `rate()` and `irate()`?
2. Why can't you `sum()` Summary quantiles across instances?
3. What happens to a counter when the process restarts? How does Prometheus handle it?
4. Your ServiceMonitor exists but Prometheus shows no targets. List your troubleshooting steps.
5. Explain `group_left` with a real example.
6. What is a recording rule and when would you create one?
7. What does `for: 2m` do in a PrometheusRule alert, and what problem does it solve?
8. What is the difference between `AlertmanagerConfig` and the global Alertmanager config?
9. How does Grafana know where Prometheus is running?
10. What is the `up` metric and why is it special?
