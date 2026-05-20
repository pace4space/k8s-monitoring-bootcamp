# Kubernetes Monitoring Module — Session Review
## Bootcamp: DevOps / Kubernetes — 2026-05-19 to 2026-05-20

---

## 1. What We Were Building

A full production-grade monitoring stack on a GKE (Google Kubernetes Engine) cluster, covering:
- **kube-prometheus-stack** (Prometheus + Alertmanager + Grafana + Operators)
- **ServiceMonitor / PodMonitor** CRDs for automatic scrape target discovery
- **OWASP Juice Shop** as a demo app with Prometheus metrics
- **Custom Grafana dashboards** (Golden Signals: Traffic, Errors, Latency, Saturation)
- **Grafana Alerting** with Slack notifications (3 tiers: critical/warning/info)

**Hand-in deliverables:**
1. Screenshot of custom "Cluster Operations — Golden Signals" dashboard
2. `juice-shop-servicemonitor.yaml` file
3. Screenshot of a firing alert received in Slack

---

## 2. Key Concepts Learned

### Prometheus Architecture
- **Prometheus Operator** watches CRD objects and translates them into Prometheus scrape configs
- **ServiceMonitor** = tells Prometheus which Services to scrape (input side)
- **PodMonitor** = same but targets pods directly, bypassing the Service
- **PrometheusRule** = alerting rules as Kubernetes objects
- **Alertmanager** = receives fired alerts, deduplicates, routes to receivers (Slack, email, PagerDuty)
- **kube-state-metrics** = exposes `kube_*` metrics about Kubernetes objects (deployments, pods, nodes)
- **node-exporter** = DaemonSet exposing `node_*` OS/hardware metrics

### Datasources vs ServiceMonitors
- **ServiceMonitor** = configures what Prometheus SCRAPES (pull side)
- **Datasource** = configures how Grafana READS from Prometheus (display side)
- They are completely separate concerns. Grafana doesn't scrape anything.

### Golden Signals (Google SRE Book)
| Signal | Meaning | Example metric |
|--------|---------|---------------|
| Traffic | How much demand | requests/sec |
| Errors | Rate of failed requests | 5xx/total % |
| Latency | Response time | p99 response ms |
| Saturation | How full the system is | CPU%, disk%, memory% |

### PromQL Concepts
- **Instant vector**: single value per series at a point in time (`node_memory_MemAvailable_bytes`)
- **Range vector**: multiple values per series over a window (`node_cpu_seconds_total[5m]`)
- **Counter**: cumulative total that only increases (`nginx_ingress_nginx_http_requests_total` = 10 total requests)
- **Gauge**: current value that can go up or down (`node_memory_MemAvailable_bytes`)
- **rate()**: per-second rate of increase of a counter over a window — gives "how fast"
- **increase()**: total increase over a window — gives "how many"
- **avg(), sum(), min(), max()**: aggregation operators that collapse multiple series

Key queries built:
```promql
# CPU usage %
100 * (1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])))

# Memory usage %
100 * (1 - avg(node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes))

# Disk remaining % (worst disk)
100 * min(node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"})
    / min(node_filesystem_size_bytes{fstype!~"tmpfs|overlay"})

# NGINX request rate (req/min)
sum(rate(nginx_ingress_nginx_http_requests_total[5m])) * 60

# TLS certificate TTL in days
min(kubelet_certificate_manager_server_ttl_seconds) / 86400
```

### Load Average > 100% Explained
Linux load average counts ALL processes competing for CPU (running + in run queue + waiting on I/O).
- Load = 1.0 on a 2-core node → 50% utilization
- Load = 2.0 on a 2-core node → 100% utilization
- Load = 2.9 on a 2-core node → **145.5%** = overloaded
- High load + low CPU% = I/O wait (processes sleeping for disk/network, not burning CPU)

---

## 3. What We Attempted and Had to Retry (Failures + Root Causes)

### Failure 1: Helm Stuck in `pending-upgrade` State
**What happened:** A previous `helm upgrade` attempt was interrupted, leaving the release in `pending-upgrade` state. All subsequent upgrades failed: "another operation is in progress."

**Root cause:** Helm stores release state in Kubernetes secrets. An interrupted operation leaves the secret labeled `pending-upgrade`, blocking further operations.

**Fix:**
```bash
kubectl patch secret sh.helm.release.v1.kube-prometheus-stack.v2 \
  -n kube-prometheus-stack \
  --type=merge \
  -p '{"metadata":{"labels":{"status":"superseded"}}}'
```
Patched the Helm release secret to mark it as superseded, then re-ran the upgrade.

**Lesson:** Never kill a `helm upgrade` midway. If it happens, patch the secret rather than deleting and reinstalling.

---

### Failure 2: Grafana CrashLoopBackOff — Duplicate Default Datasource
**What happened:** After adding a `grafana.datasources` block to our values file to configure Prometheus, Grafana crashed on startup with:
```
Only one datasource per organization can be marked as default
```

**Root cause:** The kube-prometheus-stack chart already auto-provisions Prometheus as the default datasource via `grafana.sidecar.datasources`. Our manual block added a SECOND `isDefault: true` datasource — conflict.

**Fix:** Removed the entire `datasources:` block from `kube-prometheus-stack-values.yaml`. The chart handles Prometheus datasource provisioning automatically.

**Lesson:** Helm chart defaults are not always obvious. Always check what the chart already does before adding configuration. The chart's default values file (5646 lines) defines built-in behaviors.

---

### Failure 3: NGINX Dashboard Showing N/A — Missing Scrape Target
**What happened:** Imported two NGINX Ingress dashboards (ID 9614, JSON from ingress-nginx GitHub). Every panel showed N/A.

**Root cause #1:** No ServiceMonitor or PodMonitor existed for nginx-ingress. Prometheus didn't know to scrape it.

**Fix:** Created a PodMonitor targeting port 9113 (named "prometheus") on the nginx-ingress pod.

**Why PodMonitor instead of ServiceMonitor:** The nginx-ingress Helm chart's Service only exposes ports 80 and 443. Port 9113 (metrics) is on the pod but NOT in the Service spec. PodMonitor bypasses the Service and scrapes pods directly.

---

### Failure 4: NGINX Dashboard Still N/A — Metric Name Mismatch (Controller Type)
**What happened:** Even after creating the PodMonitor and confirming Prometheus was scraping nginx-ingress (State: UP), all dashboard panels remained N/A.

**Root cause:** The dashboards were designed for the **community `kubernetes/ingress-nginx`** controller, but the cluster runs the **F5 NGINX Ingress Controller** — a completely different product with different metric names.

| Controller | Traffic metric | Status breakdown |
|-----------|----------------|-----------------|
| Community `kubernetes/ingress-nginx` | `nginx_ingress_controller_requests` | Yes (per status code) |
| F5 NGINX IC (this cluster) | `nginx_ingress_nginx_http_requests_total` | No per-status breakdown |

The dashboard queries `nginx_ingress_controller_requests{ingress=...}` — this metric does not exist in F5's metric set. Every panel returned no data.

**Available F5 metrics (24 total):**
- `nginx_ingress_nginx_http_requests_total` (global, no status/host breakdown)
- `nginx_ingress_nginx_connections_*` (active, accepted, handled, reading, waiting, writing)
- `nginx_ingress_controller_nginx_reloads_total` (config reloads)
- `nginx_ingress_controller_nginx_reload_errors_total` (config reload failures)
- `nginx_ingress_controller_workqueue_*` (internal queue metrics)

**Resolution:** Accepted N/A for the imported dashboards. Used F5-compatible queries in our custom dashboard. Used `nginx_ingress_controller_nginx_reload_errors_total` as the error signal.

**Lesson:** Always verify which NGINX Ingress Controller variant is installed before choosing dashboards. F5 NIC and community ingress-nginx are not interchangeable.

---

### Failure 5: ServiceMonitor in Wrong Namespace
**What happened:** `kubectl apply -f juice-shop-servicemonitor.yaml` failed:
```
Error from server (NotFound): namespaces "monitoring" not found
```

**Root cause:** The ServiceMonitor was configured with `namespace: monitoring` but kube-prometheus-stack was installed in `namespace: kube-prometheus-stack`.

**Fix:** Updated the ServiceMonitor metadata to `namespace: kube-prometheus-stack`.

**Lesson:** The namespace where ServiceMonitor objects live must exist. Convention varies: some installs use `monitoring`, others `kube-prometheus-stack`. Always check with `kubectl get ns`.

---

### Failure 6: TLS Cert Panel — No Data (Wrong Metric)
**What happened:** Panel using `nginx_ingress_controller_ssl_expire_time_seconds` returned no data.

**Root cause:** F5 NGINX IC does not expose TLS certificate expiry metrics. That metric is community ingress-nginx only.

**Fix:** Used `kubelet_certificate_manager_server_ttl_seconds` instead — the kubelet's own certificate TTL. Shows 5 years (GKE auto-manages kubelet cert rotation with 5-year validity).

---

### Failure 7: NGINX Error Rate Panel — No Data (No Status Label)
**What happened:** Query `100 * sum(rate(nginx_ingress_nginx_http_requests_total{status=~"[45].."}[5m])) / sum(...)` returned no data.

**Root cause:** F5 NGINX IC's `nginx_ingress_nginx_http_requests_total` metric does not carry a `status` label. The metric is a global counter with no per-status-code breakdown. The `{status=~"[45].."}` filter matched nothing.

**Fix:** Replaced with `rate(nginx_ingress_controller_nginx_reload_errors_total[5m])` — a real error signal showing nginx config reload failures (0 = healthy, any spike = problem).

---

## 4. What We Successfully Achieved

| Step | Achievement |
|------|------------|
| 1 | kube-prometheus-stack installed (Prometheus + Grafana + Alertmanager + Operator + node-exporter + kube-state-metrics) |
| 2 | Node Exporter Full dashboard (ID 1860) imported — fully functional with real node data |
| 2 | nginx-ingress PodMonitor created — Prometheus now scraping port 9113 (State: UP) |
| 3 | OWASP Juice Shop installed via Helm in `default` namespace |
| 3 | Juice Shop metrics endpoint verified: `/metrics` returns Prometheus format |
| 4 | `juice-shop-servicemonitor.yaml` applied — Prometheus scraping `10.36.1.30:3000` State: UP |
| 5 | Juice Shop Grafana dashboard imported from GitHub JSON (21 panels, UID: Sj-cIdwZk) |
| 6 | PromQL practice: 10 queries covering instant vectors, range vectors, rate(), increase(), aggregation, label filtering, arithmetic |
| 7 | **"Cluster Operations — Golden Signals"** dashboard built (7 panels): CPU gauge, Memory gauge, Disk remaining stat, Node uptime stat, TLS cert expiry stat, NGINX req/min time-series, NGINX reload errors time-series |
| 8 | Alerting Dashboard started (3 time-series panels for alert rule attachment) |

---

## 5. What We Couldn't Do and Why

| Item | Status | Root Cause |
|------|--------|-----------|
| NGINX dashboard from Grafana.com showing real data | Could not complete | F5 NGINX IC metric names don't match community dashboards |
| NGINX error rate by HTTP status code | Could not complete | F5 NGINX IC doesn't expose per-status-code metrics |
| TLS cert expiry from nginx ingress | Substituted | F5 NGINX IC doesn't expose `ssl_expire_time_seconds` |
| Step 8 Alerting Dashboard | In progress (tomorrow) | Time — panels built, alert rules not yet attached |
| Step 9 Slack contact point | Pending (tomorrow) | Time |
| Step 10 3-tier alert rules | Pending (tomorrow) | Time |

---

## 6. Architecture Decisions Made

1. **PodMonitor over ServiceMonitor for nginx-ingress**: metrics port not exposed in Service
2. **Removed datasources block from Helm values**: chart auto-provisions it, manual config caused crash
3. **kube-prometheus-stack in `kube-prometheus-stack` namespace**: not `monitoring` (historical artifact from prior module)
4. **`serviceMonitorSelector: {}` and `podMonitorSelector: {}`**: match ALL monitors in ALL namespaces (required for cross-namespace discovery)
5. **Kubelet cert TTL as TLS panel**: real cert expiry data, though not ingress-specific
6. **NGINX reload errors as error signal**: meaningful for F5 NIC, shows config application failures

---

## 7. Files Created

| File | Purpose |
|------|---------|
| `kube-prometheus-stack-values.yaml` | Helm values override (retention 15d, 10Gi PVC, Grafana ingress, Alertmanager stub) |
| `nginx-ingress-podmonitor.yaml` | PodMonitor scraping nginx-ingress port 9113 |
| `juice-shop-values.yaml` | Helm values for Juice Shop (ingress on juiceshop.ic4ec2.hopto.org) |
| `juice-shop-servicemonitor.yaml` | ServiceMonitor for Juice Shop /metrics (hand-in deliverable) |
| `juiceshop-grafana.json` | Juice Shop Grafana dashboard JSON (downloaded from GitHub) |
| `01-theory.md` | Full theory notes: DORA, Prometheus, PromQL, Grafana |
| `02-task-workplan.md` | 10-step task workplan with commands and expected outputs |
| `promql-exercises.md` | PromQL practice exercises |
